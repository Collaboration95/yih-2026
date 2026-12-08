# Opus red-team review, gen 1 (independent)

**The headline.** The pool is about 99 skins on about 12 interventions. Most of them are a solo coping trick at 1am with a hawker-animal mascot on top. The single most important SG number in `sg-stats.md` is **70% of young people with symptoms did not seek professional support**. Only one idea is built around it. Winners will move a youth toward *another human*: a friend, a parent or a counsellor.

## 1. Independent top 7

**1. `rehearsal-buddy` (Practice Call): rehearse the call you're dreading.**
- *Rubric:*
  - **N:** it maps straight onto the 70% help-seeking gap and the "what do I even say" barrier.
  - **E:** nobody rehearses help-seeking calls. Yoodli and Pramp are for job interviews.
  - **L:** full-duplex voice with freeze detection was impossible before 2024.
  - **S:** the outcome is measurable as "did you make the real call or booking within 7 days?"
  - **P:** the wow (freeze → whispered cue → recovery) shows up well on video.
- *Weakness:* the paper anchor is wrong. Gollwitzer doesn't test rehearsal. The "AI Asian parent" also risks re-enacting harm.
- *Change:* narrow it to **"Your First Call"**: rehearse telling a parent "I want to see someone" or opening CHAT webchat or mindline. End with a one-tap real handoff (prefilled CHAT or mindline WhatsApp). Fold `kueh-shield` in as a seasonal CNY mode. Re-anchor on help-seeking barrier literature, e.g. Gulliver et al. 2010 (BMC Psychiatry; verify before citing).

**2. `otter-ear` + `rehearsal-kopi` (merge): coach you to be a better friend in the moment.**
- *Rubric:*
  - **N:** youth tell friends first, and NPHS shows 81.8% are willing to seek informal help.
  - **E:** Sharma et al. 2023 (HAILEY) is the best "we implemented a paper" story in the pool, a Parkinson's-style slide.
  - **S:** HPB has trained over 2,200 IHL peer supporters. That is a ready distribution and pilot channel no other idea uses.
- *Weakness:* "AI wrote my empathy" feels fake if the friend finds out. Pasting a friend's message is also a privacy issue. `papers.md` could not open the Sharma paper, so verify it.
- *Change:* coach, don't rewrite. Highlight the minimising phrase ("just don't stress bro") and suggest one move, so the user types the reply themselves. Make the crisis branch the hero: "your friend said X, here's how to walk them to 1767 with you".

**3. `mynah-mail`: say the bottled-up thing to a parent or lecturer.**
- *Rubric:*
  - **N:** the parent empathy gap is a top-8 SG pain moment.
  - **E:** it uses DEAR MAN from DBT, a real structure.
  - **P:** "mum pls stop comparing me to cousin jeremy" gets an instant nod from the room.
- *Weakness:* it's "ChatGPT, rewrite this" with a bird on it. The VC judge will say so in 10 seconds.
- *Change:* merge it with #1 as one product, "say the hard thing", with text (Mynah) and voice (rehearsal) as two modes. Keep the user's own words visible in a side-by-side view so it reads as assertiveness training, not ghostwriting.

**4. `doomscroll-curtain` (Stagehand): the curtain seed done right.**
- *Rubric:*
  - **N:** late-night doomscrolling is the #1 ranked pain moment.
  - **E:** One sec (Grüning 2023) is the strongest behavioural evidence in `papers.md`, and it comes with a built-in metric: app opens.
  - **C/P:** the curtain is the most video-able image in the pool.
- *Weakness:* youth doomscroll on phones, and the laptop curtain doesn't reach TikTok on iOS. Without a link to a human it is a self-control tool, not a mental-health tool.
- *Change:* deliver it through iOS Shortcuts / Android accessibility the way One sec does. Make the curtain question "what are we avoiding?" and branch to a next step or to `quiet-beacon`.

**5. `third-person-milo` (Eh, [Name]): flip your self-attack into a friend's text.**
- *Rubric:*
  - **E:** Kross 2014 is robust and easy to explain.
  - **F:** it's trivially buildable.
  - **P:** a single, clean flip animation.
- *Weakness:* it is the most crowded slot. Six other ideas do the same thing. It is also the easiest to dismiss as a prompt.
- *Change:* it is a feature, not a product. Use it as the "bad day" branch inside #1/#3 or #4 rather than as a standalone entry.

**6. `quiet-beacon` + `jio-sparrow` + `pango-jio` (merge): ask for support without explaining.**
- *Rubric:*
  - **N:** "paiseh to trauma-dump" is a real local barrier.
  - **E:** anchor on Liu et al. 2023 (people underestimate how much a reach-out is appreciated), not Coan & Sbarra.
  - **S:** network effects, and it pushes users *out* of the app.
- *Weakness:* it needs two users to demo and to retain. The cold start is brutal.
- *Change:* a one-player first step. The mynah drafts the "low-battery jio" and you send it through your own WhatsApp, so no friend install is needed.

**7. `worry-fold` (Kiasu Crane): 2am worry dump becomes parked boats plus one if–then.**
- *Rubric:*
  - **W:** the strongest visual transformation among the vent ideas.
  - **E:** worry postponement (Borkovec) plus implementation intentions is a legitimate combination.
- *Weakness:* the LLM does the sorting for you, which removes the skill. It overlaps with 8 other "dump and park" ideas.
- *Change:* make the user drag the one crane they can control, with the AI only proposing. At 5pm the next day, bring the parked boats back to show most of them sank on their own. That is a measurable "worry came true?" rate.

*Honourable mention:* `plot-twist-cafe`, the most LLM-native idea, held back by contested symptom evidence for CBM-I.

## 2. Patterns judges will be tired of

- **Mascot + hawker noun as the SG hook.** "Otter" appears about 95 times, "kopi" 117, "curtain" 76, and mynah, kueh, void-deck cat and pangolin all recur. The test: delete the mascot and the food words. Is it still Singapore-specific? For about 80% of the ideas, no. The SG hook should be the *moment* (results day, book-in, CHAT intake), not the animal.
- **Singlish as a gimmick.** LLM-generated Singlish reads like a parody to local judges, and it centres one community. Use Singlish in micro-copy written and tested by real students, never as generated output.
- **The 10-second physiological sigh.** Balban 2023 is five minutes a day for a month. The IMH judge will catch the dose mismatch at once.
- **Gollwitzer as a universal citation.** It is cited for rehearsal, CNY, bedtime and tabs. Implementation intentions isn't evidence for any of those.
- **Interrupts that punish.** Curtains dropping mid-cram in exam week mean an uninstall by day 3. Only interrupts tied to an avoidance behaviour hold up.
- **Passive sensing as magic.** Keystrokes, voice pitch and webcam posture. The cited studies are observational and group-level. They can't support individual detection.
- **A printed artefact for every vent.** Receipts, postcards, zines, boarding passes and boats. What changed in the person?
- **Slug collisions:** `curtain-otter` ×2, `void-deck-cat` ×2, `mrt-sigh` ×2.

**Merge clusters (one representative each):**
- **Curtain / interrupt** (keep `doomscroll-curtain`): curtain-cat, both curtain-otters, encore-curtain, callback-curtain, curtain-chorus, void-deck-stage, chope-break, sigh-mic, otter-hum, posture-merlion.
- **Self-distancing** (keep `third-person-milo`): mochi-mirror, chichak-distancer, kind-echo, otter-narrator, void-deck-cat (Oyen Kaki), tipex-hamster, boss-hugger, reframe-court, submit-pigeon, paupau-bedside-plush.
- **Dump and park** (keep `worry-fold`): tapir-sigh, exam-mynah, bookout-otter, sunday-mrt, worry-tamago, shred-otter-receipt, vent-to-lofi, mugger-bonfire.
- **Reach out** (keep the beacon/jio merge): jio-pigeon, voice-jio, kaya-cat.
- **Savouring / gratitude**: kopi-receipt, void-deck-cat (pets), savor-sky, kopi-garden, three-good-detective, kopi-tiam-two, pass-the-kueh, kopicat-heat-sleeve.
- **Emotion labelling**: kopi-mood, feel-dle, kopi-check.
- **Commute breathing**: mrt-sigh ×2, mrt-sigh-puff, mrt-decompression, pango-bus-stop.
- **Tissue-packet chope**: chope-care-tissue, chope-table, chope-a-seat, study-coaster.
- **Future self**: future-you-call, postbox-2028, mynah-future-postcard.
- **Doomscroll**: doomscroll-kueh, doomscroll-pangolin, kaya-pause.

## 3. Blind spots

- **The step to a professional.** Only #1 touches it. Uncovered: what to do during the **26-day median wait** for specialist care, the **14% no-show rate**, a warm handoff (a prefilled mindline WhatsApp beats "here's a number"), and demystifying what a CHAT session is actually like.
- **Parents as users, and consent.** MOH ran a 2026 consultation on guidelines for young persons' access to mental health services, the source of the 70% figure. Under-18 consent is a live policy question. No idea engages it.
- **Boys, men and NS.** 65.8% of 2024 suicides were male. Almost every idea assumes a user who wants to vent or journal. NS appears in one idea and a few footnotes. A design for guys who won't "talk about feelings" (action-first, banter-first, through a bunk or section) is an empty lane.
- **Measurement.** Exactly one line in 99 ideas names a validated scale. Every finalist needs WHO-5 or PHQ-4 pre/post plus one behavioural proxy, and a kill criterion.
- **ITE students.** Most ideas assume a laptop and a uni workload. They need to be phone-first, short and low-literacy.
- **Multiracial lens.** Kopi uncles, CNY aunties and Chinese idioms dominate. Malay, Indian and Muslim youth aren't visible.
- **Crisis detection beyond keywords.** "sian until want to die" is hyperbole, while "I'm tired of everything" may not be. Nobody designs for ambiguity.
- **Untouched:** online harms, part-time-work money stress, LGBTQ+ youth, young carers, tools for counsellors.

## 4. Kill list

- `kampung-terrarium`: a projection-wall and NFC ecosystem in canteens is a platform, not a flow, and is unfeasible.
- `mrt-tetris`: Holmes' Tetris paradigm targets trauma flashbacks within hours of a trauma. Applying it to an "awkward moment" misreads it.
- `future-you-call`: cloning and ageing a teenager's voice is a deepfake and consent liability. The source paper was text-only.
- `tempo-canary`, `keystroke-otter`, `merlion-barometer`: individual stress detection from pitch or typing isn't validated, and false positives erode trust.
- `posture-merlion`: a webcam watching you, and posture isn't mental health.
- `doomscroll-pangolin`: iOS Live Activities can't see scrolling in other apps, so the core mechanism is impossible.
- `void-deck-stage`: anonymous strangers' notes at 1am carry contagion and moderation risk.
- `secret-kueh`: anonymous messages in class groups. One LLM miss means a bullying incident, and the mental-health link is weak.
- `kopi-koi`: tab hoarding isn't a mental-health problem.
- `chope-crane`, `mugger-bonfire`: Focusmate, Forest and Discord study rooms already exist.
- `void-deck-kakiglow`, `shred-otter-receipt`, `pango-bus-stop`, `mrt-sigh-puff`: these need hardware or permits for public infrastructure (town council, NLB, LTA/SMRT). That isn't a cheap first step.
- `kopicat-heat-sleeve`: a per-cup cost, vendor buy-in, and no measurable outcome.
- `chope-sun`: a WebAR sprite 80 m away asks too much of a low-energy user.
- `curtain-cat`, `curtain-otter` (both): a gratitude toll mid-cram means an uninstall.
- `eraser-kaki`: commercial use of the flag is restricted. Also a duplicate.

## 5. Hard questions finalists must survive

1. "70% don't seek professional help. Show the funnel from your app to a human, and the number you expect."
2. "Paste the same input into ChatGPT. What does yours do that it doesn't?"
3. "A user writes 'sian until want to die lah'. What happens, second by second? What if it's a real disclosure your filter misses?"
4. "Your paper tested X for N minutes over N weeks in adults. You deliver 15 seconds once. Why expect any effect?"
5. "Under-18 users: consent, PDPA, and where the text goes. Is it sent to a US LLM provider?"
6. "What brings someone back in week 2, once the mascot is no longer novel?"
7. "Who pays? Running cost per user per month, and is the buyer MOE, an IHL, NYC or HPB?"
8. "How many students did you talk to, from which schools, and what surprised you?"
9. "What harm could it do: dependence, a friend discovering AI-written empathy, a parent reading the drafts?"
10. "What would you measure in a 4-week pilot, and what result would make you stop?"
