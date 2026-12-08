# Mental Health Panel Review — Academic Researcher (NUS/NTU)

Unusually for a hackathon, all three packs avoid conflating NUS YEAR with NYMHS and cite real papers with caveats. Honest caveats, however, do not rescue confounded pilots or wireframe drift.

## 1. Hi-Lite — 7.40/10

- **N (25%): 6** — Two macro stats (70% NYMHS; >2,200 HPB peer supporters), empty `[XX]%` survey placeholders, and no evidence that peer-reply freezing drives youth harm.
- **F (25%): 8** — Credible IHL/PSL channel and constrained JSON design; `preview.png` buries `995` under step 3 and mocks an infeasible lockscreen overlay.
- **E (20%): 8** — Strongest anchor (Sharma et al. 2023 HAILEY, *Nat Mach Intell*), honest untested-adaptation caveat, clear no-rewrite wedge.
- **S (20%): 8** — Best pilot (controlled vs static tip card, blinded vignette ratings, helper WHO-5), though missing a named empathy rubric and power calculation.
- **P (10%): 7** — Sharp 1:14 am hook and restrained claims, undercut by wireframe drift.

**Better than typical:**
- Treats HAILEY's adult-rewrite gains (+19.6%/+38.9%) as non-transferable; puts recipient clinical outcomes out of scope.
- Tracks helper WHO-5 alongside blinded ratings—rare attention to peer-helper burden.

**What's bad:**
- `PACK.md` objection: *"Picture someone who's done that training. It's one in the morning… What might help them put what they learned into words?"* — anecdote replacing needs evidence.
- Wireframe drift: `PACK.md` promises one move and `995` first, yet `preview.png` stacks two moves (`"name the feeling · ask one thing"`) and puts `"1 ask directly"` above `995`.
- Never specifies a validated empathy rubric (e.g., HAILEY's EPITOME) or tests unassisted transfer once closed.

**Question:** Which validated rubric will blinded raters use, and how will you separate genuine skill gain from in-app scaffolding?

## 2. Parrot First — 7.05/10

- **N (25%): 8** — Cleanest SG epidemiology (NYMHS, NPHS, mortality, mindline 1771, NUH/IMH waits), though pediatric waits mismatch an 18+ pilot and survey data are missing.
- **F (25%): 7** — Realistic 18+ consent scoping and clipboard handoff; unconfirmed mindline alignment and abuse-disclosure edge cases remain risky.
- **E (20%): 6** — Candid about the evidence gap, but pads five adjacent studies and contradicts "verbatim echo" in the wireframe.
- **S (20%): 7** — Validated youth scale (GHSQ) plus info-card control, but 7-day contact will be underpowered in a general campus sample.
- **P (10%): 7** — Strong "first message is a wall" framing and "Not mindline" badge, hurt by echo-vs-rewrite drift.

**Better than typical:**
- Uses a validated scale (GHSQ), includes an active control, and candidly reports null/mixed findings (Lubman OR=1.00 overall; Lindow unchanged intention).
- Scopes an 18+ opt-in pilot instead of hand-waving under-18 parental consent.

**What's bad:**
- `PACK.md` objection: *"Grounded in Help-Seeking Research"* and *"a verbatim echo the student can edit."* Zero cited trials test brief AI self-rehearsal, and `preview.png` rewrites `"um hi i don't know if this counts..."` into polished prose (`"Hi, I haven't been okay lately. Can we talk?"`).
- Detecting a 7-day contact lift over info cards needs far larger N unless recruiting distressed students—risking a false-negative kill.
- Mixes NUH/IMH pediatric specialist waits/no-shows with young-adult 24/7 WhatsApp initiation.

**Question:** What baseline 7-day contact rate powers your sample size, and how is Pip's rewritten line still a verbatim echo?

## 3. Worry Bird — 6.40/10

- **N (25%): 7** — Accurate NYMHS age bands (33.8%/34.1%) and NYC study-stressor data with no YEAR conflation, but zero primary survey data.
- **F (25%): 7** — Feasible low-cost PWA and local expiry; under-18 consent and cloud zero-retention add friction.
- **E (20%): 6** — Accurately states Dippel's small effects (`d=0.313/0.189`) and LaFreniere's N=29 GAD sample, yet kitchen-sinks three paradigms and overlaps Worry Watch/WorryTree.
- **S (20%): 5** — Uninterpretable single-arm pre/post pilot across prelims using an adult scale unverified for under-18s.
- **P (10%): 7** — Sticky metaphor and frank caveats, undercut by a pop-psych tagline and biased wireframe.

**Better than typical:**
- Reports exact meta-analytic effects (Dippel 2024) and flags the dose gap vs McGowan & Behar's 30-min/day protocol.
- Excludes trauma/abuse and refuses to present the personal tally as a validated score.

**What's bad:**
- `PACK.md` objection: *"In Kai’s week? Most never hatch."* Still sells LaFreniere's N=29 GAD result as pop-psych, while `preview.png` panel 6 shows only `"didn't happen"`—nudging confirmation bias on an unfalsifiable worry (`"letting mum down ×8"`).
- `PACK.md` objection: *"Confirm age suitability before using the past-week PSWQ pre/post"* — uncontrolled pre/post across prelims is confounded by exams ending, and under-18s need PSWQ-C.
- Bundles postponement, outcome checks, action planning, and Kross distancing with no way to isolate active ingredients.

**Question:** How do you separate app effects from exams ending in an uncontrolled PSWQ pilot, and how can `"letting mum down"` "hatch" overnight?

## 4. Ranking & Bench

1. **Hi-Lite (7.40)** — Best evidence-mechanism fit and only evaluable pilot.
2. **Parrot First (7.05)** — Strongest SG needs framing and validated scale, weakened by indirect evidence and power gaps.
3. **Worry Bird (6.40)** — Memorable UI, weakest evaluation design and most mechanism drift.

**Bench:** None beats Hi-Lite today, though **`bet-you-wrong`** (1:1 fidelity to Liu et al. 2023's expectancy-violation paradigm) or **`fortnight-crumb`** (structured 2-week summary bridging the 26-day wait) would rival Worry Bird once specced.
