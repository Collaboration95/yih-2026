# 00 — Judge lens (written blind, before seeing the orchestrator's ideas)

Reviewer: independent Opus 5.5 review thread. Date: 2026-12-08.
Purpose: a sceptical model of the judges. Every gen review will be scored through this lens.

## 1. Who the judges probably are

The organiser is **The Youth Side**, a ground-up youth group supported by NYC. A web search found no public footprint for it, which is itself a signal: it's small, young and volunteer-run. The judges aren't published. My best guess at the panel (4–5 people):

| Persona | Likely background | What they lean in for | What makes them wince |
|---|---|---|---|
| **The practitioner** | Counsellor, social worker or youth worker from SAMH, TOUCH, CHAT @ IMH, a school counselling team, or a Limitless/Campus PSY-type org | Safety design, realism about how distressed youths actually behave, a handoff to humans | Anything that sounds like therapy, a diagnosis, or "AI replaces counsellors" |
| **The NYC / public-sector officer** | NYC, MOH Office for Healthcare Transformation, HPB, MOE | Fit with the national strategy (National Mental Health & Well-being Strategy 2023, Tiered Care Model), a scale path through schools, low cost | Shiny tech with no adoption path. Data/PDPA hand-waving. Anything that could become a headline. |
| **The youth-org founder** | A peer from The Youth Side's network, early-20s, maybe ran a ground-up initiative | Relatability, "I would actually use this", vibes, a strong brand | Corporate-sounding solutions and slides full of jargon |
| **The tech / startup person** | An engineer or VC-adjacent person, maybe a sponsor | A real demo, a clear "why now", plausible unit economics | "We use AI" with no specific mechanism. Wrapper apps. |
| **(Possible) academic** | An NUS/NTU psych or public-health researcher | A real paper, honest effect sizes, a measurable outcome | Overclaiming an effect size, citing pop-psych, mixing up YEAR (NUS, ages 10–18) with NYMHS (IMH, ages 15–35) |

**Implication:** the median judge is **not technical** and **is protective**. They score on the T&C rubric, but a 5-minute pitch is remembered as a feeling plus one moment. Prototypes are optional per T&C, so the demo counts only when it makes N, F or E more believable.

## 2. What they will reward (mapped to the rubric)

- **N 25%: Needs.** A named pain point, not "youth mental health is a crisis". Example: "the 9 pm night before the H2 Chem paper", "the sian after IPPT fail", "the group-chat silence after you overshare". Real stats with the right source. **Primary data from peers** (even 15 survey responses plus 5 quotes) separates teams more than anything else, because almost nobody does it in 3 days.
- **F 25%: Feasibility.** A first step that already works (demo or WhatsApp/Telegram bot), a pilot partner by name (a school counsellor, a CCA, a poly student-care office), a cost per user, and **a crisis path drawn as a diagram**.
- **E 20%: Existing solutions and innovation.** An honest comparison table (mindline.sg, which embeds the Wysa chatbot; CHAT; Limitless; TOUCHline; Calm/Headspace; Finch; ChatGPT itself). Then **one sentence** on what's new. The strongest "new" is a **peer-reviewed method that used to need a human facilitator, now delivered at the moment of need by an LLM**.
- **S 20%: Impact and sustainability.** A validated outcome measure (WHO-5, PHQ-2/GAD-2, PSWQ for worry), a behavioural proxy, and who pays (school licence, NYC Youth Action Challenge-type grant, or near-zero running cost).
- **P 10%: Presentation.** A one-line pitch, a character, and calm, specific Q&A answers.

## 3. What they will punish

1. **"AI therapist" framing.** After Koko's 2023 GPT-3 peer-support experiment, NEDA's "Tessa" chatbot giving weight-loss advice (2023), and the 2024 Character.AI teen-suicide lawsuit, any team that puts an LLM *between a distressed teen and a human* starts at a deficit with practitioner judges. Safer framing: **the AI is a tool the youth uses on themselves, or a coach for a human helper**, never the counsellor.
2. **No crisis path, or a crisis path as a footnote.** "We'll show a hotline number" is the bare minimum, not a design. Judges want: detect, gently pause the cute UX, warm handoff (SOS 1767 call or the SOS CareText WhatsApp 9151 1767, mindline 1771, IMH 6389 2222, 995 if imminent), and no gamification of distress.
3. **"Just another app."** A meditation, mood-tracker, journaling or chatbot app with a new skin. Judges have seen 50. Retention is the killer question: most mental-health apps lose the large majority of users within weeks.
4. **Overclaiming.** "Reduces depression by 40%" from a single lab study. Ramirez & Beilock 2011 is a good example: it's famous, but the FORRT replication atlas lists a failed replication. Say "a promising method, and we'll measure it".
5. **Diagnosis or screening from passive signals** (voice, typing, phone use) aimed at minors. That triggers PDPA, consent, false positive and stigma objections at once. Avoid unless it's purely self-facing and opt-in.
6. **Collecting minors' sensitive free text on a server** with no story about retention and access. JC/ITE students can be under 18.
7. **Cuteness that trivialises.** A dancing mascot next to "I want to disappear" is a horror moment in the video. The mascot must **change register** (go quiet and serious) in crisis states. Showing this in the demo is itself a wow moment.
8. **Fabricated or mis-sourced stats.** One wrong number poisons the whole needs section. YEAR (NUS, 10–18 y/o, 2020–22, about 1 in 3 with internalising symptoms) ≠ NYMHS (IMH, 15–35 y/o, about 1 in 3 with severe/extremely severe depression, anxiety or stress symptoms). SOS suicide numbers were **revised**: 2023 provisional was 322, later updated to 434, so cite the latest SOS release.

## 4. What makes mental-health hackathon entries forgettable

- The problem slide is a global WHO stat, then "we built an app".
- A chatbot demo where the judge watches someone type and an LLM answer at length. There's no visual payoff.
- Five features, no flow. "And it also has a community, and a journal, and a mood tracker…"
- No character, no name you'd remember at dinner.
- The method is "AI-powered support". There's no named technique, so it isn't paper-anchored.
- Ends with "we hope to partner with MOE". There's no first concrete step.

**What makes one memorable:** a single 20-second moment where the room goes "oh", and the moment is the mechanism of the paper made visible. (Examples of the shape: your worry read back to you in the third person, by name; a bird that swallows your worries and spits them out at 7 pm grouped; your future self after A-levels leaving you a voice note.)

## 5. The 10 hardest Q&A questions (and what a good answer contains)

1. **"Isn't this just ChatGPT with a cute skin?"** Good answer: name the method (e.g. structured self-distancing protocol, Kross 2014), show the constrained flow (the LLM only rewrites, it never advises), and point to what ChatGPT doesn't do: timing, ritual, a crisis gate, and no open chat.
2. **"A 15-year-old types 'I don't want to be here anymore' into your cute app. Walk me through the next 10 seconds."** Good answer: a live demo of the safe state, the exact copy, which number, whether a human is reached, and what the app *stops* doing. False positives are acceptable, missed crises are not.
3. **"What evidence do you have that this works, and how would you know in a pilot?"** Good answer: the paper's effect, an honest caveat (lab vs field, replication), the measure (WHO-5 or PSWQ pre/post plus a usage proxy), and a pilot design (one CCA or class, 4 weeks).
4. **"Why would they still use it in week 3?"** Good answer: it's not meant for daily use. It's tied to a recurring natural trigger (exam timetable, NS book-in Sunday night, project deadlines). Or: it's a one-off ritual with value even if used 5 times.
5. **"Who sees what my child wrote? Is it stored? PDPA?"** Good answer: on-device or ephemeral, no account needed, nothing stored server-side by default, an LLM API with zero-retention settings, and parental-consent thinking for under-18s.
6. **"How did you assess the need? Did you talk to any youths?"** Good answer: N survey responses plus quotes, and one counsellor conversation. *Have numbers, even small.*
7. **"How is this different from mindline.sg / Wysa / Finch?"** Good answer: a three-row table, plus "they're places you go to when you already decided to seek help. We meet you in the 2 minutes before the paper / after the fight."
8. **"Could this do harm? E.g. an LLM says something wrong, or your reframe invalidates real problems like abuse at home?"** Good answer: guardrails, scope limits (not for abuse or trauma), red-team prompts tested, and "we route, we don't treat".
9. **"Who pays after the hackathon?"** Good answer: LLM cost per session (cents), school/IHL wellness budgets, NYC grants (e.g. Youth Action Challenge / Young ChangeMakers-type schemes — verify current names before the slide), or free and open-source.
10. **"What did *you* build in these 3 days vs what existed?"** (T&C 5.5 requires each member to explain their contribution.) Good answer: a clear split. Research, peer survey, prototype, safety design.

Bonus traps: "Does cute mascot plus distress trivialise it?" "What about youths who don't have a smartphone / ITE students on shared devices?" "Your stat is from a COVID-era sample. Still valid?"

## 6. My scoring rules for gen reviews

- Score with RUBRIC.md: `0.25N + 0.25F + 0.20E + 0.20S + 0.10P`, plus W/R/C/L/B.
- **Automatic penalties:** −1.5 F if there's no concrete crisis path. −1 E if "not possible before LLMs" isn't one crisp sentence. −1 N if the pain isn't a named moment. Unverifiable citation means the idea is **flagged until fixed**.
- **Kill triggers:** positions the AI as a therapist or companion for distressed minors. Passive diagnosis or screening. Needs >1 day to demo convincingly. Already exists essentially as-is (e.g. Finch).

Sources checked for this file: [YEAR study, Frontiers in Psychiatry 2024](https://www.frontiersin.org/journals/psychiatry/articles/10.3389/fpsyt.2024.1454484/full) · [NUS YEAR press release](https://medicine.nus.edu.sg/wp-content/uploads/2023/04/PRESS-RELEASE-YEAR-Study-26APR2023-IMMEDIATE-RELEASE.pdf) · [MOH on NYMHS / YEAR](https://www.moh.gov.sg/newsroom/whole-of-society-efforts-to-support-mental-health-and-well-being-of-youths-in-singapore/) · [SOS 2025 suicide statistics release (revised 2023 figure)](https://www.sos.org.sg/pressroom/suicidestatistics2025/) · [FORRT replication atlas: Ramirez & Beilock 2011](https://forrt.org/flora-replication-atlas/doi/10.1126/science.1199427/). Koko / Tessa / Character.AI incidents are cited from memory and are widely reported. Re-verify before putting them on a slide.
