# v2 final red-team: FINAL_EVAL + post-panel changes

Reviewer: independent review thread. Date: 2026-12-08, about 22:40. Read: `hack/v2/TOP3.md`, `hack/v2/FINAL_EVAL.md`, all five `hack/v2/reviews/panel-*.md` (key sections), the SPEC diffs since my gen-2 review (`051e670..HEAD`), and the storyboard sections of all three PACKs. Sol's claim check is still running, so I didn't read `sol-claims.md`.

## Verdict up front

1. **Single pick: Care Label.** I'm changing my pick from Hi-Lite (gen 2) to Care Label and agreeing with the orchestrator. Three reasons:
   - My gen-2 condition was met. The label image in the chat is now *the* everyday touch.
   - Weighted by the seats that actually exist, Care Label leads clearly. The partners are two practitioner orgs (CCSS, Impart), PAYM, NYC and The Youth Side, and there's **no academic partner**. Dropping the academic seat gives **CL 7.43 · PO 6.96 · HL 6.31**. Double-weighting the practitioner seat gives **CL 7.29 · PO 7.08 · HL 6.31**. CL wins either way. PO's edge over CL comes entirely from the clinical seats.
   - Hi-Lite's post-panel fixes moved it toward the thing its own pitch argues against (below).
2. **Backup: Plus-One.** Choose it only if the team's honest read of the panel is "mostly practitioners".
3. **Recommend to the root supervisor:** all three can keep their build loops, but **put media effort in CL > PO > HL**. Only one ships at 12:00.
4. **The most urgent fix is cross-cutting. It isn't in any SPEC.** The PACK narration has been caveat-sanded until it sounds like an ethics application. Fix the scripts before anyone records. Details below.

---

## 🔴 URGENT (all packs): the voice-over undercuts itself and the organisers

This is v1's "caveats leaked into VO" lesson again, and it's worse this time:

- **Hi-Lite slide 2 and Care Label slide 3 say aloud: "We couldn't independently verify the original evaluation" / "The original evaluation was unavailable to verify."** That's the organisers' *own* cited statistic. Saying it on the video tells the judges, who curated the brief, that their evidence is shaky. The youth judge flagged it directly ("Slide 2 weirdly calls out our brief"). **Fix:** say "The brief cites Beyond the Label's FY2025 evaluation: 94.1% of participants knew where to find support, yet supportive attitudes and willingness to seek help fell." Put "(as reported; n=2,087 programme participants)" in a **slide footnote**, never in the narration.
- **Plus-One 1:55: "Here they enter three. Someone else might enter eight again, ten, or skip."** This kills the paiseh-proof wow in the same breath it shows it. **Fix:** the on-screen label "Fictional example" is enough. Narrate the win ("Eight became three"), and keep the honest variance line for Q&A.
- **Plus-One 3:55: "First we need to learn whether people use it, feel pressured or share more than they intended"**, and Care Label's "pending quotes and partner agreement". **Fix:** state the plan confidently ("Week 1: co-review with Impart. Weeks 2–4: 40 students, two arms, one recipient question"). Caveats belong in the deck appendix and the Q&A bank.
- **Rule for all scripts:** ≤1 hedge per 30 seconds of narration. Every hedge Sol added that's *true and needed* goes to a footnote, the appendix or Q&A. Sol is right on facts and wrong on the medium. **The orchestrator should tell Sol's pass this explicitly, or it will keep adding hedges to the narration.**

---

## Care Label (the pick): what's still open

**Strongest judge objection now: "This already exists."** The prior art is real. I verified it: **PIAL ("Parenting: It's a Life", a partnership of Iowa State University, Iowa Child Support and the Iowa Attorney General's office), Mental Health module, activity "Handle with Care"**. Middle- and high-school students make a "personalized care label" about what causes them stress, what helps, and how to advocate for their mental health ([PIAL Current Curriculum, Jan '25, p.1](https://childwelfareproject.hs.iastate.edu/files/documents/2025-02/Current%20Curriculum%20Jan%20%26%23039%3B25.pdf)).
- **Credit it correctly:** say "PIAL (an Iowa State University partnership)", not just "Iowa State curriculum". And it's a **one-off classroom worksheet**.
- **The innovation sentence must be one line:** "PIAL's label is a worksheet you fill in once in class. Ours is stitched from your own words, lives in your friends' chat at the moment they need it, and we measure whether a friend actually acted." Slide 8 currently spends 26 seconds on this. Make it 10 seconds and land the contrast.

**Second objection (the academic seat, but practitioners ask it too): "n≈40, individual randomisation. Labels are shared inside groups, so your arms contaminate."** **Fix (one line on slide 10):** "randomise **by group** (whole CCA / intake), not by person". Call it a feasibility pilot. That's it.

**Third: is there enough AI?** The stitching is the only model call. That's fine (the rubric doesn't require AI), but make the "why now" line about **turning a messy Singlish ramble into your own concrete instructions**. Don't claim "impossible before LLMs".

**Already fixed and good:** "Not a diagnosis. A care label." · the boundary "Longer, or worried? Check in today." · contacts blank, ordered counsellor → mindline → trusted adult · the 995 footer on every export · no impossible badge · URL fragment · recipient-reported outcome with "unwelcome" and "no opportunity" options. That last one is the most credible behavioural metric in all three entries. Lead the S slide with it.

**Storyboard nit:** 12 slides in 4:45 is tight, and the wow (slide 5) lands at 1:32. Merge slides 3 and 4 so the stitch shows by about 1:00.

## Plus-One (backup): what's still open

- **"Why not just text my friend?"** The fix (the output *is* a natural WhatsApp message) is right, but it makes the product look thin. **The Q&A answer:** "You can. Most don't. The app removes the three hard parts: deciding the step, wording a zero-questions ask, and giving your friend a script so they don't freak out. The friend's Wingman card is the part no one else has."
- **The NPHS pairing is now correct.** It's 86.9% (18–29, informal) vs 53.6% (18–74, professional), and the narration names both age groups. ✅ Keep the SPEC's warning not to say "youths go to friends first".
- **Still the weakest on "everyday".** The ladder helps, but the demo shows the counsellor rung. **Fix:** make the *demo* rung "tell my form teacher" or "ask a friend for a proper talk", with the counsellor as the second beat. Otherwise the judges see a once-a-year tool.

## Hi-Lite v2: keep the build, but it has drifted

- **Contradiction:** the pitch's evidence slide says "training beforehand decays (Hart 2022), so help must be at the moment". The post-panel entry point is now **a 20-minute group table game first**, which is a training workshop. A sharp judge will connect the two. **Fix:** frame the table game as *onboarding* ("how you install it") and keep the product claim at the moment. Say "the workshop puts it in your pocket. The cue works at 1 am."
- **On-device-only real drafts = pattern rules + a phrase library** in the pilot. That's correct for privacy, but it means **the real-use wow is a keyword list**. The LLM only touches fictional practice. **Fix for Q&A:** "In real use the cue runs on-device: rules now, and a small on-device model next (2026 phones can run one). The cloud never sees a real conversation." Don't let the demo imply that the cloud model coaches real chats.
- The wireframe "⚠ buried" issue is claimed fixed, but the audit was still running when FINAL_EVAL was written. The build thread should re-check `preview.png`.

## FINAL_EVAL itself: is the panel trustworthy?

- **Partly.** All five judges scored **wireframes that didn't match the SPECs** (missing 995 footers, an impossible badge, a buried ⚠). Some of each score is an artefact that has since been fixed. Hi-Lite was hit hardest by this, so its 6.39 understates it a little. Care Label won *despite* its wireframe gaps, which is a good sign.
- **The CL vs PO gap (0.10) is noise** in a 5-judge simulated panel. The decision rests on *which seats exist* (above), not on the average.
- The **academic** persona is the only seat that ranks CL last (5.85), mostly on evaluation design. The cluster-randomisation line above answers most of it.
- The panel and I agree on the order of risk. **No finalist has a kill-level safety issue left** after the post-panel fixes.

## Citation status (my checks)

| Claim | Status |
|---|---|
| Care Label prior art (PIAL "Handle with Care", Iowa State partnership) | **VERIFIED** (PDF p.1 opened). Fix the credit wording. |
| Pang 2017: 35.1% anticipated that most friends would see them as weak (N=940, 14–18) | OK (Table 4, per orchestrator/Sol). The wording now says "anticipated", which is correct. |
| NPHS 2025: 86.9% (18–29) / 53.6% (18–74) | OK (stats-round2), with correct age labels. |
| Flynn & Lake 2008 / Zhao & Epley 2022 | VERIFIED by me (gen 2). Plus-One no longer leans on them in the narration, which is fine. |
| "HPB trained over 2,200 IHL peer supporters in 2023" (Hi-Lite slide 3) | **STILL UNVERIFIED by me.** It's on screen as a caption. Sol must confirm it or it goes. |
| NYP counselling FAQ / MindSG addiction guidance (Plus-One credits) | From Astra. Not checked by me. Fine to credit if Sol passes them. |
| BtL 94.1% (n=2,087) + the decline | Fine *as the brief's citation*. See the urgent VO fix. |
