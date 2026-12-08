# Hi-Lite v2 — SPEC (v2 finalist A, canonical)

**Pitch:** When a friend texts "I'm so done lol", Hi-Lite coaches your reply. It never writes it.
**Repo:** reuse `hi-lite` (Collaboration95/hi-lite). v1 spec: hack/finalists/hi-lite/SPEC.md. Gen-2 detail: hack/v2/ideas/gen2/A-hi-lite-v2.md. Red team: hack/reviews/v2-gen1.md.

## The problem moment
1:14 am. A friend texts "honestly I'm so done lol". You care, so you type "don't stress bro, sleep early can already" and freeze over Send. Or a groupmate says "actually I've been seeing a psychiatrist", and the group's kind instinct is "poor thing, we'll take your slides". That quietly sidelines them. Teen MHFA-style training raises what students *intend* to say, but it doesn't change what they actually do months later (Hart 2022). The gap is at the moment of the reply.

## Who
Any 16–25 student who is the friend someone texts. Peer supporters (MOE PSLs, HPB-trained IHL peer supporters) are the first adopters.

## The one flow (5 screens)
1. **Situation.** First and biggest: **"⚠ I'm worried they may be unsafe"**, which goes straight to the crisis bridge, before any typing. Then chips, with no login and no paste: `heavy text` · `they opened up` · `exhausted / numb` · `family / NS`. Subline: "their text stays out".
2. **Your draft.** You type only *your* reply. An on-device pasted-quote blocker runs, plus the two-beat safety gate. A quiet cue sits on heavy-text chips: "could 'done' mean more? You can ask directly."
3. **The coach (the wow).**
   - *Heavy text:* Nib the highlighter sighs at "sleep early can already" and squeaks a yellow streak under "don't stress bro". It holds up **one** dismissible move card: **"Name the weight"**. There is **no rewrite button**.
   - *They opened up:* Nib tips the **Balance Beam** (Avoid ← Equal teammate → Pity) toward *Pity* over "poor thing, we'll take your slides" and shows one move: **"Offer choice, not pity"**.
4. **Your words → Copy.** You rewrite in your own voice. Nib nods and the beam levels. "Copy to WhatsApp" logs a content-free local timestamp. That's the **reply copied** metric; whether it was **sent** comes from the 7-day self-report. The friend replies (in the demo, labelled **"Dramatised"**): "actually yeah, can call for 10 mins?"
5. **Crisis bridge** (from ⚠, "talk to a person now", or a clear-risk gate). Nib caps shut and goes grey and still:
   - **"You're not their counsellor. Bring in an adult *with* them."**
   - **Danger now? Call 995 first.**
   - 1. Ask directly (practitioner-reviewed wording). 2. Stay in touch if safe. **Don't promise secrecy:** "I care too much to keep this secret, so let's tell someone together." 3. If you think they might not be safe, bring in a trusted adult now, even if they say no.
   - **SOS 1767** · **SOS CareText WhatsApp 9151 1767** · **mindline 1771** (WhatsApp +65 6669 1771).
   - "You don't have to carry this alone either."

Optional: **Practice mode** with 5 fictional SG scenarios (H2 Chem prelims, poly FYP groupmate, NS book-in Sunday, family clash, a facilitated safety drill) for daytime peer-supporter sessions.

## Wow moment (projector, 20 s)
Messy draft → Nib's deadpan sigh → the marker **squeak** under "don't stress bro" → one move card. The camera shows **no "rewrite" button** → the student retypes in their own Singlish → the friend's reply bubble arrives. A 10-second second beat: the disclosure chip, with the beam tipping to "Pity" and then snapping level.

## Character
**Nib**, a chunky lime-yellow felt-tip highlighter with stubby arms, big eyes and a clickable cap.
- **Precedent named on the comparison slide:** HAILEY (feedback and suggested rewrites for adult peer supporters), Kognito (simulated conversations), Grammarly tone, Koko. Hi-Lite's testable contribution is **one cue on your own words, with no rewrite**, that preserves the friend's or teammate's choice.
- **Poses:** sweep-squeak · beam-tilt / card-hold · happy nod · **capped grey** (safety: still, matte, no jokes).
- **Voice:** "their text stays out" · "ask before you fix" · "equal teammate, not porcelain" · "your words, not mine".

## PS mapping
| Outcome | Screen | Behaviour metric | Barrier |
|---|---|---|---|
| ① Concrete, respectful action | 2–4 | **Reply sent offering a choice** (7-day self-report: did an opportunity arise? did you reply?); local copy taps as a process measure only. No time target shown to students; blind-rated empathy on fictional vignettes (EPITOME-style) vs a static tip card | Uncertainty ("I don't know what to say") |
| ② Inclusive spaces | Chip 2 + Balance Beam | "Equal-choice offer sent" (7-day self-report); BtL-comparable attitude item | Benevolent stigma / pity, avoidance |
| ③ Help-seeking as strength | Crisis bridge | Bridge completion in practice; the helper brings in an adult; the helper's own help-seeking item; helper WHO-5 | "Snitching" norm, secrecy |

## Evidence (safe wording from hack/research/anchors-verified.md + hack/v2/research/behaviour-evidence.md)
- **HAILEY (Sharma 2023, Nat Mach Intell):** "In a 300-person TalkLife trial, AI feedback was associated with 19.6% higher conversational empathy", and 38.9% higher among supporters who reported difficulty providing support. Caveat: adults, suggested rewrites. Our highlight-only youth adaptation is untested, and the pilot tests it.
- **Hart 2022:** "Teen MHFA improved students' intended responses to a peer in a vignette, while measured peer-helping behaviours did not significantly improve at 12 months." This is why the help sits at the moment.
- **Dazzi 2014:** "A review of 13 studies found no statistically significant increase in suicidal thoughts after participants were asked about suicide." This is why "ask directly" is safe.
- **SG:** the problem statement cites BtL FY2025: 94.1% of 2,087 programme participants aware, but attitudes and help-seeking willingness declined (secondary press). MOH 2026: 70% of young persons with symptoms did not seek professional support (use the exact safe wording in anchors-verified.md). HPB trained over 2,200 IHL peer supporters in 2023.

## Safety
- The deterministic two-beat gate runs **before** any model call. Clear risk goes straight to the crisis bridge. Ambiguous SG hyperbole ("sian until want to die") gets a calm check-in with help already visible, and "just venting" never counts as proof of safety.
- Persistent "talk to a person now". No diagnosis. No 6389 2222.

## Privacy
- The friend's message, name and chat history never enter the app. An on-device blocker refuses pasted quotes and names before anything leaves the phone.
- **Practice mode (fictional drafts)** uses the cloud model via a server-side proxy that returns strict JSON `{span, zone, moveId}`. It never returns a generated reply.
- **Real conversations:** a typed draft can still name a classmate. So the pilot default is on-device feedback (pattern rules, with a small local model as phase 2), and cloud live mode is opt-in, with a plain notice and a verified no-logging proxy (network requests checked before we promise zero retention). Age-appropriate privacy information, with a separate pilot consent choice.
- No accounts. The crisis bridge works offline.

## What we added to fit the PS (vs the v1 Hi-Lite build)
1. Chip 2 becomes "they opened up", with the **Balance Beam** (outcome ②, benevolent stigma).
2. The crisis bridge is rewritten helper-first, with the MHFA "don't promise secrecy" line (outcome ③).
3. The on-device pasted-quote blocker + deterministic gate in `safety.ts`.
4. The content-free reply-sent metric hook (behaviour, not awareness).
5. A printable "Marker & Beam" card for non-tech partner workshops.
6. Walk-with-you is excluded (it belongs to Plus-One).

## Distinctness
| | **A Hi-Lite v2** | B Care Label | D Plus-One |
|---|---|---|---|
| Who's struggling | the friend | anyone | me |
| When | the 1 am text / a disclosure | calm day → read on rough days | before the scary step |
| Hero | ① support | ② inclusion | ③ help-seeking |
| Wow | highlighter on *your* draft | the ramble stitches into a tag | +1 Pass + the plate clangs |

## What's new vs existing
- **BtL half-steps:** content to watch. Hi-Lite coaches your live draft and counts the reply sent.
- **Kognito Friend2Friend** (https://kognito.com/solution/friend2friend/): a simulated role-play. Hi-Lite is under 30 s on your real draft.
- **Chat Circles:** monthly groups. Hi-Lite is in your pocket at 1 am.
- **MOE PSL / HPB peer supporters:** training beforehand improves intentions, but measured helping didn't differ at 12 months (Hart 2022). Hi-Lite is a scaffold at the moment that complements training.
- **ChatGPT:** writes the reply for you. Hi-Lite never does. The moat is the constraint, the flow and the distribution.

## Pilot + cost
- **Partners:** one IHL peer-supporter club + one JC PSL cohort + IMPART LEVEL volunteer onboarding, with practitioner copy review.
- **Month 1:** consent + baseline → 10-min practice + live use vs a static tip card → 7-day self-report + blind vignette rating.
- **Cost:** free to students. About S$380–620/yr for hosting + model per 1,000 active students (estimate). Grants: PAYM YN / NYC Young ChangeMakers (verify caps).
