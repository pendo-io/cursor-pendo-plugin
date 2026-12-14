# Journey graph patterns

**Authoritative:** `templateJson` JSON Schema on `Pendo:createOrchestrateJourneyFromJson` (fields, enums, wait
days, conditional split topology).

**This file:** topology only — how steps connect. Adjust names, ids, and wait days to match the user.
Audience, segments, schedule, and email and guide content live in other reference files — not here.

---

## Use case → pattern

| User intent (plain language) | Pattern |
|------------------------------|---------|
| Single email, built-in graph (marketing) | Built-in template — see `references/intake.md` for `Pendo:createOrchestrateJourneyFromTemplate` |
| Welcome or onboarding sequence (2 emails) | Pattern 1 |
| Re-engage inactive users, retention emails, win-back | Pattern 2 |
| Different follow-ups by behavior (after intro email) | Pattern 3 |
| Email first, then an in-app guide | Pattern 4 |

All custom graphs use `Pendo:createOrchestrateJourneyFromJson` — see `references/intake.md`.

---

## Pattern 1 — Two-email journey (welcome / onboarding)

```
Start -> [Welcome email] -> [Getting started tips] -> Exit
         wait: 3 days        wait: 1 day
```

Linear sequence. Wait before the gap goes on the **first** email (see schema for `durationInDays`).

---

## Pattern 2 — Three-email re-engagement / retention journey

Default topology when the user asks for a **retention journey**, **re-engagement**, or **win-back** emails
for inactive visitors.

```
Start -> [We miss you] -> [Here's what's new] -> [Last chance] -> Exit
         wait: 2 days      wait: 5 days         wait: 1 day
```

Linear sequence. Tune wait days and step names to match the user's request.

---

## Pattern 3 — Conditional split

Use when one intro email should branch to different follow-ups (e.g. engaged vs not engaged).

```
Start -> [Introduction] -> (conditional split) --Yes--> [Power-user tips] -> Exit
         wait: 1 day              |  (immediate)
                                  --No--> [Getting started guide] -> Exit
```

Split has **no wait**. Split **topology** is set at create; Yes/No **criteria** are not `templateJson`. After
create, set **Yes** criteria (saved segment) with **`Pendo:setOrchestrateJourneyConditionNodeRule`** — full workflow in
`references/configuration.md`. Compound or custom split rules — Orchestrate UI only.

---

## Pattern 4 - Email then in-app guide

Use when the user wants an email first and an in-app guide as the follow-up.

```
Start -> [Announcement email] -> [Feature guide] -> Exit
         wait: 2 days            wait: 1 day
```

A guide is a Message node, like an email. Two ways to build it:

- **At create:** in `templateJson`, add a Message node with `messageData.type` `Guide`, a `name` and
  `durationInDays`. Use `Pendo:createOrchestrateJourneyFromJson`.
- **After create:**
  1. Read the journey with `Pendo:getOrchestrateJourneySteps`. It must be draft or review.
  2. Take the `edgeId` of the email's outgoing edge.
  3. Add the guide on that edge with `Pendo:addOrchestrateJourneyGuideNode` or
     `Pendo:cloneOrchestrateJourneyGuide`.

On a guide step, `durationInDays` works like on an email: days to wait after this step before the next one
(default 1 when adding after create). Guide content details: `references/content-guide.md`.
