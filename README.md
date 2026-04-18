# Skill Shelf · LangDog · XDesign Hackathon

> The shelf where your company's best AI work lives.

**Team LangDog** — Pasha (product / vibe coder), Catalina (UX), Alexa (UX)
**Built for** the Langdock XDesign hackathon brief ("AI University")
**Pitch length** 2 minutes
**Demo scenario** Marketing team running a Q2 competitor benchmark

---

## One-liner

Skill Shelf is an **internal-only** Company Skill Library inside Langdock. AI scores every chat in the background, invites the power user to publish their successful chat as a reusable Skill in one tap, and surfaces that Skill to a struggling colleague the moment they start a similar chat — with a Slack bridge when they need a human follow-up.

Two loops:

- **Producer loop** · Power user → their chat scores 9.4/10 → gentle nudge → one-tap publish → Skill is live in Agents.
- **Consumer loop** · Anxious learner → starts a messy prompt → sidebar surfaces the Skill in context → run it, or message the author on Slack.

---

## How to present

1. Open `pitch.html` in Chrome / Safari. Ideally full-screen (press `F`).
2. Navigation:
   - `→` / `Space` / click anywhere on slide → next
   - `←` → previous
   - `1..7` → jump directly to that slide
   - `F` → toggle fullscreen
3. The deck auto-scales to any projector (16:9, 1440×810 base).

---

## Files

| File | What |
|---|---|
| `pitch.html` | The 7-slide 2-minute pitch deck — self-contained, no build |
| `script.md` | Word-for-word speaker script per slide, per speaker (Pasha / Catalina / Alexa) |
| `research.md` | Langdock investigation + pain-point proofs with sources |
| `figma-handoff-publish.md` | Producer-loop Figma spec for Catalina |
| `figma-handoff-consume.md` | Consumer-loop Figma spec for Alexa |
| `assets/langdock-refs/` | 6 reference Langdock UI screenshots used as visual source |

---

## 7-slide map

1. **Title** — Skill Shelf + team
2. **DM graveyard** — hook + problem (pitch idea 3)
3. **Personas BEFORE** — Power user · Anxious learner (pitch idea 2)
4. **Insight** — only Langdock sees every chat
5. **Producer loop** — demo, 4 frames: great chat → nudge → publisher → live
6. **Consumer loop** — demo, 4 frames: messy prompt → sidebar → Skill runs → Slack bridge
7. **Personas AFTER** + close — chips flipped, signoff

Timing: 5s · 20s · 20s · 15s · 30s · 20s · 10s = 2 min exactly.

---

## 3-hour sprint plan

```
00:00–00:20  Kickoff, concept and pitch lock (all three)
00:20–02:10  Parallel build:
             · Pasha   → pitch.html + producer/consumer demo frames
             · Catalina → Figma: publisher flow (see figma-handoff-publish.md)
             · Alexa    → Figma: consumer flow (see figma-handoff-consume.md)
02:10–02:30  Stitch Figma + HTML, review together
02:30–02:55  Dry-run 3× — Pasha, Catalina, Alexa handoffs
02:55–03:00  Buffer
```

Rehearse 3 times. A 2-minute pitch has no slack for hesitation.

---

## Design system (used by pitch.html and Figma)

- **Font**: Inter — 400 / 500 / 600 / 700 / 800
- **Palette**:
  - Langdock blue `#4C5CFC`
  - Ink `#0B0D12`
  - Muted `#6B7280`
  - Warm bg `#F7F6F3` (brief asks for "warm enough that someone anxious about AI feels welcome")
  - White `#FFFFFF`
  - Success green `#10B981`
  - Slack aubergine `#611F69` (DM cards only)
- **Radius**: 14 · 8 · 999
- **Shadow**: `0 4px 24px rgba(11,13,18,0.06)` on floating cards only
- **Tone**: calm, celebratory, never gamified. "Great chat." not "Earn points."
