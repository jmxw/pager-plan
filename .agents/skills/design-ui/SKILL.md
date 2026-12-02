---
name: design-ui
description: Design and iterate product UI/UX from the current repository's implementation, components, tokens, specs, and screenshots. Deliver SVG alternatives shown directly in chat with key states. Defaults to three substantively different alternatives and accepts a count. Supports Codex and Claude Code; a code-only implementation request does not require this design workflow.
---

# Design UI

Create evidence-based visual alternatives, converge through discussion, and redraw when corrected. Read [Repository context](references/project-context.md) before designing; it supplies this project's sources and conventions. Maintain this skill within this repository, independently of other products. No global installation or machine-specific dependency is required.

## Invocation and alternative count

- Codex: `$design-ui [count] requirements`.
- Claude Code: `/design-ui [count] requirements`.
- A standalone positive integer immediately after the skill name is the alternative count. Otherwise default to **3**. Do not interpret years, dimensions, record counts, or numbers elsewhere in the requirements as this parameter.
- Precedence: an explicit alternative count in the requirements > positional count > default 3. For example, `/design-ui 5 ... provide only one alternative` produces one alternative.
- These are natural-language invocation conventions, not a custom argument parser. Read the invocation and conversation; do not depend on platform-specific substitution variables.
- Apply the count to an initial design or a requested fresh comparison. After a direction is selected, redraw that direction for local corrections without automatically creating three new alternatives. Follow explicit requests for multiple revised alternatives.
- Alternative count, state count, and viewport count are independent: several state images of one alternative still count as one alternative.

Examples:

```text
$design-ui 4 Improve filtering and bulk actions on the customer list
/design-ui Redesign the detail view using the current product style
/design-ui 5 Redesign the upload page, but provide only one alternative this time
```

These requests produce four, three, and one alternative respectively.

## Establish evidence and scope

1. Identify the user's actual task, existing business objects, required actions, relevant states, and boundaries such as incremental versus full processing. Treat a colleague's proposed solution as input to assess, not as the final requirement. Avoid inventing extra entities, steps, selectors, or history systems.
2. Inspect the relevant implemented pages, shared components, tokens, existing specs, and supplied screenshots. Run the product and capture screenshots when needed. Use sufficient relevant evidence; do not require every evidence source on every invocation.
3. Extract the existing page frame, action placement, typography, theme, spacing, radii, components, and interaction conventions. Briefly identify the evidence and proposed change boundary.
4. Reuse decisions already established in the conversation. Ask only for missing information that materially changes the design and cannot be resolved from available evidence; continue independent work. Disclose unavailable evidence and assumptions rather than claiming an imagined style is implemented behavior.
5. Resolve paths relative to the repository root or skill directory as appropriate. If linked source repositories are unavailable on another machine, consult the repository's setup instructions and state the evidence gap. Never silently fall back to a different product's style or a developer's absolute filesystem path.

## Develop alternatives

- Alternatives must differ meaningfully in information organization, action flow, state presentation, or progressive disclosure. Color, decoration, corner radii, and minor spacing changes alone do not constitute alternatives.
- Use comparable representative tasks and data across alternatives. Explain each alternative's main difference and tradeoff in one or two sentences. Every alternative must satisfy the task; do not pad the count with deliberately weak designs.
- Preserve the implemented visual language and unaffected page frame and action locations. Prefer cards where suitable, without replacing an effective existing organization just to introduce cards.
- Draw realistic product UI and controls rather than abstract wireframes. Keep essential actions and their relationships visible. For genuinely new surfaces, explicitly establish a baseline using the surrounding product instead of claiming an invented implementation exists.
- Maintain usability and useful information density: avoid large empty regions, meaningless repetition, narrow columns with unnecessarily tall cards, stacked status lines, and duplicate actions. Fit status, counts, and buttons into existing rows where appropriate.
- Choose split views, resizable panes, equal-height cards, and fixed summary areas according to the task. They are design techniques, not universal requirements. Business-specific widths, counts, batch rules, and layouts must not become cross-page defaults.

## Light mode for every design image

- Render **every design image in the product's standard light mode**, including all alternatives, states, iterations, SVGs, and raster previews. This applies to conversational concepts as well as formal deliverables.
- A dark reference is evidence for composition, hierarchy, interaction, and content, not an instruction to reproduce its dark palette. Preserve those properties and redraw the UI using the target product's actual light-theme tokens.
- Apply the light palette consistently to page frames, navigation, surfaces, controls, dialogs, text, borders, and status treatments. Do not invent a generic light style or merely invert screenshot colors.
- Preserve literal content colors in photographs, print sheets, QR codes, and other content islands; light mode governs UI chrome rather than recoloring the content itself.
- Before delivery, inspect every rendered image for compliance with the light palette as well as layout quality.

## Viewports and states

- Default to **one desktop viewport, 1440px wide**, with height determined by content. Follow a user-specified width instead. Draw additional viewport sizes only when explicitly requested.
- Still consider operation on smaller desktop windows, use of larger displays, long text, and large datasets. Briefly explain resizing behavior when useful, without generating unsolicited viewport variants or claiming untested responsive behavior was verified.
- **Draw relevant key states by default.** Depending on the task these may include empty/populated, single/multiple items, processing, completed, failed, partial completion, missing input, or pending action. Do not manufacture irrelevant states to fill a checklist.
- Mix states that can coexist in one list or card collection within the same image. Check alignment and action placement with long titles, completed items, and items needing attention together. Draw mutually exclusive page states separately and label the scenario.
- Show only applicable objects and actions. For example, a single-batch case should not invent a second-batch placeholder or duplicate equivalent current-batch/all-batch downloads. Generalize the principle, not the batch-specific behavior.
- Label example data as illustrative and keep counts internally consistent. Do not equate generation with delivery, acceptance, or user confirmation.

## Draw, inspect, and show

1. Create SVG files using the actual product baseline. Keep text, shapes, and controls editable as SVG elements; follow additional format requirements when producing a formal repository artifact.
2. Rasterize and actually inspect every SVG with available rendering and image-viewing tools. Fix clipping, overlap, unreadable text, incorrect icons, and alignment errors. Do not claim visual inspection based only on XML validity or file creation.
3. **Deliver every design as an SVG rendered inline in the conversation.** The user must see each image without clicking anything. Do not send PNG/JPEG previews, file links, or "open SVG" links to the user; raster images exist only for your own inspection in step 2.
4. Use the host's inline SVG mechanism:
   - Claude (Code tab, claude.ai, desktop): pass the SVG markup to the inline visual widget tool (`show_widget`; load its `read_me` first if required). Give the root `<svg>` a `viewBox` and `width="100%"` without a fixed pixel width so it scales into the chat column, and add `role="img"` with `<title>` and `<desc>`. Send one widget per alternative or state, each preceded by a one-line caption in prose. Keep product colors literal — a mockup is a light-mode content island, not host chrome.
   - Codex: embed the SVG file with Markdown image syntax and an absolute local path resolved from the current checkout, `![Alternative A](/abs/path/alternative-a.svg)`, so the client renders the SVG itself.
   - Strip editor-only bloat before sending (repeated font-family attributes, default attributes, excess float precision) so large mockups fit in one call; never drop visible content to save size.
5. If the host genuinely cannot render SVG inline, say so plainly and ask how the user wants to view the designs; do not silently substitute bitmaps or links. Do not publish or upload private artifacts merely to obtain an image URL without authorization.
6. Respond to layout or state corrections by redrawing and showing the updated images. Keep explanations focused on the change, preserve the selected direction, and avoid asking the user to restate confirmed requirements.

## Completion checks and boundaries

- The alternative count matches the invocation and current iteration stage; differences are substantive.
- Visual and interaction choices are grounded in actual evidence, with assumptions and illustrative data identified.
- The viewport is 1440px or the requested width; no unsolicited multi-size drawing was added.
- Relevant states are shown, coexistence is checked, and counts and applicable actions agree.
- Every image uses the product's standard light palette, regardless of reference theme, and was rendered and inspected; controls and long content remain legible and correctly placed.
- The selected page-level layout principle holds throughout the page. Separate state illustrations have not accidentally become extra product sections.
- Every design reached the user as an inline-rendered SVG, with no PNG previews or file links sent; accurately report any rendering, inspection, or display limitation.
- Design discussion alone does not authorize application changes, formal plans, reference-document synchronization, commits, pushes, or deployment. Perform those only within the user's actual requested scope and the repository's applicable workflow.
- Keep chat in the user's language. Skill instructions and metadata are English; preserve the product's literal UI language in mockups.
