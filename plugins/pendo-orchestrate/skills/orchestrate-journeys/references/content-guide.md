# Guide content (Orchestrate journeys)

**Validation:** `Pendo:updateOrchestrateGuideContent`, `Pendo:addOrchestrateJourneyGuideNode` and `Pendo:cloneOrchestrateJourneyGuide`
tool descriptions, parameter schemas, and error messages.
**This file:** workflow only, not the full validation contract.

Use when the user asks to **add, copy, write, or update** a guide step on a journey. Run
`references/identify-journey.md` first when editing an existing journey. For email steps, see
`references/content-email.md`.

On an existing journey, a guide is created **only** with `Pendo:addOrchestrateJourneyGuideNode` or `Pendo:cloneOrchestrateJourneyGuide`.
Never use `Pendo:createGuideFromHtml` or another standalone guide tool: `Pendo:addOrchestrateJourneyGuideNode` never attaches an
existing guide, so a standalone guide would stay outside the journey.

Journey must be in **draft or review** to add, copy or write a guide step. Other statuses are rejected: read the
tool error and tell the user (saving HTML returns `field_not_editable`). A journey can hold at most **20 message steps** (emails and guides).

`Pendo:updateOrchestrateGuideContent` only works on **HTML editor** guides.

- A guide can be added with `Pendo:addOrchestrateJourneyGuideNode` in any app, but its content can only be written in standard web apps. For mobile and extension apps, `Pendo:updateOrchestrateGuideContent` returns a capability error: relay it and point to the Orchestrate UI.
- A copied guide works only if its source guide was an HTML editor guide. Otherwise the server rejects it:
  relay the error, point to the Orchestrate UI, and do not retry.

---

## Add a new guide step

1. Identify journey if needed, then `Pendo:getOrchestrateJourneySteps`. Stop unless status is draft or review, or if
   `stepCount` is 20.
2. Pick the `edgeId` of the edge where the guide goes (the tool description explains how to resolve it).
3. `Pendo:addOrchestrateJourneyGuideNode` with `journeyId` and `edgeId`. Optional: `guideName`, `durationInDays`,
   `rawHtmls` (one full HTML string per in-app step).
4. Keep the returned `guideId` and `journeyUrl`. Without `rawHtmls` the step is an empty placeholder.

Every call creates a **new** guide. It never attaches an existing one.

---

## Copy an existing guide into the journey

1. `Pendo:listGuides` to find `sourceGuideId`. If two or more guides match the name, list them and ask the user.
2. `Pendo:getOrchestrateJourneySteps` (same status and 20-step checks), then resolve `edgeId` as above.
3. `Pendo:cloneOrchestrateJourneyGuide` with `journeyId`, `edgeId`, `sourceGuideId` (optional `name`).

The source must be in the **same application**, standalone or in a journey. NPS, form, watermark, Resource Center, announcement, email and raw-HTML (`editorType` `html`) guides cannot be copied. If the server rejects the source
(`validation_error`), relay the reason and do not retry.

---

## Write or update guide HTML

1. `Pendo:getOrchestrateJourneySteps`. The guide step's `messageId` is the `guideId` on
   `Pendo:updateOrchestrateGuideContent` (a new step's `guideId` also comes back from the add or clone response).
2. Draft one HTML string per in-app step. `rawHtmls` length must **match the guide's current step count**.
3. Call `Pendo:updateOrchestrateGuideContent`. Then tell the user what the tool returned (`resultSummary`,
   `journeyUrl`); do not claim the guide was previewed in the UI unless the user did.

On save failure, read the **tool error message** first, then adjust and retry once.
