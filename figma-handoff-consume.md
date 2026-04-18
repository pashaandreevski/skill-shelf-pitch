# Figma handoff — Consumer loop (Alexa)

> Visualise the **consumer loop** in high fidelity for slide 6 of the deck. This is the emotional turn of the pitch — the "Shelf opens itself" moment.

---

## Scope — 4 screens + 1 Shelf detail view

Screen ratios: **1440 × 900** each. Langdock UI recreated from `assets/langdock-refs/`.

### Screen A — Blank chat, messy prompt
- Anchor on reference `assets/langdock-refs/01-new-chat-linear.png` (empty new chat state).
- Sidebar exactly matches Langdock: `New chat` is **active / highlighted**. Projects section does *not* have `Q1 Competitor Benchmark` highlighted (Anxious learner isn't in that project).
- Main area: the Langdock droplet logo watermark centred (same as empty state). No chat bubbles yet.
- Bottom input with the text already typed: *"i need to benchmark our competitors for Q2 but idk where to start"* — cursor blinking.
- Small greyed timestamp above the input: `Friday · 14:02` — subtle deadline cue.
- Tone: the screen should *feel* the panic without being dramatic. Normal Langdock, slightly anxious user.

### Screen B — The Shelf opens itself
- Same background as A, but at the very moment of typing the Shelf surfaces **before the send button is hit**. This is the magic.
- Right-side `SidebarSuggestion` slides in — 360px wide, half-height, top-right. Not a modal; non-blocking.
- Inside the sidebar, the `ShelfSkillCard`:
  - Eyebrow: `SHELF · YOUR COLLEAGUE ALREADY SOLVED THIS` (Langdock blue, tiny)
  - Row: neutral silhouette avatar · `Competitor Benchmark Matrix` (bold) · `by Power user · Marketing` (muted)
  - Chips: `● 9.4 / 10 outcome` (green) · `used by 4 on your team` (grey) · `published 3 days ago` (grey)
  - Provenance snippet (small expandable): "Uses Web search + Deep research · outputs CSV + exec summary"
  - CTAs: `Run Skill` (blue primary) · `Preview` (ghost)
  - Footer line: `See 2 more Skills on the Shelf →` (tertiary, underlined)
- Motion note: sidebar slides from right, 200ms ease-out, 8px y-translate in. Do **not** slide from bottom — we want it peripheral, not demanding.

### Screen C — Skill runs
- Anchor on reference `assets/langdock-refs/02-sales-chat-integrations.png` (to mirror the power user's Screen A from the producer loop — visual rhyme matters).
- User bubble: `▶ Ran Skill · Competitor Benchmark Matrix` — distinctive "Skill run" style (small runbox icon, outlined border).
- Assistant response: identical structure to the producer loop's Screen A — matrix preview + exec summary + `✅ Competitor_Matrix_Q2.csv exported`.
- Quiet badge: `● 9.1 / 10 outcome` — slightly lower than Power user's 9.4 (we're honest; it's a re-run, not a magic copy).
- Side note: keep Anxious learner's sidebar `New chat` highlighted — the chat auto-named itself `Q2 Competitor Benchmark`.

### Screen D — Slack bridge
- Fullscreen-size Slack-style DM composer overlay, but native-looking (not modal).
- Header: `#dm-power-user` in Slack aubergine `#611F69`.
- Recipient line: `To: **Power user** · context shared: Competitor Benchmark Matrix · Q2`.
- Pre-filled body:
  > Hey — I just ran your **Competitor Benchmark Matrix** Skill for Q2 🙌
  >
  > Quick question on how you scored positioning for competitor #4 — can I pull it into the deck as-is?
- Buttons: `Send` (aubergine primary) · `Edit draft` (ghost)
- Small attribution footer: `Opened from Langdock · Skill Shelf` (tertiary).
- Tone: warm, pre-filled but editable. The point is to lower the cost of reaching out — not to remove the human.

---

## Shelf detail view (bonus, only if time)

- Full-page `Skill Shelf` at `/shelf` inside Langdock.
- Top-level: category tabs `All · Marketing · Legal · HR · Ops` — with Marketing pre-selected.
- Grid of `ShelfSkillCard`s (same component as in Screen B).
- Sort options: `Most used by my team` (default) · `Highest outcome` · `Newest`.
- Top card: the `Competitor Benchmark Matrix` we've been telling the story about.
- Empty states: warm illustration, one line of copy *"Great chats become Skills. Keep working."*

---

## `ShelfSkillCard` component (reused in deck slide 4 mini-diagram, slide 5 publisher preview, slide 6 sidebar, Shelf detail)

```
┌──────────────────────────────────────────┐
│ SHELF · 3 days ago                       │
│                                          │
│ 👤  Competitor Benchmark Matrix          │
│     by Power user · Marketing            │
│                                          │
│ ● 9.4 / 10 outcome  ·  used by 4 on      │
│ your team                                │
│                                          │
│ [ Run Skill ]   Preview                  │
└──────────────────────────────────────────┘
```

- Card size default: 340 × 200.
- Radius 14, 1px border `#E5E7EB`, shadow only on hover (`0 14px 40px rgba(11,13,18,0.10)`).
- Never shows the producer's face. Neutral silhouette only. No name — just role label.

---

## Tone rules for consumer side

- The sidebar is **tiny and dismissible**. It never blocks a send. It never demands attention.
- We don't say "We recommend" — we say "Your colleague already solved this." Attribute the help to a human, not the AI.
- Slack bridge is opt-in. Pre-filled context respects that deep knowledge transfer is human work.
- If the user dismisses the sidebar, it should not return for 24h on the same task.

---

## Deliverables into the deck

Export each Figma screen as 1440×900 PNG @2x and drop into `fun/XDesign hackathon/assets/figma-consumer/`. These are the Figma fallbacks if Pasha's HTML needs reinforcement live.
