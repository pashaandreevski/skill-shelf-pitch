# Figma handoff — Producer loop (Catalina)

> Visualise the **producer loop** in high fidelity for slide 5 of the deck. Goal: if Pasha's HTML demo breaks during the pitch, these Figma screens can carry the moment.

---

## Scope — 4 screens + 1 micro-interaction

Screen ratios: **1440 × 900** each. Langdock UI recreated faithfully from `assets/langdock-refs/` (sidebar, top bar, chat area, bottom input row).

### Screen A — Great chat, quietly scored
- Anchor on reference `assets/langdock-refs/02-sales-chat-integrations.png`
- Left sidebar: the full Langdock sidebar — `New chat`, `Search chats`, `Inbox`, `Agents`, `Workflows`, `Prompt library`, `Integrations`, sections `Agents`, `Workflows`, `Projects` (with `Q1 Competitor Benchmark` highlighted and pinned), `Today`, `Last 7 days`.
- Main area: completed chat. User prompt visible at top: *"Benchmark our top 5 competitors on pricing, positioning, features, GTM and risk. Use Web search + Deep research. Output a comparison matrix and an exec summary."*
- Assistant response with a real-feeling output block: a small table preview (Competitor · Price · Positioning · ✓/✗) + bulleted exec summary.
- Attachment chip: `✅ Competitor_Matrix_Q1.csv · exported`
- Quiet floating badge bottom-right of the chat area: **`● 9.4 / 10 outcome`** — green dot, white card, soft shadow. Do not place it over the input.
- Bottom input row same as Langdock: `+ · Web search · Deep research · Canvas · Image · 🎤 · ↑` — disabled state, greyed.

### Screen B — Warm nudge
- Same background as Screen A, but the chat fades to 60% opacity.
- A **NudgeCard** floats bottom-centre above the input row:
  - Eyebrow: `SKILL SHELF` (Langdock blue)
  - Headline: **Your top-scored chat this month.**
  - Body: *Add it to the Shelf so your team can run it too?*
  - Buttons: `Publish to Shelf` (blue primary) · `Not now` (ghost)
- Card style: white, `#E5E7EB` border, left border 3px Langdock blue, radius 14, shadow `0 14px 40px rgba(11,13,18,0.10)`.
- Micro-detail: a tiny "✨" next to the eyebrow. Do not overuse it anywhere else.

### Screen C — One-tap publisher
- Background chat fades to 35%.
- Right-side drawer slides in, 520px wide, full-height:
  - Header: `Publish to Shelf` · close icon
  - Field 1: **Title** · pre-filled `Competitor Benchmark Matrix` · subtle "auto-filled" tag
  - Field 2: **Description** · pre-filled *"Benchmarks up to N competitors across pricing, positioning, features, GTM and risk. Outputs CSV + exec summary."* · subtle "auto-generated" tag
  - Metadata chips row: `Secrets redacted ✓` (green) · `Sources cited ✓` (green) · `Marketing workspace` (blue) · `Requires: Web search, Deep research` (grey)
  - Optional preview card underneath — what the Shelf card will look like (use the same `ShelfSkillCard` spec from `figma-handoff-consume.md`).
  - Primary CTA: `Publish` (blue, full width)
  - Secondary: `Edit` (ghost)
- Tone of the publisher: respectful. The user shouldn't feel they're filling in a form — they're *reviewing* what AI wrote for them.

### Screen D — Live on the Shelf
- Match reference `assets/langdock-refs/05-agents-list.png` (Agents list).
- Top toast banner: `✓ Skill Shelf updated — Competitor Benchmark Matrix is live in Agents.`
- The new agent sits at the top of the list, with a `NEW` badge.
- Surrounding agents (taken straight from the Langdock reference): `LinkedIn Post Creator`, `Sales Email Writer`, `IT Help Desk`, `Field Incident Logger`, `HR Knowledge Hub`, `Statista Data Visualizer`, `Grammar & Spelling Checker`.
- Author row on the new agent: `By Power user · Marketing · 1m ago · Shared with Workspace`.

### Micro-interaction — publisher submit
- Loom-able 4-second clip of: nudge click → drawer slides in from right (180ms, ease-out) → Publish button fires → drawer collapses → success toast. No confetti. Calm.

---

## Anchoring details (so nothing feels invented)

- Sidebar item order matches Langdock exactly: `New chat` (⌘O) · `Search chats` (⌘K) · `Inbox` with numeric badge · `Agents` · `Workflows` · `Prompt library` · `Integrations`.
- Model pill top-left in the chat frame: `Sonnet 4.5` with the orange Anthropic dot.
- Bottom input chips labelled: `+`, `Web search`, `Deep research`, `Canvas`, `Image`.
- Score badge, nudge card, publisher drawer are the only 3 additions that are *new* to Langdock's UI — everything else must look native.

---

## Tone rules (these are deal-breakers)

- No confetti. No sparkles anywhere except one tiny ✨ on the nudge eyebrow.
- No "XP gained", no levels, no progress bars.
- Copy skews complimentary and private: "Your top-scored chat **this month**" — implies rare, celebrates quietly.
- Use `9.4 / 10 outcome`, never `9.4 score` — "outcome" reminds judges what's being measured.
- The nudge is **dismissible** and **dismissible quietly**. "Not now" — not "Cancel", not "No thanks".

---

## Deliverables into the deck

Export each Figma screen as 1440×900 PNG @2x and drop into `fun/XDesign hackathon/assets/figma-producer/`. Pasha will swap them into slide 5 if the HTML recreation needs reinforcement.
