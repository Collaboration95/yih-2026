# 00 — Blind ideas (independent reviewer, generated before seeing IDEAS.md shortlists)

Brief I held myself to: **cute, relatable, one flow, one wow moment, not possible before LLMs, anchored on a real paper, Singapore-local, safe.**
Every citation below was checked on 2026-12-08 (DOI or URL given). Caveats are stated honestly so the pitch doesn't overclaim.

Common safety layer for all 8: a crisis classifier runs on every free-text input. On a hit, the mascot **goes quiet** (stops animating, switches to plain, serious copy), shows SOS 1767 / SOS CareText / mindline 1771 / 995, and the playful flow stops. No account, nothing stored server-side by default.

---

## B1. **Ugh, Wei Ling** (third-person self-talk mirror)
**One line:** You type your worry. A small round mascot reads it back to you *about you*, using your name ("Wei Ling is scared she'll blank out in the Chem paper tomorrow…"), then asks: "What would you tell Wei Ling?"
- **Paper:** Kross et al. 2014, *Self-talk as a regulatory mechanism: How you do it matters*, JPSP 106(2):304–324, [doi:10.1037/a0035173](https://doi.org/10.1037/a0035173). Using your own name instead of "I" during introspection reduced distress and shame in social-stress tasks.
- **Wow moment:** hearing (TTS) your own messy Singlish rant re-voiced calmly in the third person. Everyone in the room recognises the "oh, I'd be kinder to a friend" flip. Then *your* advice to Wei Ling is saved as a card to read back later.
- **Why only now:** rewriting free-form, code-switched text into fluent third person while keeping the meaning, instantly. A template can't do this.
- **SG hook:** exam nights, NS book-in Sunday, poly group-project blame.
- **Risk:** low. The LLM only rewrites and never advises.
- **My score:** N7 F9 E7 S6 P9 → **7.6**. W9 R10 C8 L8 B10.

## B2. **Worry Bird** (scheduled worry time that sorts your worries)
**One line:** While studying, flick any intrusive worry at a little bird. It swallows it ("later!"). At your chosen 7 pm Worry Time it coughs them all back up, **grouped**: "8 of your 13 worries today were really one worry: disappointing your mum."
- **Paper:** stimulus-control / worry postponement. Borkovec et al. 1983, *Behav Res Ther* ([PubMed 6615390](https://pubmed.ncbi.nlm.nih.gov/6615390/)). McGowan & Behar 2013, *Behavior Modification* 37(1):90–112 (stimulus control beat focused worry on worry, anxiety and insomnia). Honest caveat: a 2024 meta-analysis found **small** effects vs mere registration (d≈0.31): Dippel, Brosschot & Verkuil 2024, *Int J Cognitive Therapy*, [doi:10.1007/s41811-023-00193-x](https://doi.org/10.1007/s41811-023-00193-x). *(Corrected 2026-12-08: this line first linked PMC11303915, which is actually Krzikalla et al. 2024, a separate worry-postponement RCT.)*
- **Wow moment:** the cough-up. A pile of scrappy one-liners clusters on screen into 2–3 labelled "worry eggs". You see that your 13 worries were really 2. That's the insight a CBT therapist would draw out, and it shows in 3 seconds.
- **Why only now:** semantic clustering and naming of tiny, messy, emotional fragments. Before LLMs this needed a human.
- **SG hook:** PSLE/O/A-level revision season, IPPT, the "kiasu brain" that won't shut up.
- **Risk:** low. Worries stay on-device. Clustering can run on a small model.
- **My score:** N8 F9 E8 S7 P9 → **8.1**. W9 R10 C10 L8 B9. **My top pick.**

## B3. **Future Kaki** (a voice note from you, after the exams)
**One line:** Tell it a bit about your life and the exam that's eating you. You get a 40-second voice note from **you, aged 22**, looking back on this exact week, warm and specific, never promising grades.
- **Paper:** Pataranutaporn et al. 2024, *Future You: A conversation with an AI-generated future self reduces anxiety, negative emotions, and increases future self-continuity*, IEEE FIE 2024, [arXiv:2405.12514](https://arxiv.org/abs/2405.12514). Root idea: Hershfield et al. 2011, future-self continuity ([doi:10.1509/jmkr.48.SPL.S23](https://doi.org/10.1509/jmkr.48.SPL.S23)).
- **Wow moment:** playing the voice note in the pitch video. Very emotional.
- **Why only now:** this is literally an LLM-native finding (an MIT Media Lab RCT).
- **Risks (real):** false reassurance ("you'll get straight As"), voice cloning of minors, and youths for whom the future feels hopeless (that's a crisis-adjacent group). Use a generic warm voice, not a clone. Forbid outcome promises. Keep the crisis gate.
- **My score:** N7 F7 E9 S6 P10 → **7.6**. W10 R9 C7 L10 B8. Highest wow, highest risk.

## B4. **Thought Hawker** (order a heavy thought, get it cooked three ways)
**One line:** At a cute hawker stall, you "order" a negative thought ("I'm the only one in my class who doesn't get it"). Uncle cooks it into 3 reframes, plated like dishes. You pick the one that tastes true and tweak it.
- **Paper:** Sharma et al. 2024, *Facilitating self-guided mental health interventions through human–language model interaction: A case study of cognitive restructuring*, CHI 2024, [doi:10.1145/3613904.3642761](https://doi.org/10.1145/3613904.3642761). A randomised field study, N=15,531 on Mental Health America. 67% reported reduced emotional intensity. **Adolescents did worse until the language was simplified**, which is a perfect "we adapted it for SG youth" angle.
- **Wow moment:** the plating. Three dishes slide out, each a different cognitive-distortion fix (evidence, perspective, compassion). The "user chooses, AI only offers" design is visible.
- **Why only now:** the paper itself is an LLM system.
- **Risk:** reframing can invalidate real problems. Gate with "is this a thought, or a situation that needs help?" first.
- **My score:** N7 F8 E8 S7 P8 → **7.6**. W8 R8 C9 L10 B9.

## B5. **Kaki Coach** (for when your friend texts something heavy at 1 am)
**One line:** A tiny owl in a share-sheet or keyboard helps *you* reply to a friend who just texted "honestly I'm so done lol". It nudges you toward an empathic reply, and if the message has risk signals, it coaches you through "ask directly, stay, connect them to help".
- **Paper:** Sharma et al. 2023, *Human–AI collaboration enables more empathic conversations in text-based peer-to-peer mental health support* (HAILEY), *Nature Machine Intelligence* 5:46–57, [doi:10.1038/s42256-022-00593-2](https://doi.org/10.1038/s42256-022-00593-2). An RCT with N=300 TalkLife peer supporters, +19.6% empathy.
- **Wow moment:** a before/after of the same reply. "lol same bro" turns into a warm one in your own voice. Then the dark version of the message triggers the gatekeeper steps.
- **Why only now:** real-time empathy rewriting in your own register.
- **Why judges like it:** the AI coaches a **human friend**, never replaces one. Youths confide in peers first. It fits gatekeeper training (QPR-style) and MOE peer-support leaders.
- **Risk:** moderate (the user is a helper, not the at-risk person). Must not make the friend feel responsible for a crisis alone, so "connect" means "bring in an adult or a crisis line".
- **My score:** N8 F8 E9 S8 P8 → **8.2**. W8 R9 C6 L9 B8. **Strongest on rubric. Weakest on cute.**

## B6. **Sian Jar** (name it to tame it)
**One line:** Rant in Singlish. The app says "not just *sian*. Maybe **deflated**, **overlooked**, or **trapped**?" You tap the word that fits. It drops into your jar as a little coloured kueh.
- **Papers:** Lieberman et al. 2007, *Putting feelings into words: Affect labeling disrupts amygdala activity*, Psych Science, [doi:10.1111/j.1467-9280.2007.01916.x](https://doi.org/10.1111/j.1467-9280.2007.01916.x). Kashdan, Barrett & McKnight 2015, *Unpacking emotion differentiation*, Curr Dir Psych Sci, [doi:10.1177/0963721414550708](https://doi.org/10.1177/0963721414550708).
- **Wow moment:** a Singlish rant ("walao the prof siam my email again, damn sian") becomes 3 precise feelings. Local, funny, and the mechanism is visible.
- **Why only now:** understanding Singlish/code-switched affect. Old emotion-wheel apps make you scroll 80 words.
- **Risk:** low. **Weakness:** small wow, close to "just a mood tracker".
- **My score:** N7 F9 E6 S6 P8 → **7.2**. W7 R10 C9 L8 B10.

## B7. **Thank-you Pigeon** (say the thanks you keep not saying)
**One line:** Name someone (the canteen auntie, your JC tutor, the senior who helped in CCA). Mumble why. A pigeon helps turn it into a short, specific thank-you note, asks "how awkward do you think they'll feel, 1–10?", then you send it.
- **Paper:** Kumar & Epley 2018, *Undervaluing gratitude: Expressers misunderstand the consequences of showing appreciation*, Psych Science 29(9):1423–1435, [doi:10.1177/0956797618772506](https://doi.org/10.1177/0956797618772506). Senders overestimate the recipient's awkwardness and underestimate their positive feelings.
- **Wow moment:** the prediction gap. You guessed they'd feel "7/10 awkward". The (opt-in) reply screen shows they felt "10/10 happy". It's shareable, and it fights loneliness by building ties.
- **Why only now:** turning an inarticulate mumble into a note that sounds like you. Weaker LLM-native case.
- **Risk:** very low, and not "mental-health-y", which is both a strength and a weakness for this track (judges may ask "is this mental health?").
- **My score:** N6 F9 E7 S7 P8 → **7.4**. W8 R9 C9 L6 B9.

## B8. **Paper Muncher** (10-minute worry dump before the exam hall)
**One line:** 10 minutes before the paper, outside the hall, write down exactly what you're scared of. A little muncher eats it page by page. You walk in lighter.
- **Paper:** Ramirez & Beilock 2011, *Writing about testing worries boosts exam performance in the classroom*, Science 331:211–213, [PubMed 21233387](https://pubmed.ncbi.nlm.nih.gov/21233387/). **Caveat:** the FORRT replication atlas lists 1 failed replication ([FORRT](https://forrt.org/flora-replication-atlas/doi/10.1126/science.1199427/)). Pitch it as "promising, we'll measure", never "boosts grades".
- **Wow moment:** the munching. Weak LLM role (an optional one-line reflection only).
- **Why only now:** honestly, it isn't. That's why it's ranked last. Keep it as a feature of B2 (Worry Bird's "exam mode").
- **My score:** N8 F10 E5 S6 P8 → **7.4**. W7 R10 C9 L3 B10.

---

## My blind ranking
1. **B2 Worry Bird**: best balance of cute, relatable, LLM-native and safe, with a visible mechanism.
2. **B5 Kaki Coach**: best rubric fit and best answer to "AI therapist" scepticism. Needs a cuter skin.
3. **B1 Ugh, Wei Ling**: cheapest to build, very demo-able. Could be a mode inside B2 ("hear it in third person").
4. **B3 Future Kaki**: biggest emotional wow, but the riskiest to defend in Q&A.
5. B4 Thought Hawker · 6. B7 Thank-you Pigeon · 7. B6 Sian Jar · 8. B8 Paper Muncher (fold into B2).

**Combos worth testing against the orchestrator's gens:** Worry Bird + third-person read-back (B2+B1). Curtain-pet seed + Worry Bird (the curtains close at Worry Time, and the bird performs the cough-up on stage). Kaki Coach in a Telegram bot (zero install, a natural fit for SG youths).
