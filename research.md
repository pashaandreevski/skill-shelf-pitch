# Skill Shelf — Research brief

> Inputs that justify the concept. Use this as the Q&A backup for the pitch.

---

## 1. Langdock — what we're building for

- European AI adoption platform, **5,000+ customers**. Product = Chat + Workflows + Agents + Integrations + API. ([langdock.com](https://langdock.com/))
- EU-hosted, **ISO 27001 + SOC 2 Type II + GDPR**. Security-first and model-agnostic are the wedges vs Microsoft Copilot and Glean. ([EuroAlternative](https://euroalternative.eu/langdock))
- Real job-to-be-done for their customers is **AI adoption across the org**, not just a chat UI. Case studies prove the pattern:
  - **Merck** — scaled "myGPT Suite" powered by Langdock to 33,000 MAU, 3,000+ internal agents created. ([Merck customer story](https://www.langdock.com/customer-stories/merck))
  - **Home24** — broad adoption via an **"AI Champions" multiplier model + "AI Week"** company event. ([Home24 customer story](https://langdock.com/customer-stories/home24))
  - **Personio** — 400+ users empowered with agents, **75% time savings** for reference customer searches. ([Personio customer story](https://www.langdock.com/customer-stories/personio))

**Implication**: peer-multiplier adoption is *already* Langdock's playbook. Skill Shelf is the productised version of "AI Champions + AI Week."

---

## 2. Why this problem is real (sources to cite on stage)

- **85% of desk workers** say they don't have adequate AI training. — [Slack State of Work 2024 · microlearning experiment](https://slack.com/blog/productivity/try-this-experiment-with-your-team-at-work-ai-microlearning)
- **47% of AI users** don't know how to achieve the productivity gains employers expect; **77%** say AI *increased* their workload. — [Upwork Research Institute via the-decoder](https://the-decoder.com/managers-bet-on-ai-to-boost-productivity-but-workers-feel-overwhelmed-and-ill-equipped)
- **Only 6%** of workers feel very comfortable with AI — the other **94%** need a peer to copy from. — [Amit Kothari, The peer learning approach to AI adoption](https://amitkoth.com/peer-learning-ai-adoption/)
- **Peer learning retains 90% vs 5% for lectures** — 18× more effective. **70%** of AI implementation pain is people & process, not tech. (same source)
- **Slack microlearning experiment** (small controlled test): AI comfort 43% → 72%, daily AI use 19% → 48%, 87% shifted to a positive view of AI. ([Slack blog](https://slack.com/blog/productivity/try-this-experiment-with-your-team-at-work-ai-microlearning))
- **Prompt-sharing decay is documented**: prompts scatter across Slack, Docs, screenshots; no version control; no discovery. ([cvibe](https://cvibe.dev/), [Prompt Wallet](https://www.promptwallet.app/blog/how-teams-share-ai-prompts-without-losing-control/))
- **79% of organisations** report challenges adopting AI in 2026; **75% of execs** admit their AI strategy is "more for show." ([Writer 2026](https://writer.com/blog/enterprise-ai-adoption-2026/))
- Reddit texture (qualitative): AI use is real but *hidden* at work — people use it, feel self-conscious, and knowledge transfers through DMs and dies there. ([r/sysadmin discussion](https://www.reddit.com/r/sysadmin/comments/1rasadb/whats_your_best_use_case_for_ai_in_your_company/))

---

## 3. What the brief asks for, and how Skill Shelf answers

| Brief ask | Our answer |
|---|---|
| "Discovery — effortless to find relevant content fast" | Zero-search. The Shelf opens itself in the chat when the task is detected. |
| "Trust — signal quality in user-generated content" | Background outcome score (9.4/10), author chip, "used by 4 on your team" trust signal, provenance = the real chat. |
| "Contribution — lower the barrier enough that people actually do it" | Auto-capture. The user doesn't write a lesson; AI wraps their chat into a Skill with one tap. |
| "Fun and gamified, encouraging learning" | Light-touch: score shown privately to author, "top Shelf contributor" tag, impact = hours saved for others. No leaderboards by default. |
| "Calm, minimal design with strong hierarchy and whitespace" | Warm bg `#F7F6F3`, one idea per slide, Langdock blue used sparingly, Inter typography. |
| "Warm enough that someone anxious about AI feels welcome" | Tone of voice across nudges is celebratory, not pushy ("great chat" not "publish now"). Anxious learner persona is never shown as failing — only as enabled. |
| "Doesn't feel like another learning platform nobody finishes" | There is no "library to visit". The Shelf comes to the user. Contribution is passive. |
| "Different ways of sharing knowledge" | Skills (runnable), replayable traces (provenance), and Slack bridge (human follow-up). Three surfaces, one system. |

---

## 4. Why Skill Shelf beats the alternatives

| Alternative | Why we beat it |
|---|---|
| **Public For-You feed** (TikTok-like) | Doesn't respect Langdock's EU / GDPR / SOC 2 DNA. Merck and Personio do not buy public feeds. |
| **LinkedIn Learning-style paths** | The brief literally warns against "another learning platform nobody finishes." Passive contribution kills this. |
| **Static prompt library** (cvibe, PromptVault) | Copy-paste decay. No outcome scoring. No context-aware retrieval. No author bridge. |
| **Microsoft Copilot knowledge mining** | Copilot doesn't own the chat trace across your company. Glean doesn't either. Neither can score outcomes in real time the way Langdock can. |

The moat: **to score and match outcomes in real time across the company, you need to own the chat surface.** Langdock does. Copilot and Glean don't.

---

## 5. Numbers to have ready (in case judges ask)

- Time to publish a Skill: **~10 seconds** (one tap + review).
- Time to consume a Skill: **~4 seconds** (one click).
- Time saved per consumer, per benchmark: **~4 hours** (vs starting from scratch).
- Time saved per producer, per week: **~1 hour** of unanswered DMs.

(Numbers are directional estimates based on the Slack microlearning experiment and the Personio 75% time-savings benchmark. Use only if asked.)

---

## 6. Open questions post-hackathon (for roadmap slide if needed)

- How should outcome scoring be tuned to avoid false positives? (confidence threshold, user feedback loop)
- Should Skills be forkable / editable by the consumer, or always run as-is?
- How does a manager curate the Shelf (pin, feature, deprecate)?
- Are Skills scoped to workspace / team / whole org by default?
