# Gen-1 shortlist + gen-2 "best versions": independent judge review

Reviewer: independent Opus 5.5 review thread. Date: 2026-12-08.
Scope: the 7 families on the IDEAS.md shortlist, read through the gen-2 "Best version" sections of `hack/ideas/gen2/{friend-coach, say-the-hard-thing, curtain-theatre, worry-bird, self-distancing, reach-out}.md`. `blind-spots` hadn't landed when I wrote this, so it isn't reviewed.
Lens: `00-judge-lens.md`. Scoring: `0.25N + 0.25F + 0.20E + 0.20S + 0.10P`, plus W/R/C/L/B.

## TL;DR

| # | Gen-2 best version | Score /10 | W R C L B | Verdict |
|---|---|---|---|---|
| 1 | **Worry Bird** (Telegram + Mini App, egg collapse + next-day hatch check) | **7.9** | 9 10 9 8 8 | **KEEP: lead finalist.** Absorb Curtain Call and Flipside into it |
| 2 | **Hi-Lite** (Friend Coach) | **7.9** | 7 8 7 8 8 | **KEEP: finalist.** Best Q&A safety story |
| 3 | **Parrot First** (Say the Hard Thing) | **7.8** | 9 8 8 10 6 | **KEEP, conditional.** Must fix the impersonation and anchor issues below |
| 4 | **Curtain Call** (Curtain Theatre) | 7.7 | 9 9 9 8 8 | **MERGE into Worry Bird.** Same mechanism, so it shouldn't take a second slot |
| 5 | **Bet You Wrong** (Reach Out) | 7.1 | 8 9 7 5 7 | **BENCH.** The reveal can harm the people it targets |
| 6 | **Flipside** (Self-distancing) | 7.0 standalone | 8 9 8 7 10 | **MODULE.** Use it as Worry Bird's "Step back" egg. I agree with gen-2's own verdict |
| 7 | Blind spots | n/a | | Not landed yet. Review next round |

**Recommended final 3 for the user:** Worry Bird (with a Curtain-Call skin option and the Flipside module) · Hi-Lite · Parrot First (fixed).
Gen 2 fixed most of what I flagged blind: invited interrupts, dose honesty, crisis register change, human funnel, and no passive sensing. The quality jump from gen 1 is real. The remaining problems are specific, listed below.

---

## 1. Worry Bird (Telegram + Mini App): KEEP, lead

**Blunt verdict:** This is the strongest one-flow, one-wow idea on the board. "13 worries were really 2", then next day "9 of 11 never happened", gives you **two** paper-anchored "oh" beats (stimulus control, then LaFreniere & Newman 2020), with the user doing the skill. Everyone relates to it in 5 seconds. The citations are now honest: Dippel 2024 is presented with small effects (d≈0.31) and Borkovec gets the correct DOI.

**Score:** N8 F8 E8 S7 P9 → **7.9**.

**Strongest objection a judge will raise:** *"You say no account, 48-hour wipe, on-device. But it's a Telegram bot. My worries sit in Telegram's cloud chat history and on your bot server."* The privacy claim contradicts the delivery channel, and a practitioner or NYC judge will catch it.

**Other holes:**
- **The data-retention rules contradict each other.** There's a 48-hour auto-wipe, but also a "same theme 3 days in a row" human funnel and a next-day hatch check. A 48-hour wipe can't detect a 3-day recurrence. Pick one: keep only theme labels (not raw text) for 7 days, or drop the 3-day rule.
- **The crisis gate will fire on its own demo data.** The video's example scrap "ch7 synthesis dead" trips any naive keyword classifier. Exam slang ("dead", "die liao", "kill me", "I'm so done") is everywhere in SG student speech. Crisis detection has to be a contextual LLM classifier with a 30-line SG exam-slang test set shown on a backup slide. That's also a strong Q&A answer.
- **Worry Reality Rate:** LaFreniere is N=29 adults with GAD in treatment. Use the safe wording from `anchors-verified.md`. Also handle worries that *do* come true ("mum asked about grades"). "Handled" must count as a win, or the meter can turn into self-blame on results day.
- **The real-use flick count.** Real users flick 3 worries, not 13. The collapse needs a minimum (e.g. ≥5) or a graceful "only 3 today, here's the one that matters" state.

**Fix:** Say plainly: "Telegram for reach, where the bot server stores nothing past X hours. You can clear the chat. A PWA version stores everything on-device." Do this on a slide, not in Q&A. Fix the retention rules. Ship the slang test set.

**Kill/keep:** **KEEP, #1.** Fold in Curtain Call (as a skin) and Flipside (as the "Step back" egg). Keep the NS Sunday preset. It's the best answer to the 65.8% male-suicide-share point without making the product about suicide.

## 2. Hi-Lite (Friend Coach): KEEP

**Blunt verdict:** The best idea on the rubric and the best answer to AI-therapist scepticism (the AI coaches a human helper, and never sees the friend's text). The "no rewrite button" rule and the cap-click-to-grey crisis shift are both strong designs. The highlighter is a big upgrade on otters. The crisis-bridge copy ("ask directly / don't promise secrecy / bring in a human") matches gatekeeper training, and practitioners will respect it.

**Score:** N8 F8 E8 S8 P7 → **7.9**.

**Strongest objection:** *"At 1:14 am, with your friend's message on screen, nobody leaves WhatsApp to open a separate highlighter app."* The live-use moment is the one where friction is highest. The honest answer is that the real product is the **Practice Mode in PSL / HPB peer-supporter training**, and the pocket tool comes second.

**Other holes:**
- **"On-device" plus a span highlighter in Singlish** means WebLLM on a mid-range Android phone is optimistic. Say "zero-retention API with no friend data" and drop the on-device claim, or demo it running for real.
- **The HAILEY effect was automated empathy scoring on an adult English platform.** Use the safe slide wording ("associated with 19.6% higher conversational empathy").
- **"~5% of student body are PSLs" is flagged UNVERIFIED in their own file.** Remove it or source it.
- **Wow is moderate.** The squeak-highlight is cute but small. The crisis pivot is the real moment, so build the video around it (it already does).

**Fix:** Pitch it as "trained in the morning, in your pocket at 1 am". Open the demo in a PSL session (fictional scenario, so no privacy issue), then show the live pocket use. Get one quote from a school counsellor or PSL teacher-in-charge for N.

**Kill/keep:** **KEEP.** It's the safest finalist and the strongest on F and S. It's the one I'd bet on if the panel turns out practitioner-heavy.

## 3. Parrot First (Say the Hard Thing): KEEP, conditional

**Blunt verdict:** Highest ceiling, highest risk. The handoff shot (real WhatsApp opens to mindline 1771 with *your own* practised sentence pre-filled) is the single best "moves youth to a human" moment on the board. It goes straight at the help-seeking gap. But as written it has two problems a practitioner judge will raise in the first minute of Q&A.

**Score:** N9 F6 E8 S8 P9 → **7.8**. B6 because a realtime-voice live demo is fragile.

**Strongest objection:** *"Your parrot pretends to be a mindline 1771 counsellor, talking to a youth distressed enough to call a helpline. That's an LLM playing a counsellor to a vulnerable teen, under a real government service's name, without their permission."* This is the closest any finalist gets to my AI-therapist kill trigger. It also sets false expectations: if the real counsellor opens differently, the rehearsal backfires.

**Other holes:**
- **Anchor mismatch.** Cross et al. 2011 tested behavioural rehearsal for **gatekeepers** (school staff and parents learning to *help*), not for help-*seekers*. `anchors-verified.md` §10 says plainly that a rehearsal RCT for help-seeking was **NOT FOUND**. Gulliver 2012 (literacy changes attitudes, not behaviour) is a fine "why" slide, but it isn't evidence that rehearsal works.
- **The 70% stat framing.** It's verified as "70% of young persons with symptoms **did not seek professional support**" (MOH public consultation, 11 Nov 2026, citing NYMHS 2024). But the NYMHS press release also says **69.1% of those with severe symptoms sought help through informal *or* professional means**. Never say or imply "70% don't seek help". The VO line "never seek professional help" is acceptable. Anything looser is wrong.
- **"1-in-3 vs 1-in-10 parent gap"** appears in the rubric section. `anchors-verified.md` §b flags this exact framing as **misleading**. Delete it.

**Fix:**
1. Make the hero scenario **telling a parent, tutor or friend**, or a generic "first school-counsellor appointment" with a fictional counsellor. Impersonation risk is low there, and it's arguably more relatable.
2. Turn the mindline branch into a **scripted, non-LLM "what the first minute sounds like" card**, ideally with wording mindline has approved. Keep the one-tap pre-filled handoff. That's the wow, and it doesn't need the roleplay.
3. Re-anchor honestly: "rehearsal improves conversation skill (Cross 2011, in helpers); we adapt it to the seeker side and will measure GHSQ plus 7-day contact conversion". Add DBT DEAR MAN as the structure.
4. Use text-mode for the live demo and pre-record the voice.

**Kill/keep:** **KEEP if fixes 1–2 land; otherwise DEMOTE below Hi-Lite.**

## 4. Curtain Call (Curtain Theatre): MERGE into Worry Bird

**Blunt verdict:** A good evolution of the user's seed. Invited curtains, worry postponement and third-person narration fix all the gen-1 problems. But mechanically it's **Worry Bird with a theatre skin**: same park-all-day, same Worry Time cluster, same "pick one, act", same human door. Two shortlist slots on one mechanism weakens the final 3.

**Score:** N8 F8 E7 S7 P9 → **7.7**.

**Strongest objection:** Once it went phone-first, the curtains are just a screen transition inside an app. The magic of the original seed, a desk pet physically dragging curtains across *your laptop*, is gone, and what's left is a costume.

**Fix:** Let the user choose the **skin** for one product: bird and eggs (cleaner, and better for the Telegram Mini App) or stagehand and curtains (more theatrical, better on a laptop browser extension during study). The narrated "Act 1 / Act 2" third-person puppet show is a nicer delivery of the cluster than labelled eggs. Steal it for Worry Bird either way.

**Kill/keep:** **MERGE.** Don't present it as a separate finalist.

## 5. Bet You Wrong (Reach Out): BENCH

**Blunt verdict:** The prediction-gap reveal is charming, Liu 2023 is a solid anchor, and the boys/NS banter angle is smart. But the core mechanic has a safety flaw, and the LLM role is thin.

**Score:** N7 F7 E7 S7 P8 → **7.1**. L5.

**Strongest objection:** *"What happens when the lonely kid bets 3/10 and Danish replies 'ok' two days later, or never?"* The Gap Card then becomes **personal evidence that nobody cares**, delivered to exactly the group (isolated, low self-worth youths) most at risk. Liu et al. is a group-level effect, and their own file says it "cannot predict a single named friend's reply." Asking the friend to rate the message on a slider is also socially weird. Real friends won't tap a "how glad were you" link.

**Other holes:** "Tighten my text" is the weakest "why only LLMs" case on the board. The demo depends on a staged second phone.

**Fix (if revived):** No friend-side rating at all. The reveal compares your guess to the **research** distribution ("people in 13 experiments guessed like you; recipients rated it much higher"). Track only "did I send?" streaks. No-reply copy must say clearly that silence doesn't mean rejection, and offer a second person.

**Kill/keep:** **BENCH.** Keep the "send a 1-line heads-up" pattern as the human-door step inside Worry Bird or Hi-Lite.

## 6. Flipside (Self-distancing): MODULE

**Blunt verdict:** The cleanest 12-second twist on the board ("your own kind words, addressed back to you by name"). Gen-2's own "module, not a product" verdict is correct, and it's honest that the Neff MSC anchor is an 8-week adult workshop.

**Score (standalone):** N7 F9 E6 S5 P8 → **7.0**.

**Strongest objection:** *"Once I know the trick, why would I open an app for it?"* (retention), plus a crowded space (Finch, Wysa, every CBT app has a "talk to yourself like a friend" prompt).

**Fix:** Make it the **"Step back" action on a self-critical egg in Worry Bird**. That gives Worry Bird a third beat without adding a feature to the pitch.

**Kill/keep:** **MODULE.**

---

## Citation and fact flags

| Where | Claim | Status | Action |
|---|---|---|---|
| say-the-hard-thing, friend-coach, reach-out, curtain | "70% of youths with symptoms did not seek professional support" | **VERIFIED with a qualifier**: [MOH consultation, 11 Nov 2026](https://www.moh.gov.sg/newsroom/public-consultation-on-proposed-guidelines-to-support-young-persons--access-to-mental-health-services/). But [NYMHS press release](https://www.imh.com.sg/Newsroom/News-Releases/Documents/NYMHS_Press%20Release_FINAL19Sep2024.pdf) also says 69.1% of those with severe symptoms sought informal or professional help | Always include the word "professional". Never "don't seek help" |
| say-the-hard-thing (rubric section) | "1-in-3 vs 1-in-10 parent gap" | **MISLEADING** (anchors-verified §b) | Delete |
| say-the-hard-thing | Cross 2011 as evidence for seeker rehearsal | **MISAPPLIED**: it tested gatekeepers (helpers) | Re-word as an adaptation |
| reach-out | Liu 2023 "13 experiments, >5,900 participants" | **VERIFIED** by me via the [APA press release](https://www.apa.org/news/press/releases/2022/07/friends-enjoy-being-reached) (anchors-verified marked it unverified) | OK to use |
| reach-out | Kumar & Epley 2018 findings | **VERIFIED** by me via [PubMed 29949445](https://pubmed.ncbi.nlm.nih.gov/29949445/): expressers overestimate awkwardness and underestimate positive affect | OK to use directionally |
| friend-coach | "PSLs ≈ 5% of the student body" | UNVERIFIED (self-flagged) | Remove or source |
| friend-coach | Spafford et al. 2024 *Prevention Science* (43 studies, N=21,720) | Not checked by me or Astra | Spot-check before any slide |
| worry-bird | PMC11303915 = Krzikalla 2024 RCT, not the meta-analysis | **Correct.** This was **my** error in `00-blind-ideas.md`, now fixed there | n/a |
| all | IMH 6389 2222 | Retired. Gen-2 files correctly omit it | Sweep research/ and raw/ before the deck |

No fabricated citations found in the gen-2 best versions. The remaining problems are framing and misapplied evidence, not invented papers.

## Blind list vs theirs

- **B2 Worry Bird** and **B5 Kaki Coach** were adopted, and both are now better than my blind versions. The hatch check (LaFreniere 2020) and the no-friend-data privacy design are upgrades I didn't have.
- **B1 Ugh, Wei Ling** became Flipside / "Step back". Fine as a module.
- **B4 Thought Hawker** (Sharma CHI 2024 reframing) was folded into `tape-over` and dropped. That's acceptable, since Flipside covers the moment with less AI-authorship risk.
- **B3 Future Kaki** has no equivalent on the shortlist (`postbox-2028` was killed). On W and L it still beats **Bet You Wrong**: an MIT preregistered study with N=344 young adults (ages 18–30), plus a voice note from you at 22 after the A-levels, is the most emotional 20 seconds possible. I wouldn't make it a finalist, because the false-reassurance and hopeless-user risks are too hard to defend in 3 minutes of Q&A. But if the user wants a "big swing" fourth option, it beats anything on the bench.
- Nothing else from my blind list beats the current top 3.

## What I'd tell the orchestrator for gen 3

1. Collapse to **3 distinct finalists**: Worry Bird (plus the curtain skin and the Step-back module), Hi-Lite, Parrot First (fixed).
2. For each, write the **crisis-gate test set** (SG exam slang false positives plus real risk phrases) and put it on a backup slide.
3. Collect primary needs data now: a 10-question Google Form to ITE/JC/Poly/Uni friends today. That's 25% of the score, and the deadline is noon tomorrow.
4. Fix the privacy story per channel (Telegram vs PWA). Make no "on-device" claims the demo doesn't actually do.
