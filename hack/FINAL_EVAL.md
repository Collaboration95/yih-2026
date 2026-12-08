# Final evaluation: judge-persona panel (stage 10)

Five Gemini 4 Neon judges, each in a persona, scored the three finalists on the official rubric (`0.25N + 0.25F + 0.20E + 0.20S + 0.10P`) after reading each SPEC, PACK and wireframe preview. Full reviews: `hack/reviews/panel-*.md`. The independent Opus red-team scores (`reviews/opus-gen2.md`) are shown for comparison.

## Scores

| Judge persona | Hi-Lite | Parrot First | Worry Bird |
|---|---|---|---|
| IMH practitioner | **6.95** | 6.55 | 5.85 |
| NYC / public sector | **7.50** | 7.10 | 6.45 |
| Youth founder (22, poly grad) | **7.75** · gut 7.0 | 7.45 · gut 6.5 | 7.65 · **gut 8.5** |
| Tech / investor | **7.35** | 6.70 | 7.25 |
| NUS academic | **7.40** | 7.05 | 6.40 |
| **Panel average** | **7.39** | **6.97** | **6.72** |
| Opus red-team (gen 2) | 7.8 | 7.8 | 7.6 |
| Rank count (1st/2nd/3rd) | 4 / 1 / 0 | 0 / 3 / 2 | 1 / 1 / 3 |

**Reading:** Hi-Lite wins on the rubric with every type of judge. Worry Bird is the one a young crowd remembers and would share; it was the youth judge's winner and the tech judge's close #2. It loses with the practitioner, NYC and academic judges on evaluation design and clinical fit. Parrot First has the strongest needs story but the weakest "why an LLM?" answer.

All five judges flagged the same thing first: **the peer survey is still blank.** That caps every Needs score at about 6–8. Running `hack/SURVEY.md` tonight is the single biggest lever for any finalist.

## Hi-Lite: "When a friend texts 'I'm so done lol', Hi-Lite coaches your reply. It never writes it."
**What's better than typical entries**
- No rewrite button. The AI coaches a human helper and never ghostwrites empathy. Judges called this "taste" and "the sharpest anti-slop AI constraint".
- The strongest paper-to-mechanism fit in the pool (HAILEY RCT, plus Cross 2011 for practice mode) and the only evaluable pilot (blinded vignette ratings vs a tip-card control, plus helper WHO-5).
- A clear scale path: HPB's 2,200+ IHL peer supporters (2023) and MOE Peer Support Leaders. It extends Tier 1 support without duplicating mindline.
- It protects the helper ("don't promise secrecy", "you don't carry this alone").

**What's bad**
- **1 am friction:** leave WhatsApp, pick a chip, retype, copy back. The pitch needs a lighter path (a share-sheet or keyboard extension as phase 2; "practice mode before the night" as the main habit).
- **Coded-risk blind spot:** with the friend's text excluded, "I'm so done lol" can get routed to "exam spiral". *Fix:* every chip carries a quiet "could 'done' mean more? ask directly" prompt, and the ⚠ chip stays visible.
- **Third-party data:** panicked teens will paste a friend's message anyway. *Fix:* detect pasted quotes on-device and refuse them before anything leaves the phone.
- **The "paste it into ChatGPT" test is borderline:** the moat is the constrained flow, timing and distribution, not the model. Say so.
- It needs a named empathy rubric for the pilot (EPITOME, Sharma et al. 2020, the framework HAILEY builds on) and a power estimate.
- *Fixed after the panel:* the crisis card now says "danger now? call 995 first" and lists 995 first. The move card now shows one move ("ask before you fix") instead of two.

## Parrot First: "Practise the first message on a parrot. Then send it to a real person."
**What's better**
- The best needs framing: MOH's 70% statement, mindline volume, waits and no-shows. It hits the first-message wall directly.
- Success means **leaving the app** for a human. Judges called this mature design that aligns with national pathways.
- It uses a validated scale (GHSQ) with an active info-card control, and an honest 18+ first pilot.
- Pip *is* the mechanic: parrots repeat your best line back.

**What's bad**
- **The "why LLM?" case is weakest.** Static cards plus editable starters do 80% of it. *Answer to prepare:* the pilot arm vs info-card control tests exactly this, and it gets killed if there's no lift.
- **Substitution risk:** venting to Pip may feel like enough. Measure 7-day contact; the copy always points onward.
- **Headline and brand risk around mindline** without MOHT sign-off. Distribution depends on an embed (mindline.sg, campus booking pages).
- The youth judge thought it felt like a "gov microsite" (forest green, a repeated "not mindline" label).
- *Fixed after the panel:* the role label now reads "practice partner · not mindline", and the echo is labelled "your words, 2nd try" so it isn't read as an AI rewrite.

## Worry Bird: "Flick worries at a bird all day. Tonight, 13 become 2. Most never hatch."
**What's better**
- The best hook, the cutest mascot, a real laugh (the bulging belly, the hairball), and a text-free shareable sticker. It's the only one judges said they'd post.
- The only stateful multi-day loop: silent capture by day, synthesis at night, a check the next day. Capture takes 2 seconds and there's no chat.
- It's honest about its evidence (Dippel's small effects; LaFreniere's 29 adults with GAD) and has a week-3 kill rule.

**What's bad**
- **Clinical fit:** relational worries ("letting mum down") don't resolve overnight, and a strutting bird after a real setback feels patronising.
- **Evaluation design:** an uncontrolled pre/post across prelims is confounded by exams ending, and the adult PSWQ needs PSWQ-C for under-18s. *Fix:* use a waitlist or alternating-week control and the age-appropriate scale.
- **Overlaps** Worry Watch, WorryTree and mindline self-help. The edge is 2-second capture plus clustering plus the next-day check. Say exactly that.
- **Scope creep:** pick ONE surface (the phone PWA) and drop the Mac pet, the curtain and Flipside from the MVP pitch.
- **JC bubble:** add poly/ITE moments (FYP, internships, groupmates).
- *Fixed after the panel:* the next-day check now asks "did it happen?" with **no / yes / not yet**, about a concrete prediction ("blank out in the paper"), never a relational worry.

## Bench check
No judge thought a bench idea beats Hi-Lite. Several thought **`fortnight-crumb`** (a 2-week map you hand your counsellor), **`first-three-cards`** (a peer-supporter card game), **`before-you-knock`** (parents) or **`bet-you-wrong`** would beat Worry Bird *clinically* if developed. The youth judge rated **`kopi-receipt` / `oyen-photo-cat`**, **`kopi-mood`** and **`chope-flip`** above Parrot First on vibes.

## Orchestrator recommendation
1. **Safest bet to win: Hi-Lite.** It's consistent across every judge type, has the best "we implemented a paper" story, and is cute enough (the squeak, the deadpan sigh, the cap-shut grey moment).
2. **If the team wants the cute crowd-pleaser** (the user's stated taste) **and tonight's survey shows worry intrusions are the top pain:** Worry Bird, with the fixes above, especially a controlled pilot and one surface.
3. Parrot First is a strong third and a natural **phase-2 feature of Hi-Lite** (the same "practise the hard conversation" skill pointed at yourself). Mention it on the roadmap slide.

## Review-thread items (`reviews/gen2-finalists-review.md`): status
| Item | Status |
|---|---|
| Caveats leaked into the VO and end cards → one "Dramatised demo" label plus one caveat box on the paper slide | **In progress**: Neon pitch-voice pass on all 3 PACKs (also one spoken stat, and claim → evidence → safeguard Q&A). Astra re-checks after. |
| Worry Bird: "13 became 2" at hero size | **Fixed**: the biggest text on screen 4 (`wireframes/worry-bird/preview.png`) |
| Worry Bird: the crack ran through "letting mum down" | **Fixed**: the check now asks about a concrete prediction, with no / yes / not yet |
| Worry Bird: Q11 "is exam worry mental health?", widget vs PWA | **In progress** (pitch-voice pass) |
| Parrot First: an AI-rewritten "your line" | **Fixed**: labelled "your words, 2nd try" (the student's own second attempt after the starter) |
| Parrot First: mindline as hero / impersonation | **Fixed**: the counsellor is the hero in the SPEC and wireframe, mindline is an option, and the label reads "practice partner · not mindline" |
| Hi-Lite: wow screen blank in a static render | **Fixed**: the end state is the default and the animation plays into it |
| Hi-Lite: stray space, therapist-ish rewrite, missing friend reply, 995 order | **Fixed** |
| Verify 33.8% / 34.1% | **Verified** (Terra, `anchors-verified.md` Round 3) |
| `two-beat` side-by-side as a backup slide | Noted in each pack's safety section (pitch-voice pass) |
| Egg speckles, low-count state, Day-3 bridge screen, SG slang crisis test set | Deferred to the build phase |

**Split decision recorded:** the panel picks Hi-Lite and the review thread picks Worry Bird. See HANDOFF_TO_USER.md.
