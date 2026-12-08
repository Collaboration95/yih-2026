# v2 gen-2 red-team: the three canonical SPECs (A Hi-Lite v2, B Care Label, D Plus-One)

Reviewer: independent review thread. Date: 2026-12-08, about 22:00. I read: `hack/v2/finalists/{hi-lite,care-label,plus-one}/SPEC.md`. Lens: `v2-judge-lens.md`.

## Verdict up front

**All three can go to the build threads. None is a no-ship.** Each has one must-fix before the PACK/deck is locked (listed per SPEC). Ranking for the *single submission*:

| | PS | N | F | E | S | P | **Rubric** | W | R | C | L | B | Ship? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **A Hi-Lite v2** | 9 | 8 | 9 | 8 | 8 | 8 | **8.25** | 8 | 9 | 7 | 9 | 10 | ✅ build |
| **B Care Label** | 9 | 7 | 9 | 8 | 6 | 9 | **7.70** | 9 | 9 | 10 | 8 | 10 | ✅ build (fix the tagline) |
| **D Plus-One** | 8 | 8 | 8 | 7 | 7 | 8 | **7.60** | 8 | 9 | 8 | 6 | 9 | ✅ build (fix "everyday") |

**My single pick changes from B to A.** Now that the three are written out, A has the best evidence-to-claim fit (Hart 2022's intention→behaviour gap is answered *exactly* by an at-the-moment coach), the safest crisis design, a measurable behaviour, a v1 wireframe that already worked, and the panel already preferred it 4/5. B is still the upside bet: cuter, all 3 outcomes, cheapest. But it has one conceptual landmine (below) and the thinnest S. If B's wireframe nails the "the label lives in the chat" touch, it's a coin-flip with A. Otherwise submit A.

**Are they distinct enough?** Yes. The distinctness tables are consistent across all three SPECs (who is struggling / when / hero outcome / wow). Since the team submits only one, distinctness matters for *the choice*, not for the judges. It's sufficient.

---

## A. Hi-Lite v2: SHIP

**PS fit 9.** ① is the hero, ② now has its own screen (the Balance Beam is a genuine outcome-② mechanism that names benevolent stigma), and ③ is the helper-first bridge. Uncertainty is named. The metric is a behaviour.

**Strongest judge objection:** "Your demo shows the friend replying 'actually yeah, can call for 10 mins?' That's staged. How do you know a better-worded reply changes anything for the *friend*?" (Plus the evergreen "isn't this Grammarly for empathy?")

**Fixes:**
1. Label the friend's reply bubble **"dramatised"** on screen, with the v1 Dramatised-demo convention. Say plainly: "HAILEY measured *empathy in the reply*, not recipient outcomes. Our pilot measures whether the reply gets sent and how it's rated blind."
2. "Bring in a trusted adult now, **even if they say no**": keep it, but scope it on the bridge to **"if you think they might not be safe"**. Applied to every ⚠ tap, practitioners will say it breaks trust for non-imminent cases. One line fixes it.
3. "Reply sent within 1 h" isn't measured by a copy tap. Copy ≠ send. Call the local metric **"reply copied"**, and keep "sent" for the 7-day self-report. Honest metrics are a Q&A shield.
4. **Unverified in this SPEC:** "Kognito Friend2Friend" (I believe it's a real Kognito high-school simulation, but verify the name and length before the comparison slide). "HPB trained over 2,200 IHL peer supporters in 2023" (carried from v1, not in anchors-verified.md, so verify or drop). Dazzi 2014 is fine per the orchestrator's research.

**Keep:** "their text stays out", the no-rewrite-button camera beat, `{span, zone, moveId}` strict JSON (that's the best "not ChatGPT" proof on any slide), and "you're not their counsellor".

---

## B. Care Label: SHIP, with one must-fix

**PS fit 9.** It's universal (no disclosure needed), and all three outcomes have a screen and a metric. "Who I'd want looped in" is correctly not called a safety plan.

**Strongest judge objection (it's mine, from the blind list, and I'm retracting part of it):** the tagline **"Beyond the Label? We gave everyone one."** Beyond the Label's whole message is *see the person, not the diagnostic label*. An NCSS/TOUCH judge can hear it as "we're the team that hands out labels", the opposite of the campaign. It could also read as a jab at the organisers' own cited campaign. **Fix:** keep the laundry-tag concept and drop the riff. Use **"Not a diagnosis. A care label."** or **"Care instructions for humans."** If BtL is mentioned at all, it's respectful: "BtL showed people know. Care Label shows friends *how*."

**Second objection:** "Who opens a separate app at the moment a friend texts 'rough day'?" The clothesline is the weak link in the everyday claim. **Fix:** make **the shared label image itself** the everyday touch. It sits in the group chat or saved photos and is readable with no app (the symbols plus the one line *are* the instruction). The clothesline is a convenience, not the mechanism. Say so in the pitch.

**Other fixes:**
1. **The "looped in" person is visible to friends.** If someone writes "Mum", a friend may contact a parent of an under-18 whose home isn't safe. Default the chip order to **counsellor / mindline 1771 / trusted adult**. Show "Mum/Dad" only as a choice, never pre-filled. Move-card copy: "loop them in **with** your friend, not behind their back."
2. **Label share mechanics:** if the clothesline imports labels by link, put the label data in the URL **fragment** (`#…`), which isn't sent to servers. Otherwise WhatsApp link previews fetch it. The PNG path has no such issue. Tell the build thread.
3. **S is the weakest score (6).** There's no paper for the mechanism, and WRAP/HOP are inspiration only (correctly worded). Lean into the **pilot design** as the S answer: a 14-day "friend acted on it" vs a generic tip card, with BtL-comparable items. That's fine for a hackathon, but don't overstate.
4. Pang 2017 wording is correct (44.5% pejorative). Consider adding the stronger line for B: **35.1% believed friends would see them as "weak"**. That's the belief "loyalty, not snitching" and universal labels answer.

**Keep:** Just vibes as a first-class door, "Crisis text never becomes a cute tag", Peggy (a native sunbird, good), and the printable cardstock kit for PAYM. That last one is the strongest feasibility card in all three SPECs.

---

## D. Plus-One: SHIP, with one must-fix

**PS fit 8.** ③ is a strong hero with a two-person behaviour, and the friend's role covers ①. ② is the thinnest of the three ("no disclosure needed to get company" is real but modest).

**Strongest judge objection:** "The PS asks for **everyday** experiences. Seeing a counsellor is a once-a-year event for most youths. How is this everyday?" This is D's biggest gap. All four steps (counsellor, mindline, CHAT, parent) are formal and episodic. **Fix:** add 1–2 everyday asks to the step list, e.g. **"tell my tutor / form teacher I'm struggling"** and **"ask a friend for a proper talk"**. Pitch it as a **help-seeking ladder**: the +1 Pass works for small asks every week, so the big one isn't the first time. That's also where the paiseh proof gets enough data points to mean anything.

**Other fixes:**
1. **The place discloses.** "Walk me to the door" of the counsellor's office tells the friend why. The pass carries no reason, but the location does. Add a neutral-meet option ("meet at the canteen, walk from there") and a line: "your friend may guess where. You choose who." Practitioners will respect that honesty.
2. **Citations Terra is checking:** I already verified these on 2026-12-08:
   - **Flynn & Lake 2008**, *JPSP* 95(1):128–143, title "If you need **help**, just ask" (not "support"), [PubMed 18605856](https://pubmed.ncbi.nlm.nih.gov/18605856/). Compliance was underestimated by up to ~50% **face-to-face**, and a later study found email requesters *over*estimate. So the paiseh proof should be about asking in person, which the +1 is.
   - **Zhao & Epley 2022**, *Psych Sci*, [doi:10.1177/09567976221097615](https://doi.org/10.1177/09567976221097615), verified.
   - **NPHS 88.7% at 18–29** for informal networks is secondary-verified (HRO). Professional-help willingness fell **64.0% → 53.6%** (NPHS 2025, littlebigreddot). Verify both against MOH before a slide.
3. **"MindSG already suggests bringing someone to a first visit"**: unverified here. Verify, or say "services often suggest bringing someone".
4. "Locked out if the home is unsafe" (Parent option) needs a concrete gate: a single "Is it safe to tell them?" chip. "Not sure / no" hides the Parent option and shows the counsellor + mindline instead.
5. LLM-native is the lowest (6). The model is only in the optional rehearsal and Parent drawers. That's fine (the rubric doesn't require it), but **don't claim "impossible before LLMs"** on D's slide. Claim "first designed help-seeking *with* a friend role", plus the multilingual Parent drawer as the AI piece.

**Keep:** "Nobody should walk to counselling alone", "make the friend the door, not the destination", the CAN TAHAN clang (the best "help-seeking is strength" visual we have), "You're a friend, not their counsellor", and "urgent → 995/SOS, not a friend".

---

## Cross-cutting (all three)

- **Organiser numbers:** all three SPECs now correctly say "94.1% of 2,087 programme participants", with the decline marked as secondary press. ✅ The "94.1% of SG youth" misquote is gone from the SPECs. Re-grep the PACKs and decks when they land.
- **Crisis lines:** consistent (995 first, SOS 1767, CareText 9151 1767, mindline 1771 + WhatsApp). No 6389 2222. ✅
- **The C reserve (norms reveal) as an opener:** whichever finalist ships, open the 5-min video with a 10–15 s audience guess ("What % of SG teens think friends would see them as weak for having a mental illness?" → **35.1%**, Pang 2017, N=940, ages 14–18). It's a free norms-barrier hit that costs no product scope.
- **The "what we added" section** (a T&C requirement for existing ideas) is present in A and D. B is new. ✅

## Blind-list check

Nothing on my blind list beats these three now. Care Label (my V1), Mum Mode (my V7, as D's Parent drawer), First 10 Seconds (my V6, as A's Balance Beam), Paiseh Meter (my V2, as D's proof) and Actually Ah (my V3, as the opener) are all absorbed. Still Invited (V4) lives in B's "keep jio-ing me".
