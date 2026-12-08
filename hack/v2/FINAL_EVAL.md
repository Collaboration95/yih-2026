# v2 final evaluation: judge-persona panel (stage 10)

Five Gemini 4 Neon judges, each in a persona drawn from the likely first-cut panel (hack/reviews/v2-judge-lens.md §2), scored the three v2 finalists on the PS gate + rubric (`0.25N+0.25F+0.20E+0.20S+0.10P`). Each judge read the SPEC, the PACK and the wireframe preview. Full reviews: `hack/v2/reviews/panel-*.md`. The independent review thread's scores (`hack/reviews/v2-gen2.md`) are shown for comparison.

## Scores
| Judge persona | Hi-Lite v2 | Care Label | Plus-One |
|---|---|---|---|
| Community MH practitioner (IMPART / CCSS) | 6.05 · gut 6 | 6.75 · gut 7 | **7.55 · gut 8** |
| PAYM grassroots organiser (Rivervale CC) | 6.60 · gut 6 | **7.90 · gut 9** | 7.10 · gut 7 |
| NYC officer | 5.85 · gut 5 | **7.30 · gut 8** | 6.85 · gut 7 |
| Youth organiser (The Youth Side) | 6.75 · gut 7 | **7.75 · gut 9** | 6.35 · gut 6 |
| NUS FASS academic | 6.70 · gut 7 | 5.85 · gut 5 | **7.20 · gut 8** |
| **Panel average** | **6.39** | **7.11** | **7.01** |
| Rank count (1st / 2nd / 3rd) | 0 / 2 / 3 | 3 / 1 / 1 | 2 / 2 / 1 |
| PS gate (median) | 7–8 | 9 | 8 |
| Review thread (gen 2) | 8.25 (its single pick) | 7.70 | 7.60 |

**Reading:** each finalist wins a different seat, which is what a top 3 for three build loops should look like.
- **Care Label** wins the community/youth seats: PAYM, NYC and The Youth Side ("the only one my friends would actually make"; "runnable at Rivervale CC next month, offline"). It hits all 3 PS outcomes. It loses with the academic on evaluation design.
- **Plus-One** wins the clinical seats: the practitioner and the academic ("safest peer boundaries, best handoff to real services, cleanest active-control pilot"). It loses with the youth judge on "why not just text my friend?".
- **Hi-Lite v2** has the most original insight (the no-rewrite coaching and the benevolent-stigma Balance Beam) and the strongest paper fit, so the review thread ranks it first. The panel marks it down for 1 am friction, a solo app with no community hook, and putting a teen in charge of a crisis checklist.

## What every judge flagged → status
| Finalist | Issue | Status |
|---|---|---|
| All | Wireframe didn't match the safety/privacy SPEC | **Fixed**: three Neon audit+fix passes, plus orchestrator post-panel edits |
| Care Label | 995 footer missing on the tag and move card | **Fixed** (every export, card and sheet) |
| Care Label | Impossible "rough day" badge; pre-filled "Ms Tan" contact | **Fixed** (removed; contacts blank, offered in the order counsellor / mindline / trusted adult) |
| Care Label | "Calm-day preference" trap: prolonged withdrawal can be a warning sign | **Fixed**: the label boundary now reads "Longer, or worried? Check in today." (SPEC + wireframe) |
| Care Label | Pilot design: contamination and minors' ethics | SPEC: same outcome in both arms. *Build thread:* pilot slide says 18+ first, IRB-style consent/assent for minors, separate groups per arm |
| Plus-One | Time and place leaked into the pass vs the PACK's generic link | **Fixed**: "Time & place: in your chat" (SPEC + wireframe) |
| Plus-One | "Why not just text my friend?" | **Fixed in SPEC**: the output is a natural WhatsApp message you send yourself, plus an optional "how to be my +1" card |
| Plus-One | No group activity for grassroots | *Build thread / PACK:* a "Spotter Pact" CC station where pairs trade +1 kopi vouchers (optional) |
| Hi-Lite | "⚠ worried they may be unsafe" buried | **Fixed** in the SPEC (first and largest); wireframe audit running |
| Hi-Lite | Minors' drafts to a cloud LLM | **Fixed**: real conversations are on-device only, and the cloud is for fictional practice only |
| Hi-Lite | 1 am friction / solo app | **Fixed in SPEC**: a group-first "Marker & Beam" table game (peer-supporter clubs, CCAs, PAYM youth nights), with the app as the QR takeaway. 18+ IHL peer supporters first |

## Orchestrator recommendation (if the team submits one)
1. **Care Label**: the highest panel average and 3 of 5 first places. All 3 PS outcomes, the cutest, partner-runnable with paper tags, and about S$0/month to run. The risk is evaluation rigour, so lead the pilot slide with a clean design.
2. **Plus-One**: the safest with clinical judges. It's the best answer to the organisers' own help-seeking references (BtL willingness fell; NUS self-reliance; NPHS 2025 professional-help willingness 64.0% → 53.6%).
3. **Hi-Lite v2**: the best paper-to-mechanism fit (HAILEY + the Hart 2022 intention–action gap). Pitch it group-first.

All three go to build loops (TOP3.md). Sol's final claim check (`hack/v2/reviews/sol-claims.md`) edits the packs in place.
