# Backend upgrade: Spring Boot 3.4 → 4.1

Investigation result and upgrade plan for moving `pager-backend` from Spring Boot 3.4.4 to the
latest stable Spring Boot 4.1.

- **Investigated on:** 2026-10-18, against `pager-backend` commit `a4e4439` ("Migrate to Spring 3").
- **Method:** the full upgrade was applied to a throwaway copy of the repository. The copy was
  compiled, tested, packaged, and booted against disposable MySQL 8.4 and RabbitMQ containers. The
  real repository was not modified.
- **Verdict:** the upgrade is **feasible** and small. About 10 source files change. One runtime
  regression (Hibernate join depth) was found and a verified fix exists.
- **Constraint:** Pager is **not released**, so no backward-compatibility obligation exists. The
  upgrade targets the **latest** stable versions; legacy pins are not kept for compatibility.

## 1. Current state of `pager-backend`

| Aspect | Current value | Evidence |
|---|---|---|
| Spring Boot | 3.4.4 (Spring Framework 6.2, Security 6.4, Hibernate 6.6) | [build.gradle.kts](/source/pager-backend/build.gradle.kts) |
| Kotlin | 2.1.20 | [build.gradle.kts](/source/pager-backend/build.gradle.kts) |
| Java | 21 (source/target), `eclipse-temurin:21-jre` image | [app/cms/build.gradle.kts](/source/pager-backend/app/cms/build.gradle.kts) |
| Gradle | 8.12.1 | `gradle/wrapper/gradle-wrapper.properties` |
| Jib | 3.4.4 | [build.gradle.kts](/source/pager-backend/build.gradle.kts) |
| springdoc | 2.8.6 | [build.gradle.kts](/source/pager-backend/build.gradle.kts) |
| jjwt | 0.12.6 | [build.gradle.kts](/source/pager-backend/build.gradle.kts) |
| Code size | 234 Kotlin files, 2 unit-test classes | `find app domain lib -name '*.kt'` |

The codebase is already on Jakarta EE and the lambda Security DSL, which is why the jump is small.

> **Discrepancy found:** the backend's own `CLAUDE.md` still describes Kotlin 1.6 / Java 11 /
> Spring Boot 2.6.3 / jjwt 0.11.2. It is updated as part of this upgrade (§4 step 6).

### 1.1 Bugs already present at HEAD (independent of the upgrade)

| # | Bug | Effect | Fix |
|---|---|---|---|
| B1 | `when (node.direction)` in `replaceInclude` of [ProjectDeployService.kt](/source/pager-backend/app/consumer/src/main/kotlin/com/xwkj/pager/consumer/service/ProjectDeployService.kt) has no branch for `PagerTemplateNode.Direction.NEXT` | `:app:consumer` does not compile | Add the `NEXT` branch with the intended semantics |
| B2 | [JwtComponent.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/component/JwtComponent.kt) decodes a hard-coded secret that is not valid Base64 with `java.util.Base64` | CMS fails at startup: `Illegal base64 character 3f` | Load a real Base64 secret from configuration (see below) |

B2 was introduced by "Migrate to Spring 3": the previous code used the lenient
`DatatypeConverter.parseBase64Binary`. The recommended fix moves the secret into
`pager.jwt.secret-key` (a `@ConfigurationProperties` class alongside `CryptoProperties`), supplied
by an environment variable in staging and production, and stored as standard Base64 of ≥ 32 bytes.
Changing the key invalidates all issued tokens, which is acceptable because Pager is unreleased.

## 2. Target versions

| Component | Target | Note |
|---|---|---|
| Spring Boot | **4.1.1** | Brings Spring Framework 7.0, Security 7.1, Spring Data 2026.0, Hibernate 7.4, Spring AMQP 4.1, Tomcat 11, Jackson 3 |
| Kotlin | **2.3.21** | Version managed by Boot 4.1; Boot 4 requires ≥ 2.2 |
| Gradle | **9.x** | Boot 4.1 requires ≥ 8.14; 9.3.1 was verified |
| Java | 21 (unchanged) | Boot 4.1 supports 17–26 |
| springdoc-openapi | **3.1.1** | 3.x line is the Boot 4 line |
| jjwt | **0.13.0** | |
| Jib | **3.5.4** | |
| aliyun-sdk-oss | 3.18.5 | |
| mysql-connector-j | managed by Boot BOM | Explicit 8.3.0 pin removed |

## 3. Required changes

### 3.1 Build

| File | Change |
|---|---|
| [build.gradle.kts](/source/pager-backend/build.gradle.kts) | Plugin versions per §2; drop the `mysql-connector-j` pin; bump springdoc / jjwt / OSS |
| `gradle/wrapper/gradle-wrapper.properties` | Gradle 9.x |
| [app/cms/build.gradle.kts](/source/pager-backend/app/cms/build.gradle.kts), [app/consumer/build.gradle.kts](/source/pager-backend/app/consumer/build.gradle.kts) | `spring-boot-starter-web` → `spring-boot-starter-webmvc` (the old starter is deprecated) |
| [domain/build.gradle.kts](/source/pager-backend/domain/build.gradle.kts) | `com.fasterxml.jackson.module:jackson-module-kotlin` → `tools.jackson.module:jackson-module-kotlin` |

### 3.2 Source

| File | Cause | Change |
|---|---|---|
| [PagerDomainConfiguration.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/configuration/PagerDomainConfiguration.kt) | `@EntityScan` moved | Import `org.springframework.boot.persistence.autoconfigure.EntityScan` |
| [RabbitMqConfiguration.kt](/source/pager-backend/domain/src/main/kotlin/com/xwkj/pager/domain/configuration/RabbitMqConfiguration.kt) | Jackson 3 | Converter becomes `JacksonJsonMessageConverter`, built from a Jackson 3 `JsonMapper` (see below) |
| [PagerAuthenticationProvider.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/security/PagerAuthenticationProvider.kt) | Security 7 JSpecify nullability | `authenticate(authentication: Authentication)` and `supports(authentication: Class<*>)` lose their `?` |
| [UserPermissionInterceptor.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/security/UserPermissionInterceptor.kt) | `getAuthentication()` is now nullable | `authentication?.principal` |
| `OrganizationService.kt`, `UserService.kt` | `PasswordEncoder.encode` is now nullable | `requireNotNull(passwordEncoder.encode(password))` |
| `ArticleService.kt` (`uploadCover`) | Kotlin 2.3 refuses to smart-cast open JPA properties | `article.cover?.let { coverUuid -> … }` |

RabbitMQ converter after the change:

```kotlin
@Bean
fun createMessageConverter(): MessageConverter =
    JacksonJsonMessageConverter(
        JsonMapper.builder()
            .addModule(
                KotlinModule.Builder()
                    .withReflectionCacheSize(512)
                    .configure(KotlinFeature.NullToEmptyCollection, false)
                    .configure(KotlinFeature.NullToEmptyMap, false)
                    .configure(KotlinFeature.NullIsSameAsDefault, false)
                    .configure(KotlinFeature.SingletonSupport, false)
                    .configure(KotlinFeature.StrictNullChecks, false)
                    .build()
            )
            .build()
    )
```

The JSON wire format is unchanged: the verified consumer read a message published with the same
`__TypeId__` header and payload that the 3.4 producer emits, so CMS and consumer can be deployed in
either order.

### 3.3 Configuration

| File | Change | Reason |
|---|---|---|
| `domain/src/main/resources/application-domain*.yml` (all three) | Add `spring.jpa.properties.hibernate.max_fetch_depth: 2` | **Regression fix**, see §3.4 |
| same | Remove `spring.jpa.properties.hibernate.dialect` | Hibernate 7 auto-detects it and warns (`HHH90000025`) |
| [SecurityConfiguration.kt](/source/pager-backend/app/cms/src/main/kotlin/com/xwkj/cms/configuration/SecurityConfiguration.kt) | Permit `/actuator/health/**` instead of `/actuator/health` | Boot 4 enables liveness/readiness groups by default; `/actuator/health/liveness` currently returns 401 |

### 3.4 Regression: Hibernate 7.4 join explosion

Hibernate 7.4 removed the MySQL dialect's implicit default of `hibernate.max_fetch_depth = 2`
(Hibernate 7.4 migration guide). With the eager `@ManyToOne` / `@OneToOne` graph rooted at
`Project`, `projectDao.findById` grew from 12 joins to 143, and MySQL rejects it with
`Too many tables; MySQL can only use 61 tables in a join`. Every project lookup, and therefore
almost every CMS and consumer operation, fails.

| `max_fetch_depth` | Joins in the `Project` lookup | Result |
|---|---|---|
| unset (Hibernate 6.6, Boot 3.4) | 12 | OK |
| unset (Hibernate 7.4, Boot 4.1) | 143 | **fails** |
| 1 | 5 | OK |
| 2 | 12 | OK, identical to today |
| 3 | 27 | OK |

The value `2` restores today's query shape exactly and is the chosen fix. Converting to-one
associations to `FetchType.LAZY` is a separate, larger refactor and is out of scope.

## 4. Upgrade steps

| Step | Content | Verification |
|---|---|---|
| 1 | Fix B1 and B2 on Boot 3.4 in their own commit | `./gradlew clean build`; CMS starts; login returns a token |
| 2 | Build changes (§3.1) | Compile errors match §3.2 only |
| 3 | Source changes (§3.2) | `./gradlew clean build` passes |
| 4 | Configuration changes (§3.3) | `findById` on `Project` issues 12 joins (`spring.jpa.show-sql: true`) |
| 5 | Smoke test both apps against MySQL + RabbitMQ (§5) | All checks in §5 pass |
| 6 | Update the backend `CLAUDE.md` tech-stack section | `/swagger/v3/api-docs` diffed against the Boot 3.4 output shows no path or schema change, so the frontend API layer is unaffected |
| 7 | Prepare JWT configuration, then build and deploy both staging apps through the Jenkins stages described below | Both apps run the upgrade images; health, login, ZIP upload, and OSS publication checks below pass |

Step 1 is kept separate so the upgrade diff contains only upgrade-related changes.

### 4.1 Staging deployment and acceptance

Before starting either upgraded app, provision `pager.jwt.secret-key` (§1.1) through the staging
deployment's secret configuration. Supply the same stable key to every instance that signs or
verifies JWTs; do not generate a new key on each startup. Confirm the deployment maps the secret
to this property without logging its value. The external deployment configuration has not been
inspected in this investigation, so this mapping must be verified before rollout.

Use the backend [Jenkins pipeline](/source/pager-backend/Jenkinsfile) with `BRANCH=develop` and
`RELEASE_BUILD=false`. Its `build staging` stage runs `make ci-build-staging` (Jib 3.5.4), which
only builds, pushes, and cleans images according to the [Makefile](/source/pager-backend/Makefile).
The subsequent `deploy to staging` stage performs the rollout by calling `../xwkj-deploy` for
`pager-cms`, then `pager-consumer`, with `environment=staging` and `target=deploy`.

Step 7 is complete only after all of the following checks pass on staging:

- Confirm both running apps use the images built from the upgrade revision, and both report
  health `UP` with MySQL and RabbitMQ connected.
- Log in and use the issued JWT for an authenticated CMS request, confirming the configured key
  works after rollout.
- Upload a representative valid ZIP template through the CMS and confirm the consumer processes
  it successfully, with the template available for use.
- Publish a project using that template through the CMS; confirm the consumer completes rendering
  and OSS upload, then retrieve the generated page and a referenced asset through the staging
  site's delivery URL and check their contents.

Health `UP` alone does not establish ZIP processing or OSS publication acceptance. These checks
are pending staging verification, not results of the disposable-container trial.

## 5. Verification results from the trial

| Check | Result on Boot 4.1.1 |
|---|---|
| `./gradlew build` (compile, 5 existing unit tests, boot jars) | Pass |
| Gradle 9.3.1 build | Pass |
| Jib 3.5.4 image build (`jibBuildTar`) | Pass |
| Hibernate `ddl-auto: update` on an empty schema | All 27 `pager_*` tables created |
| `GET /swagger/v3/api-docs` | 200, OpenAPI 3.1, 50 paths, both server URLs present |
| `GET /swagger/swagger-ui.html` | 302 to Swagger UI, which returns 200 |
| Unauthenticated / bad token on `/v1/**` | 401 |
| `POST /v1/organization/register`, `POST /v1/user/login` | 200, JWT issued |
| Wrong password | 400 with `errorCode` 20005 via `CmsExceptionHandler` |
| Authenticated GETs under `@Permitted` | 200, wrapped by `PagerResponseBodyAdvice` |
| `GET /actuator/health` with broker up | 200 `UP` |
| Consumer: queue declaration and listener | Both queues declared with 1 consumer each |
| Consumer: message deserialization (Jackson 3) | `ProjectZipHandlerMessage` received and parsed |

Not covered by the trial: an end-to-end deploy to Aliyun OSS (needs real credentials) and a ZIP
template upload. Both must be exercised on staging in step 7 (§4.1).

## 6. Effort and risks

| Item | Assessment |
|---|---|
| Effort | ≈ 1 day including staging verification; the trial diff was 18 files, about 170 lines |
| Risk: eager-fetch query shape | Mitigated by `max_fetch_depth: 2`; any new eager association must be checked against the 61-join limit |
| Risk: JSpecify nullability | Further Kotlin signature errors may appear as Spring APIs are used in new code; they surface at compile time |
| Risk: Jackson 2 still on the classpath | Pulled in by `swagger-core` (springdoc) and `jjwt-jackson`. Packages differ from Jackson 3, so there is no conflict |
| Risk: JWT key change (B2) | All tokens issued before the change become invalid; users log in again |
| Rollback | Revert the upgrade commit; the schema is not changed by the upgrade |

## 7. Sources

- [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Spring Boot 4.1 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.1-Release-Notes)
- [Spring Boot system requirements](https://docs.spring.io/spring-boot/system-requirements.html)
- [Spring Framework 7.0 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes)
- [Spring Security migration to 7](https://docs.spring.io/spring-security/reference/migration/index.html)
- [Hibernate ORM 7.4 migration guide](https://docs.hibernate.org/orm/7.4/migration-guide/migration-guide.html)
- [springdoc-openapi](https://springdoc.org/)
- [Kotlin Gradle plugin compatibility](https://kotlinlang.org/docs/gradle-configure-project.html)
