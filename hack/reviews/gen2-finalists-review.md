# Finalists review: the toughest judge on finals day

Reviewer: independent Opus 5.5 review thread. Date: 2026-12-08, about 13:05.
Read: `finalists/<slug>/SPEC.md` and `PACK.md` (storyboard, wow moment, paper slide, Q&A), `ideas/gen2/blind-spots.md`, and the three wireframes, rendered screen by screen in headless Chrome.
**Snapshot caveat:** the Neon UI/UX audits were still editing `hi-lite/` and `worry-bird/index.html` while I captured them, and those changes were uncommitted. My wireframe notes describe that moment. Re-check the items I list once the audits commit.

## Verdict up front

| Finalist | Rubric /10 | W R C L B | Wow lands? | Q&A holds? | My gen-1 fixes landed? | Wireframe |
|---|---|---|---|---|---|---|
| **Worry Bird** | **7.7** (N8 F8 E7 S7 P9) | 9 10 9 8 9 | **Yes**, the best on the board | Mostly. Q1 and Q3 are too timid | 4 of 5 | Cute and calm, but the money line is hidden |
| **Hi-Lite** | **7.9** (N8 F8 E8 S8 P7) | 7 8 7 8 8 | Moderate. The crisis pivot is the real moment | **Strongest**, but answers read like legal disclaimers | 3 of 4 | Best mascot, but the payoff is missing |
| **Parrot First** | **7.6** (N9 F7 E6 S8 P8) | 7 8 9 8 8 | Weakened. The clipboard handoff is less magic than before | Honest but deflating. The evidence gap is admitted out loud | 3 of 4, impersonation only half fixed | Most polished art, but the authorship is contradicted on screen |

**My single pick: Worry Bird.** The full argument is at the bottom.

---

## Cross-cutting problem: honesty has turned into hedging (fix before recording)

The Astra fact-check passes did their job. Every claim is now scoped correctly. But the caveats have spread into the **voiceover and the end cards**, where they cost P (10%) and confidence on every other criterion. A judge hears hesitation as "they don't believe in it." Examples:

- Worry Bird end card: "**Kai's demo week:** Most never hatch." This puts a caveat inside the tagline.
- Worry Bird VO, 2:30: "The papers studied those techniques. Our student version still needs testing."
- Hi-Lite VO, 1:50: "Here, both sides of the chat are acted and the cue is scripted."
- Parrot First VO, 1:30: "This one's staged." Then at 2:10 the VO says: "**None of those studies tested whether practising your own first message helps you reach someone.**"
- Several Q&A openers concede first: WB Q1 "You could keep a note or ask a chat to sort it…", PF Q5 "ChatGPT can rehearse a conversation…", HL Q8 "We don't yet."

**Rule for the deck and video:**
1. Put one small on-screen label, "Dramatised demo", in the corner of demo shots. Don't say it in the VO.
2. Keep caveats in **one** "What we know / what we'll test" box on the paper slide.
3. Each Q&A answer follows **claim, then evidence, then safeguard, in two sentences**, and opens with the strength. For example: "No. ChatGPT waits for you to open it at 1 am and keeps you chatting. Worry Bird does the opposite: two seconds to park a worry, nothing back until Worry Time, then one move and a door to a human."

Honesty stays intact. Only where it sits changes.

---

## 1. Worry Bird

### Video and wow (1:30–1:50)
The hook (reading the same page 4 times while worries interrupt) is the most relatable 30 seconds of any finalist. Every judge has been there. The bulging belly at scrap #13 ("what if I sneeze during the paper") is a real laugh beat. The wow has three clean beats: cough-up → **13 snap into 2** → *you* fix a mislabel and pick one move. The "AI proposes. You fix it." caption answers the AI-authorship objection without words.

**Problems:**
- **The needs section, 0:30–1:15, reads three statistics aloud in 45 seconds.** Judges stop listening after the first. Keep one spoken stat (the 70% professional-support figure, or the anxiety figure) and put the others on screen only.
- **"33.8% of 15–19-year-olds, 34.1% of 20–24 severe anxiety"** comes from `sg-stats.md` and cites Subramaniam et al. 2025, *Asian J Psychiatry*, doi:10.1016/j.ajp.2025.104405. Press coverage confirms a 34.1% subgroup figure, but I couldn't independently confirm which age bands each figure belongs to. **Someone must read the paper's table before the slide ships.** The safe fallback is the IMH headline: "about 1 in 3 (30.6%) of 15–35-year-olds reported severe or extremely severe depression, anxiety and/or stress symptoms."
- **The human bridge is the weakest beat.** "Day 3" badge → three choices → a 3-second NS inset. For the 70% stat to pay off, the close (Kai texting "surviving chem, kopi later?" → "omw") is good. Keep it, and cut the NS inset to make room.

### Q&A stress test (finals-day version)
- **"Isn't exam worry just a study-productivity problem? Why is this mental health?"** This is the question the pack *doesn't* pre-empt, and it's the one I'd ask first. Answer: uncontrolled worry predicts anxiety and insomnia. McGowan & Behar's worry-time trial reduced anxiety and insomnia as well as worry. And the bird is an on-ramp to a person when the same worry won't leave. **Add this as Q11.**
- Q2 (crisis): solid. "Just venting never counts as proof of safety" and the always-on "talk to a person now" button are what practitioners want to hear.
- Q3 (effect sizes): correct but defensive. Rewrite as: "Small but real effects across 7 trials, and our version is cheaper than any therapist-delivered dose. The pilot tests whether students actually use it."
- Q6 (privacy): now coherent. Manual grouping stays on the device. Cloud grouping is opt-in and requires verified zero retention. Good.

### Did my gen-1 fixes land?
| Fix I asked for | Status |
|---|---|
| Telegram privacy contradiction | **Landed.** Moved to phone-first with a 7-day local expiry and opt-in cloud grouping |
| 48 h wipe vs 3-day recurrence | **Landed.** A 7-day expiry supports the 3-day bridge |
| "Handled" counts as a win, and neutral outcome choices | **Landed.** happened / handled / didn't happen / still open / skip |
| Minimum-flick and low-count state | Not addressed. Add a "only 3 today" state |
| SG exam-slang test set for the crisis gate ("ch7 dead", "die liao") | **Not landed** in the pack. Two-Beat's design covers the concept, but there's no test set and no slide. Build the side-by-side from blind-spots `two-beat` (a keyword bot fails both cases, ours handles both) as a **backup slide**. It's the best safety asset in the repo and no finalist uses it |

**New technical gotcha:** the SPEC says "home-screen widget" and the cost model implies a web app. **A PWA can't put a text-input widget on the home screen**, and iOS widgets can't take typed input at all. A tech judge will catch this. Say "home-screen icon that opens straight to the input", or commit to native.

### Wireframe: cute or sloppy?
**Cute, calm, consistent.** The hand-drawn round bird, warm cream and yolk palette, curtain card (a nice nod to the user's seed), cracked eggshell and proud strut all match the cute brief without being childish. Problems, in priority order:
1. **"13 became 2" is a tiny grey header.** That's the one line every judge should remember, and right now it's the smallest text on the screen. Make it the biggest thing on screen 4, animated from 13 down to 2.
2. **The eggs read as pill buttons.** Give them an egg shape (a narrower top), speckles and a slight wobble.
3. **On the "next day" screen the crack line runs straight through the label "letting mum down ×8"**, so it looks like the text is struck out, and at a glance it reads as "crossed out mum". Move the crack above the label.
4. **The belly bulge at 13 is too subtle.** It's the laugh beat, so make it twice as big.
5. The pager dots on screens 6–7 show the first dot as active (a state bug).
6. There's no wireframe for the Day-3 bridge or the Flipside card. The bridge is the human moment, so it needs one screen.

**Kill/keep: KEEP. My #1.**

---

## 2. Hi-Lite

### Video and wow
The hook is strong and specific ("don't stress bro, sleep early can already" hovering over Send). The deadpan sigh at "sleep early can already" is a genuinely funny, human-written beat. The **crisis bridge at 2:45** (cap snaps shut, goes grey, 995 first, "you can get help yourself, even if your friend says no") is the most trustworthy 30 seconds in any of the three videos. Practitioner judges will nod.

**But:** the scripted wow (a squeak and a 5-word card) is *small*. On a projector in a room, a yellow underline is not an "oh!" moment. The emotional peak is the crisis pivot, and the pack deliberately keeps it out of the wow. Consider making the 1:30 wow the **pair** of the squeak and an immediate cut to the friend's "actually yeah, can call for 10 mins?". The payoff of the highlight is the friend opening up, not the highlight itself.

### Q&A stress test
- Q2 (a teen carrying a friend's suicide risk): **excellent.** "Once an adult or responder takes over, you can step back" is exactly right.
- Q4 ("just ChatGPT?") is **too technical for this panel**: "span offsets and a move ID". Translate it: "It physically can't write your message. It can only point at a phrase and show one of 6 human-written listening moves."
- Q7 (a user pastes the friend's message anyway): the answer only describes the risk. **Add a mitigation**: a client-side check that warns when the draft looks like a pasted incoming message (quote marks, a name, or >2 sentences in second person).
- Q9 (retention): "Whether they come back is a pilot question." That reads as giving up. Instead: "It's not meant to be daily. Success is being used on the 3 nights a year it matters, and Practice Mode makes sure they've seen it before then."
- **Unasked question to prepare:** "Your friend texts at 1 am and you leave WhatsApp to open another app?" Answer: Practice Mode in PSL/peer-supporter onboarding is how they learn the moves. The pocket tool is the reminder. A keyboard extension is the roadmap.

### Did my gen-1 fixes land?
| Fix | Status |
|---|---|
| Drop the on-device claim unless demoed | **Landed.** Now "proposed cloud endpoint, verify retention, on-device is future" |
| HAILEY safe wording | **Landed** ("associated with 19.6% higher…", plus the adult/rewrite caveat) |
| Remove the unverified "PSLs ≈ 5%" | **Landed.** It now uses the verified "over 2,200 IHL peer supporters trained by HPB in 2023" |
| Lead with "trained in the morning, in your pocket at 1 am" | **Half.** Practice Mode is still a 3:50 afterthought. Move a 5-second Practice Mode shot up to 1:15 so the distribution story is set up early |

### Wireframe: cute or sloppy?
**The best mascot of the three**: a chunky lime highlighter with a cap and face that turns grey and capped in the crisis state. The black lock screen at 1:14 is a great cold open. The chips screen ("their text stays out") is clean. The crisis screen is calm and complete. But there are **sloppy gaps in the exact frames that matter**:
1. **The wow screen depends on animation.** The highlight bar and the move card start at `scaleX(0)` / `opacity:0` and only appear when a JS class (`wow-play`) fires. In my headless render the screen showed the grey draft with **no highlight, no card and no mascot**. Any static export (deck PDF, thumbnail, screenshot) will show an empty wow screen. Make the end state the default and animate *into* it.
2. **There's a stray space before the comma**: "don't stress bro , sleep early". It comes from the `hl-wrap` inline-block. It's a tiny thing, but it's on the hero screen.
3. **The user's rewrite contradicts the pack and the pitch.** The wireframe has "that sounds really heavy. chem or something else?", which is tidy, lower-case and therapist-ish, so it reads as AI-written. The pack has "eh sounds damn heavy lah. still awake? want to vent or just sit on call?" Use the pack's line. The whole pitch is "your own voice", and the wireframe shows the opposite.
4. **The final chat screen has no friend reply.** The README promises "thanks… yeah can call?". Without it the flow ends on a one-sided message, and the human payoff is missing.
5. **The crisis buttons put SOS 1767 first and 995 last**, while the pack and the Astra fix say "995 first on crisis card". Make the wireframe match the pack.

**Kill/keep: KEEP. My #2, and #1 if the panel turns out to be practitioner-heavy.**

---

## 3. Parrot First

### Video and wow
The hook (typing "Hi I think I'm…" to mindline, then holding backspace until it's all gone) is powerful and true. The "Eat already?" laugh beat for Mum is the best cultural micro-moment in the repo. The concept "parrots repeat, so Pip repeats *your* line" is clever: the mascot's nature *is* the mechanism.

**But the wow got weaker in the fix pass.** In gen 2 the payoff was WhatsApp opening with your sentence already in the box. Now, correctly for privacy, it copies to the clipboard, opens a *labelled demo composer*, and you tap Paste. On camera, that's three steps where the old version had one magic step, and the VO says "This one's staged." The emotional beat (thumb hovering over Send in silence) survives, but the "how did it do that" moment is gone.

**The paper slide, 2:10–2:55, ends with the VO admitting no study supports the core mechanism.** That honesty is admirable, but it hands E (20%) away on camera. Move "what remains untested" to the slide's caveat box and to Q&A. In the VO, lead with Gulliver (barriers) and Oldham (preparation improves attendance), which is the stronger and more relevant anchor. Then say "we test the rest."

### Q&A stress test
- Q4 (impersonating mindline): the answer is honest ("No mindline endorsement has been obtained"), but **the hero scenario is still mindline**, so the question will definitely be asked, and "we haven't asked them" is a weak position from which to pitch a *government* service's front door to an NYC-backed panel. My gen-1 fix was to make a parent, tutor or counsellor the hero and keep mindline as a scripted card. That was **not adopted**.
- Q3 (minors): the **18+ opt-in pilot** is a smart, defensible move.
- Q8 (abuse at home): good. It routes to NAVH and never role-plays an abuser.
- Q9 (retention): "Retention is the wrong metric" is the best retention answer of the three finalists.

### Did my gen-1 fixes land?
| Fix | Status |
|---|---|
| Fix the 70% framing ("professional support") | **Landed** word for word |
| Remove the misleading parent-gap stat | **Landed** (it's gone from all packs; still in `blind-spots.md` `before-you-knock`, so keep it out of anything new) |
| Re-anchor Cross 2011 honestly (helpers, not seekers) | **Landed** |
| Stop the LLM playing mindline / make another contact the hero | **Half.** There's a "Practice Partner — Not mindline" badge in the pack, but mindline is still the hero. **The wireframe badge only says "Pip · practice partner"** (no "Not mindline"), Pip's first line on screen is "practice for mindline. try any words", and the SPEC still says "Pretend I'm the person at mindline." The three files disagree |

### Wireframe: cute or sloppy?
**The most polished art.** Pip, the green parrot with an oversized headset, is the most lovable character in the repo. The bubble chooser (mindline / counsellor / mum) and the "anonymous is ok" swipe card are clean. But:
1. **The wow screen contradicts the pitch.** "before": *"um hi i don't know if this counts but i haven't been ok"* → "your line": *"Hi, I haven't been okay lately. Can we talk?"* That isn't the user's words repeated. It's a rewrite that matches the wing-tap starter ("Hi, I haven't felt okay…"). A judge will ask, "Did Kai write that, or did the AI?" and the screen answers "the AI". Either show a real "your clearest sentence, verbatim" pick from turn 2 (as the pack's own example does: "Hi, I haven't been sleeping well before exams…"), or rename it to "your line, tidied. Edit anything" and own it.
2. The badge text doesn't match the pack (see the fix table above).
3. Two consecutive near-identical "tap Pip's wing" screens.
4. The "send for real" screen doesn't show the handoff target (the mock mindline chat), so the wow ends on a button.

**Kill/keep: KEEP as the third option, but it's the weakest of the three on finals day** unless the hero scenario changes and the authorship screen is fixed.

---

## Blind-spots gen-2 file (missed last round)

| Idea | My call | One-line reason |
|---|---|---|
| `two-beat` (hyperbole vs hidden despair gate) | **Use it as the shared safety slide for whichever finalist ships** | The side-by-side "keyword bot fails both, ours handles both" is the strongest answer to hard Q2 anywhere in the repo. It's a backup slide, not a product |
| `first-chair` | Merged into Parrot First. Fine | Oldham 2012 (preparation improves attendance) is a better anchor than anything else Parrot First cites. Lead with it |
| `fortnight-crumb` (Breadcrumb) | **The best bench idea. Underrated** | Counsellor-facing, keeps the human in the seat, strongest F and S, and an obvious pilot partner. Not cute enough to win the room |
| `before-you-knock` | Bench. **Citation flag** | Its summary still uses "~1 in 10 parents noticed", the misleading YEAR framing. The correct framing is "about 10% of parent respondents reported observing clinical-level symptoms" |
| `sub-in-bench` | Bench | Good boys/NS angle. Folding it into Worry Bird's NS preset is enough |
| `pocket-pebble`, `lantern-lens`, `clock-out-clip` | Bench | Real gaps, but each needs its own pitch. Mention them on a "who else this reaches" roadmap line at most |

Nothing in blind-spots beats the three finalists. **But `two-beat` should appear in the final deck regardless of the pick.**

---

## My single pick: **Worry Bird**

The rubric scores are within noise of each other (7.6–7.9), so the tie-breaker is what actually decides a 5-minute final with 3 minutes of Q&A:

1. **Every judge persona relates within 10 seconds.** That includes the 40-year-old NYC officer and the counsellor, not only students. Hi-Lite needs you to picture a friend in crisis. Parrot First needs you to picture being ready to text a helpline. Worry Bird only needs you to remember the night before an exam.
2. **It has the only wow that's visual on a projector and is the paper's mechanism made visible.** "13 became 2" is the CBT insight, shown in 3 seconds. "9 of 11 never hatched" is a second beat. Neither needs narration to land.
3. **It has the smallest harm surface.** The user is never in crisis by design, there's no third party, no impersonation and no helper burden. The hardest practitioner questions (helper responsibility, mindline endorsement) don't apply.
4. **It's the user's own taste** (cute, the curtain, a desk pet). Conviction shows in a pitch.
5. **It's the cheapest to make real tonight.** Clustering 13 short strings with an LLM and a nice animation is a few hours of work.

**What could lose it:** the judge who asks "is exam worry really *mental health*?" (add Q11), and a weak human bridge. **Before recording:**
- (a) Make "13 became 2" the biggest text on screen.
- (b) Cut the needs VO to one spoken stat and verify the 33.8%/34.1% table.
- (c) Add Q11.
- (d) Strip caveats out of the VO and the end card.
- (e) Add the `two-beat` side-by-side as a backup slide.
- (f) Fix "widget" vs PWA.

**If the user prefers the safest choice over the most memorable one:** Hi-Lite, with its wireframe gaps fixed (static wow end state, own-voice rewrite, friend reply, 995 first).
