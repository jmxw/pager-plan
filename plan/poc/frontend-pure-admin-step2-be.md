# Frontend migration step 2 (backend): refresh tokens

Backend half of step 2 of the [VAB → vue-pure-admin migration](frontend-pure-admin.md). It
adds the refresh-token flow that the pure-admin HTTP layer is built around (option **2b** in
§3.4 of the umbrella). It also fixes `/v1/user/me` so every role can load its own profile. The
frontend half is [frontend-pure-admin-step2.md](frontend-pure-admin-step2.md).

- **Repository:** `pager-backend` (`jmxw/pager`), branch `develop`.
- **Prerequisite:** the [Spring Boot 4 upgrade](spring-boot-4-upgrade.md), committed on `develop`
  as `87ab910` and `2566137`. This plan builds on its
  [JwtProperties.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/property/JwtProperties.kt)
  and the configurable JWT secret.

## 1. Decisions

The umbrella requires these points to be settled before implementation:

| Topic | Decision |
|---|---|
| Access token | Unchanged JWT (HS256, same claims); lifetime cut from 24 h to **2 h** (`pager.jwt.access-token-ttl`) |
| `expires` | Absolute Unix timestamp in **milliseconds** of the access-token expiry; equal to the JWT `exp` claim × 1000 |
| Refresh token format | Opaque: 32 bytes from `SecureRandom`, Base64URL without padding (43 characters). Not a JWT |
| Refresh token lifetime | **7 days** (`pager.jwt.refresh-token-ttl`), fixed from issue; it is not extended on use |
| Storage | Table `pager_refresh_token`. Only the **SHA-256 hex hash** is stored; the raw token is returned once and never logged |
| Rotation | Every successful refresh revokes the presented token and issues a new pair |
| Reuse detection | Presenting a token that is already revoked revokes **all** active refresh tokens of that user and fails |
| Revocation | `GET /v1/user/logout` revokes all active refresh tokens of the caller. Access tokens are not revocable and expire within 2 h |
| Disabled users | Refresh fails when `User.enabled` is `false` |
| Endpoint security | `POST /v1/user/refresh` is public (`permitAll`), like `/v1/user/login`. The refresh token in the body is the credential; no `Authorization` header is read |
| Clean-up | On login, delete the user's refresh tokens that are expired or were revoked more than 7 days ago |

## 2. Schema

### 2.1 Entity `RefreshToken`

New file `domain/src/main/kotlin/com/xwkj/pager/domain/model/database/RefreshToken.kt`, following
the existing entity pattern ([AccessKey.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/database/AccessKey.kt)):

```kotlin
@Entity
@Table(
    name = "pager_refresh_token",
    indexes = [Index(name = "uk_refresh_token_hash", columnList = "tokenHash", unique = true)],
)
data class RefreshToken(
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long? = null,

    @Column(nullable = false)
    val createAt: Long,

    @Column(nullable = false)
    val updateAt: Long,

    @Column(nullable = false, length = 64)
    val tokenHash: String,

    // Absolute expiry, epoch milliseconds.
    @Column(nullable = false)
    val expiresAt: Long,

    // Epoch milliseconds when revoked (rotation, reuse detection or logout); null while active.
    @Column
    val revokedAt: Long? = null,

    @ManyToOne
    @JoinColumn(name = "user_id", nullable = false)
    val user: User,
)
```

### 2.2 Migration

Hibernate DDL auto-update creates the table from the mapping. The equivalent DDL for
non-auto-update environments:

```sql
-- Frontend migration step 2: refresh tokens
CREATE TABLE IF NOT EXISTS pager_refresh_token (
    id          BIGINT       NOT NULL AUTO_INCREMENT,
    create_at   BIGINT       NOT NULL,
    update_at   BIGINT       NOT NULL,
    token_hash  VARCHAR(64)  NOT NULL,
    expires_at  BIGINT       NOT NULL,
    revoked_at  BIGINT       NULL,
    user_id     BIGINT       NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_refresh_token_hash (token_hash),
    KEY idx_refresh_token_user (user_id),
    CONSTRAINT fk_refresh_token_user FOREIGN KEY (user_id) REFERENCES pager_user (id)
);
```

Hibernate generates its own name for the foreign key. If the table was already created by
auto-update, skip this statement.

## 3. Domain

### 3.1 Configuration

Extend [JwtProperties.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/property/JwtProperties.kt):

```kotlin
@ConfigurationProperties(prefix = "pager.jwt")
data class JwtProperties(
    val secretKey: String,
    // Access-token (JWT) lifetime.
    val accessTokenTtl: Duration = Duration.ofHours(2),
    // Refresh-token lifetime, counted from issue.
    val refreshTokenTtl: Duration = Duration.ofDays(7),
)
```

The defaults apply in every profile; no YAML change is required.

### 3.2 `JwtComponent`

Replace the hard-coded `EXPIRATION_TIME` with `jwtProperties.accessTokenTtl`. Change
`generateToken` to return the expiry with the token:

```kotlin
data class IssuedAccessToken(val token: String, val expires: Long)   // domain/model/security

fun generateToken(user: User): IssuedAccessToken {
    val issuedAt = System.currentTimeMillis()
    val expires = issuedAt + accessTokenTtl.toMillis()
    val token = Jwts.builder()
        // ...unchanged header, signature, subject and claims
        .issuedAt(Date(issuedAt))
        .expiration(Date(expires))
        .compact()
    // JWT exp has second precision; report the value the token actually carries.
    return IssuedAccessToken(token = token, expires = expires / 1000 * 1000)
}
```

### 3.3 DAO

New `domain/src/main/kotlin/com/xwkj/pager/domain/dao/RefreshTokenDao.kt`:

```kotlin
@Repository
interface RefreshTokenDao : JpaRepository<RefreshToken, Long> {
    fun getByTokenHash(tokenHash: String): RefreshToken?
    fun findByUserAndRevokedAtIsNull(user: User): List<RefreshToken>

    @Modifying
    @Query("DELETE FROM RefreshToken t WHERE t.user = :user AND (t.expiresAt < :now OR t.revokedAt < :revokedBefore)")
    fun deleteStale(user: User, now: Long, revokedBefore: Long): Int
}
```

### 3.4 `RefreshTokenComponent`

New `domain/src/main/kotlin/com/xwkj/pager/domain/component/RefreshTokenComponent.kt`. It owns
generation and hashing:

```kotlin
@Component
class RefreshTokenComponent {
    private val secureRandom = SecureRandom()

    fun generate(): String = ByteArray(32)
        .also { secureRandom.nextBytes(it) }
        .let { Base64.getUrlEncoder().withoutPadding().encodeToString(it) }

    fun hash(token: String): String = MessageDigest.getInstance("SHA-256")
        .digest(token.toByteArray(Charsets.UTF_8))
        .joinToString("") { "%02x".format(it) }
}
```

### 3.5 Entity returned to the controller

New `domain/src/main/kotlin/com/xwkj/pager/domain/model/entity/UserTokenEntity.kt`:

```kotlin
data class UserTokenEntity(
    val identifier: String,
    val token: String,
    val expires: Long,
    val refreshToken: String,
)
```

### 3.6 `UserService`

In [UserService.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/service/UserService.kt):

```kotlin
@Transactional
fun login(userIdentifier: String, password: String): UserTokenEntity {
    val user = userDao.getByIdentifier(userIdentifier)
        ?: throw PagerExternalException(PagerErrorMessage.UserIdentifierNotExist, userIdentifier)
    if (!passwordEncoder.matches(password, user.credential)) {
        throw PagerExternalException(PagerErrorMessage.UserPasswordWrong, userIdentifier)
    }
    val now = System.currentTimeMillis()
    refreshTokenDao.deleteStale(user, now, now - jwtProperties.refreshTokenTtl.toMillis())
    return issueTokens(user, now)
}

@Transactional(noRollbackFor = [PagerExternalException::class])
fun refresh(refreshToken: String): UserTokenEntity {
    val now = System.currentTimeMillis()
    val stored = refreshTokenDao.getByTokenHash(refreshTokenComponent.hash(refreshToken))
        ?: throw PagerExternalException(PagerErrorMessage.UserRefreshTokenInvalid)
    if (stored.revokedAt != null) {
        // Reuse of a rotated or revoked token: assume theft and end every session of the user.
        revokeAll(stored.user, now)
        throw PagerExternalException(PagerErrorMessage.UserRefreshTokenReused, stored.user.identifier)
    }
    if (stored.expiresAt <= now) {
        throw PagerExternalException(PagerErrorMessage.UserRefreshTokenExpired, stored.user.identifier)
    }
    if (!stored.user.enabled) {
        throw PagerExternalException(PagerErrorMessage.UserRefreshTokenInvalid)
    }
    refreshTokenDao.save(stored.copy(revokedAt = now, updateAt = now))
    return issueTokens(stored.user, now)
}

@Transactional
fun logout(jwtUser: JwtUser) {
    revokeAll(userRepository.getWithAuth(jwtUser), System.currentTimeMillis())
}

private fun issueTokens(user: User, now: Long): UserTokenEntity {
    val access = jwtComponent.generateToken(user)
    val raw = refreshTokenComponent.generate()
    refreshTokenDao.save(
        RefreshToken(
            createAt = now,
            updateAt = now,
            tokenHash = refreshTokenComponent.hash(raw),
            expiresAt = now + jwtProperties.refreshTokenTtl.toMillis(),
            user = user,
        )
    )
    return UserTokenEntity(user.identifier, access.token, access.expires, raw)
}

private fun revokeAll(user: User, now: Long) {
    refreshTokenDao.saveAll(
        refreshTokenDao.findByUserAndRevokedAtIsNull(user).map { it.copy(revokedAt = now, updateAt = now) }
    )
}
```

`noRollbackFor` keeps the reuse-detection revocation committed even though the call ends in an
exception.

### 3.7 Errors

Append to the `20xxx` user block of
[PagerErrorMessage.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/common/exception/PagerErrorMessage.kt):

| Enum | Code | Level | Message | UI copy (step 2 FE error table) |
|---|---|---|---|---|
| `UserRefreshTokenInvalid` | 20007 | INFO | `Refresh token is invalid.` | 登录状态无效，请重新登录 |
| `UserRefreshTokenExpired` | 20008 | INFO | `Refresh token expired for user {}.` | 登录已过期，请重新登录 |
| `UserRefreshTokenReused` | 20009 | WARN | `Refresh token reuse detected for user {}, all sessions revoked.` | 登录状态异常，请重新登录 |

All three are `PagerExternalException`, which
[CmsExceptionHandler.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/exception/CmsExceptionHandler.kt)
returns as HTTP 400 with `errorCode`.

## 4. CMS API

### 4.1 DTOs (`com.xwkj.cms`)

```kotlin
// request/UserRefreshTokenRequest.kt
data class UserRefreshTokenRequest(
    val refreshToken: String,
)

// response/UserLoginResponse.kt: two fields added, existing names kept verbatim.
data class UserLoginResponse(
    val identifier: String,
    val token: String,
    val expires: Long,
    val refreshToken: String,
)

// response/UserRefreshTokenResponse.kt
data class UserRefreshTokenResponse(
    val token: String,
    val expires: Long,
    val refreshToken: String,
)
```

### 4.2 `UserController`

In [UserController.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/controller/UserController.kt):

```kotlin
@PostMapping("/v1/user/login")
@Operation(summary = "User login")
fun login(@RequestBody request: UserLoginRequest): UserLoginResponse =
    userService.login(request.userIdentifier, request.password).let {
        UserLoginResponse(it.identifier, it.token, it.expires, it.refreshToken)
    }

@PostMapping("/v1/user/refresh")
@Operation(summary = "Exchange a refresh token for a new access token and refresh token")
fun refresh(@RequestBody request: UserRefreshTokenRequest): UserRefreshTokenResponse =
    userService.refresh(request.refreshToken).let {
        UserRefreshTokenResponse(it.token, it.expires, it.refreshToken)
    }

@GetMapping("/v1/user/logout")
@Operation(summary = "User logout; revokes all refresh tokens of the current user")
fun logout(@AuthenticationPrincipal jwtUser: JwtUser): EmptyResponse {
    userService.logout(jwtUser)
    return EmptyResponse()
}

@GetMapping("/v1/user/me")
// No @Permitted: every authenticated role may read its own profile.
@Operation(summary = "Get user information of the current user.")
fun getMe(@AuthenticationPrincipal jwtUser: JwtUser): UserGetInfoResponse { /* unchanged body */ }
```

Like `/v1/user/login`, `/v1/user/refresh` carries no `@Permitted`: it is public, and
`UserPermissionInterceptor` allows handlers without the annotation.

**`/v1/user/me` fix:** it is currently `@Permitted(UserPermission.USER_READ)`. Only OWNER and
ADMIN hold `USER_READ` ([UserRole.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/model/enum/UserRole.kt)),
so DEVELOPER and CUSTOMER receive error 20002 and cannot load their roles, which pure-admin needs
for routing. The endpoint only returns the caller's own record, so authentication is sufficient.

### 4.3 Security

In [SecurityConfiguration.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/configuration/SecurityConfiguration.kt):

```kotlin
.requestMatchers("/v1/user/login").permitAll()
.requestMatchers("/v1/user/refresh").permitAll()
```

## 5. Tests

New `domain/src/test/kotlin/com/xwkj/pager/domain/service/UserServiceRefreshTokenTest.kt`
using Mockito (bundled in `spring-boot-starter-test`, already a `domain` test dependency) and
assertk. Add `RefreshTokenDao`, `RefreshTokenComponent` and `JwtProperties` to the `UserService`
constructor. Cover:

1. Login returns a refresh token whose hash is stored with `expiresAt = now + 7 d`, and
   `expires` equals the JWT `exp` × 1000.
2. Refresh with an active token revokes it and returns a different token pair.
3. Refreshing the same token a second time fails with 20009 and revokes every active token of the
   user.
4. An unknown token fails with 20007; an expired token fails with 20008; a disabled user fails
   with 20007.
5. Logout revokes all active tokens of the caller.

## 6. Verification

1. `./gradlew build` (includes the new tests).
2. `./gradlew :app:cms:bootRun`, then wait for `http://localhost:8080/swagger/v3/api-docs` to
   return 200. Confirm the document lists `POST /v1/user/refresh` with
   `UserRefreshTokenRequest` / `UserRefreshTokenResponse`, that `UserLoginResponse` has `expires`
   and `refreshToken`, and that `pager_refresh_token` exists in the development database.
3. Against the local API, using a development-database user:
   - `POST /v1/user/login` → `data.expires` is in the future (ms), `data.refreshToken` is 43 characters.
   - `POST /v1/user/refresh` with that token → a new pair. Repeating it with the **old** token
     → HTTP 400 `errorCode: 20009`, and the new token is then rejected too.
   - `GET /v1/user/me` as a DEVELOPER or CUSTOMER user → 200.
   - `GET /v1/user/logout` → the current refresh token is rejected afterwards (20009).

## 7. Reference documentation

This plan changes the contracts documented in [/doc/api/user/login.md](/doc/api/user/login.md),
[/doc/api/user/logout.md](/doc/api/user/logout.md) and [/doc/api/user/get_me.md](/doc/api/user/get_me.md).
It adds a new endpoint and error codes 20007–20009 under [/doc/backend_error/](/doc/backend_error/README.md).
Those docs are synchronized in the separate documentation task, not as part of this
implementation.
