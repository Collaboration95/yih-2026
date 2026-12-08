# PLAN: Youth Impact Hack 2026, Mental Health track

**Hard deadline: Wed 9 Dec 2026, 12:00 PM SGT** (submit the deck PDF link, the ≤5-min video link, team particulars and the description).
**This phase:** ideation and evaluation only. We do not build the product. The phase ends when 1–3 winning ideas plus wireframes are ready for the user to pick from.
Repo: https://github.com/Collaboration95/yih-2026 (private). Read EVENT.md and RUBRIC.md first.

## What "winning" means here (the user's brief)
- Genuinely useful **and** has a wow factor. A problem **everyone** relates to, with a one-line pitch.
- **Cute beats serious.** Judges pay lopsided attention to delightful, characterful projects. A desk pet, theatre curtains, a mascot.
- **One flow** with one wow moment. Not an overly technical platform.
- **Was not possible before LLMs** (or on-device AI), without forcing AI into everything.
- **Paper-anchored:** like the Parkinson's-from-speech example, pick a peer-reviewed method (expressive writing, Pennebaker; gratitude journaling; savoring; implementation intentions; voice biomarkers of stress; behavioural activation; self-distancing / "Ugh, Ethan" third-person self-talk; physiological sigh, Balban 2023; micro-breaks; and others), then build the product around it and show the paper on a slide.
- Singapore-local: PSLE/O/A-level/IPPT/NS stress, kiasu culture, CCAs, poly/ITE project crunch, HDB living, mindline.sg, CHAT, and so on.

## Pipeline (an evolution loop that runs until convergence)
| Stage | Who | Output |
|---|---|---|
| 0. Setup | root thread (Opus) | repo, EVENT.md, RUBRIC.md, PLAN.md, IDEAS.md, heartbeat |
| 1. Research | Gemini 4 Neon swarm + GPT-6.1 Terra (browser/computer-use paper search) | `hack/research/*.md`: SG youth mental-health stats (cited), existing solutions landscape, paper bank (methods we can productise), past hackathon winners in mental health |
| 2. Divergent ideation | Gemini 4 Neon swarm (several angles: desk pets, rituals, voice, social, games, physical/non-tech, SG-culture) | ≥ 40 raw ideas → `hack/ideas/raw/*.md` |
| 3. Basic review | GPT-6.2 Astra | sanity check: does it exist already? Is the claim safe? Is the stat real? Are the paper and method real? Kill or flag each idea |
| 4. Eval + cull | Opus orchestrator scores with RUBRIC.md (+W/R/C/L/B) | top ~20 in IDEAS.md, killed ideas in the graveyard with one-line reasons |
| 5. Evolution | Neon mutates/crosses the top ideas, Astra re-reviews, Opus re-scores | generation 2, 3, … converging to the top 3–5 |
| 6. Demo + pitch thinking | Opus + Neon | for each finalist: the 5-min video storyboard, the wow moment, the Q&A pre-empts, the paper slide |
| 7. Wireframes | Neon/Opus build the main flow as a minimal HTML or Excalidraw/tldraw sketch | `hack/wireframes/<idea>/` |
| 8. UI/UX audit | Gemini 4 Neon auditors | strip filler copy and "AI slop" text, check tone and cuteness, check accessibility |
| 9. Independent review | separate Opus 5.5 review thread | red-team each finalist as a sceptical judge → `hack/reviews/` |
| 10. Final eval | Gemini 4 Neon panel (judge personas) | final ranking, what's better and what's bad → `hack/FINAL_EVAL.md` |
| 11. Hand to user | root thread | short summary; user picks; then we build the deck, video and demo |

## Guardrails
- Keep good ideas forever. Delete only the clearly bad ones, but leave a one-line graveyard entry.
- Every idea keeps a **≤2-line summary** at the top of IDEAS.md so the user can skim.
- Never invent statistics or papers. Every citation needs a URL or DOI, and Astra spot-checks them.
- Safety by design for every idea: crisis escalation (SOS 1767, mindline 1771, 995; the IMH helpline 6389 2222 was retired Sept 2025 — never cite it), no diagnosis claims.
- No secrets or personal data in briefs. Team particulars are the user's to fill in.

## Heartbeat
A scheduled heartbeat (every ~20 min) reads this file, IDEAS.md and STATUS.md, nudges stalled threads, and appends a line to STATUS.md. Each orchestrator updates `hack/STATUS.md` after every stage.

## Threads
See STATUS.md for live thread links.
