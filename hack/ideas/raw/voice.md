# Divergent Ideation — Voice & Audio

Angle: speaking instead of typing, voice notes, vocal prosody/stress cues, AI voices, sound design, music, MRT ambient audio, Telegram voice notes, podcasts-for-one, hearing your own words in a kind voice.

---

## future-you-call — Call Me in 5 Years
- **Pitch (1 line):** A 2-minute live voice call with an older, calmer version of your own voice who remembers what you survived last semester.
- **Summary (≤2 lines):** During an exam or FYP spiral, you tap "Call 2031 Me" and have a real-time spoken conversation with a gently aged, steadier clone of your own voice grounded in your past voice-note wins. Built on MIT Media Lab's "Future You" intervention, shifted from text chat into realtime voice so it lands emotionally in 90 seconds.
- **The one flow (3–5 steps):**
  1. One-time opt-in setup: read a random 20-second passphrase aloud (proving it is your own voice) and record one 15-second proud memory.
  2. At 1am before an exam or submission, tap "Call 2031 Me" — your phone shows an incoming call screen from "You (2031)".
  3. Speak freely for 2 minutes; a realtime voice LLM replies in your gently warmed/lowered voice, referencing your own past resilience ("Remember when you thought you'd fail Year 1 sem 2?").
  4. Call ends with one concrete 10-minute next step and a one-tap option to delete the audio and voiceprint immediately.
- **Wow moment (what the judge sees in the video):** Live screen-and-audio recording: a stressed student picks up an incoming call from "You (2031)" and judges audibly react when the student's *own* calmer, 5-years-older voice answers back in natural Singlish-inflected English, remembering their actual past win. (Impossible 3 years ago: sub-second realtime speech-to-speech LLM + zero-shot emotional voice aging.)
- **Character / cute factor:** Minimal character — the emotional hook is the familiar incoming-call UI with a slightly weathered Polaroid-style avatar of your future self and a warm "5 years ahead" badge.
- **Paper anchor:** Pataranutaporn et al. 2024, *Future You: A Conversation with an AI-Generated Future Self Reduces Anxiety, Negative Emotions, and Increases Future Self-Continuity*, IEEE FIE, https://doi.org/10.1109/FIE61694.2024.10893443 (and Hershfield 2011, *Future self-continuity*, Ann. N.Y. Acad. Sci. 1235:30–43) — we implement the guided future-self dialogue protocol in live voice rather than text.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Requires 2024–2026 realtime voice-to-voice LLMs and zero-shot voice synthesis to hold an unscripted, low-latency, emotionally paced spoken call in the user's own prosody.
- **Singapore hook:** Anchored to peak local inflection points—A-Level/O-Level countdowns, poly FYP crunch, university GPA spirals, and NS-to-uni transition—where Singapore youths struggle to picture life past the next grade.
- **Safety note:** High consent/misuse risk with voice cloning. Handled via: (1) strict liveness passphrase check so you can only clone *your own* live voice (never an ex, parent, or deceased person); (2) explicit PDPA consent, 18+ default or guardian/school opt-in for under-18s, zero training on user audio, one-tap voiceprint deletion; (3) clear framing ("AI reflection exercise, not fortune-telling or therapy"); (4) any self-harm/crisis phrasing immediately breaks character and opens direct tap-to-call buttons for **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** MIT's *Future You* research demo (text-only chatbot) and Character.ai (fictional personas, safety controversies). We use strict single-self consent, realtime voice, and a 2-minute hard cap so it builds self-continuity instead of parasocial dependency.
- **Self-score 1–10:** W(10) R(9) C(6) L(10) B(8)

---

## otter-hum — Bishan Hum
- **Pitch (1 line):** A sleepy Bishan otter pup on your screen that can't fall asleep until you hum four slow breaths with it.
- **Summary (≤2 lines):** Instead of silent breathing timers students ignore, a voiced otter mascot pops up during late-night mugging, squeaking softly and asking you to hum along. On-device microphone DSP tracks your pitch steadiness and exhale length—implementing Bhramari humming—while the otter harmonises back until it curls up asleep.
- **The one flow (3–5 steps):**
  1. During a study block (or via a quick hotkey), the Bishan otter pup waddles onto the corner of your screen, yawning in a tiny Singlish voice ("Eh… brain buzzing ah? Hum with me 30 seconds leh").
  2. You hum any comfortable low note on the exhale; on-device WebAudio/CoreAudio pitch and duration detection measures exhale length (no speech recognition, no cloud audio).
  3. The otter's fur ripples with soundwaves and it hums a warm fifth harmony back, gently stretching each exhale toward ~6 breaths/min.
  4. After 4–6 hummed exhales (≈45 seconds), the otter lets out a happy sigh, curls up asleep in your menu bar, and returns your screen.
- **Wow moment (what the judge sees in the video):** The presenter hums live into the laptop mic; the otter pup's ears perk up, it harmonises back in real time, and its animated belly visibly slows down to match the presenter's long exhale before snoozing with a tiny snore.
- **Character / cute factor:** Very high — an adorable, chubby Bishan-Ang Mo Kio Park otter pup with a tiny soft voice, expressive humming harmonies, and unlockable sleeping spots (Marina Barrage, Kallang River).
- **Paper anchor:** Trivedi et al. 2023, *Humming (Simple Bhramari Pranayama) as a Stress Buster: A Holter-Based Study to Analyze Heart Rate Variability (HRV) Parameters During Bhramari, Physical Activity, Emotional Stress, and Sleep*, Cureus, https://doi.org/10.7759/cureus.37527 — we implement short guided humming sessions targeting elongated exhalation to boost parasympathetic tone.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** On-device real-time pitch/breath-envelope DSP + lightweight expressive voice synthesis makes the character respond acoustically to your actual vocal vibrations rather than a passive countdown animation; optional silent-tap fallback for libraries/MRT.
- **Singapore hook:** Bishan otters are Singapore's most beloved local mascot, and humming at a home study desk or HDB room fits 11pm mugging culture without feeling "woo-woo" or clinical.
- **Safety note:** Zero raw audio leaves the device (amplitude and fundamental frequency F0 are computed locally in RAM and discarded immediately). Framed strictly as a short relaxation micro-break, not medical/respiratory therapy; includes a discreet "Need someone to talk to?" link to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** Calm/Headspace breathing circles (silent, easy to tune out) and Finch (cute pet, but tap-based). We turn your *voice/hum itself* into the game controller for a voiced local character, grounded in a published humming HRV paper.
- **Self-score 1–10:** W(9) R(9) C(10) L(6) B(9)

---

## kopi-cat-voice — Kopi-O Cat
- **Pitch (1 line):** A chubby void-deck cat on Telegram who hates typing and replies to your 45-second voice rants with a 15-second purring voice note.
- **Summary (≤2 lines):** Exhausted students won't download another wellness app or type journal paragraphs, but they already send Telegram voice notes every day. You rant in Singlish to Kopi-O Cat; it replies in a warm, voiced cat persona that gently names the one emotion underneath your rant (affect labeling) and asks one low-pressure question.
- **The one flow (3–5 steps):**
  1. Open Telegram (zero app install) and hold the mic to send Kopi-O a 30–60s voice note about your day—Singlish, sighs, and messy half-sentences welcome.
  2. Speech-to-text + LLM extracts the core feeling without lecturing or giving unsolicited productivity tips.
  3. Within 5 seconds, Kopi-O sends back a 15-second Telegram voice note in a cozy, slightly sleepy purring voice ("Sounds like you're not even lazy lah, just super drained from carrying that group project alone. Want to complain one more round or go sleep?") plus a cute sticker.
  4. Optional morning follow-up: one 5-second voice note checking in ("Remember to drink water ah").
- **Wow moment (what the judge sees in the video):** Judge sees a real Telegram chat; the presenter sends a messy Singlish voice note ("sian max, tutorial flopped, feel like idiot"), and 4 seconds later a Telegram voice-note waveform from Kopi-O plays aloud—purring softly, understanding "sian max", and reflecting the feeling with disarming warmth.
- **Character / cute factor:** Very high — **Kopi-O**, an orange-and-brown HDB void-deck community cat who "can't type because paws too big", speaks with cozy Singlish warmth, and sends hand-drawn kopi-themed stickers.
- **Paper anchor:** Lieberman et al. 2007, *Putting Feelings Into Words: Affect Labeling Disrupts Amygdala Activity in Response to Affective Stimuli*, Psychological Science, https://doi.org/10.1111/j.1467-9280.2007.01916.x + Murray & Segal 1994, *Emotional processing in vocal and written expression of feelings about traumatic experiences*, J. Traumatic Stress, https://doi.org/10.1007/BF02102784 — we pair vocal emotional disclosure with concise affect labeling.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Needed Singlish-capable ASR + LLM affect reflection + expressive prosodic TTS so the reply feels genuinely heard in voice, not a rigid decision-tree script.
- **Singapore hook:** Telegram is the de facto OS of Singapore JC/Poly/Uni life, void-deck cats are universal local comfort icons, and native Singlish voice understanding removes the awkward "Western therapist English" barrier.
- **Safety note:** Voice notes are transcribed transiently and deleted after generating the reply (no audio archive by default; PDPA-compliant opt-in summary only). Clear disclosure that Kopi-O is an AI companion, not a counsellor. Crisis keyword + intent classifier immediately drops the cat persona and sends warm, direct tap-to-call/WhatsApp links to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** Wysa on mindline.sg (text-heavy, English-only, clinical feel) and ChatGPT Voice (generic assistant that gives 5-bullet advice lists). Kopi-O lives natively inside Telegram voice notes, speaks Singlish, never lectures, and caps replies at 15 seconds.
- **Self-score 1–10:** W(8) R(10) C(10) L(8) B(10)

---

## kind-echo — Kind Echo
- **Pitch (1 line):** Rant your harshest self-criticism into a voice note, and hear the exact facts read back in third-person by a kind voice.
- **Summary (≤2 lines):** When you spiral ("I'm useless, I failed my quiz, everyone hates working with me"), typing CBT worksheets feels impossible. Kind Echo takes your 45-second spoken rant, rewrites it using **third-person self-distancing** with your own first name—stripping self-attacks while keeping reality—and plays it back in a warm narrator voice (or an optional gentler tone of your own voice).
- **The one flow (3–5 steps):**
  1. Hold to speak for 30–60 seconds whenever your inner critic is loud.
  2. The LLM extracts the objective facts, removes cognitive distortions, and reframes it into third-person ("Wei Ming had a rough quiz after three sleepless nights; one score doesn't erase how hard he's been trying").
  3. Audio plays back in a calm, kind voice (default: warm human-like narrator; optional opt-in: softened version of your own voice) with gentle acoustic guitar underneath.
  4. One-tap slider asks "Does this feel fairer?" and lets you keep the 20-second clip in a private "Kindness Pocket" or delete it immediately.
- **Wow moment (what the judge sees in the video):** Side-by-side audio: first we play a harsh, fast-paced 15-second student rant ("I'm so dumb, why did I even choose this course…"), then immediately hit play on the 15-second Kind Echo playback—hearing the exact same situation spoken back in third-person with startling tenderness.
- **Character / cute factor:** Moderate — a small glowing cassette-tape mascot ("Toby the Tape") that literally rewinds your harsh audio waveform from spiky red into a smooth, warm amber wave.
- **Paper anchor:** Moser et al. (including Kross) 2017, *Third-person self-talk facilitates emotion regulation without engaging cognitive control: Converging evidence from ERP and fMRI*, Scientific Reports, https://doi.org/10.1038/s41598-017-04047-3 + Falconer et al. 2016, *Embodying self-compassion within virtual reality and its effects on patients with depression*, BJPsych Open, https://doi.org/10.1192/bjpo.bp.115.002147 — we operationalize effortless third-person self-distancing and compassionate voice playback.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Rewriting idiosyncratic, emotionally charged spoken rants into accurate, non-cheesy third-person self-distancing—and rendering compassionate prosody—was impossible before modern LLMs and expressive neural TTS.
- **Singapore hook:** Targets Singapore's intense kiasu/impostor-syndrome inner critic (comparing RP, GPA, internship offers) without toxic positivity—keeping real facts intact while removing brutal self-labelling.
- **Safety note:** Never minimizes genuine abuse or danger (if a user describes harm by others or self-harm, it does *not* reframe the event—it validates safety and escalates immediately to **SOS 1767**, **mindline 1771**, **IMH 6389 2222**, or National Anti-Violence Helpline 1800-777-0000). Audio processed transiently; optional self-voice mode requires live consent passphrase.
- **Closest existing thing + how we differ:** Rosebud / Reflection AI journals (text-based, generic chat replies) and CBT thought-record apps (high friction). Kind Echo is voice-in, third-person voice-out in 30 seconds, directly implementing Moser & Kross's effortless neural mechanism.
- **Self-score 1–10:** W(9) R(10) C(7) L(9) B(9)

---

## tempo-canary — Canary Pitch
- **Pitch (1 line):** An on-device bird mascot that listens to how fast and tight your voice sounds—not what you say—and guides a 30-second reset.
- **Summary (≤2 lines):** Students rarely notice their own stress ramping up until they burn out before a presentation or viva. You speak any 10-second check-in (or practice one slide aloud); purely on-device acoustic analysis compares your pitch (F0), speech rate, and pause ratio against *your own baseline*, and a cute yellow-vented bulbul bird flutters down to pace two physiological sighs if you sound wound up.
- **The one flow (3–5 steps):**
  1. Quick 3-day personal baseline: read one neutral sentence aloud once a day when calm (stored strictly as numeric acoustic stats on-device).
  2. Before a presentation, tutorial, or late-night study block, tap the bird and talk for 10 seconds (even rehearsing your opening slide).
  3. On-device DSP compares your current pitch (F0), vocal intensity, and speech rate to *your* baseline—framed as "Voice Tempo: Rushed / Steady / Low Energy" (never a medical score).
  4. If tense/rushed, the bulbul chirps softly and leads two audio-guided physiological sighs (double inhale, long exhale) until a 5-second re-check shows your cadence settling.
- **Wow moment (what the judge sees in the video):** Live demo: the presenter speaks rapidly and tensely into the mic—the bulbul flutters higher and the acoustic meter shows "+18% faster pace, elevated pitch vs baseline"; after two guided sighs on camera, the presenter speaks again and the bird visibly perches calmly as pitch and pace drop back into the green zone.
- **Character / cute factor:** High — **Chirp**, a plump Singapore yellow-vented bulbul (the bird every student hears outside HDB windows) whose animated posture and soft chirps mirror your vocal cadence.
- **Paper anchor:** Schewski, Magimai Doss, Beldi & Keller 2025, *Measuring negative emotions and stress through acoustic correlates in speech: A systematic review*, PLOS ONE, https://doi.org/10.1371/journal.pone.0328833 (increased F0, intensity, altered speech duration under stress, calibrated to individual baselines) + Balban et al. 2023, *Brief structured respiration practices enhance mood and reduce physiological arousal*, Cell Reports Medicine, https://doi.org/10.1016/j.xcrm.2022.100895 (cyclic sighing).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** On-device neural VAD + prosodic feature extraction runs privately on phone/laptop CPUs without cloud upload—making personal vocal-cadence biofeedback possible on everyday student hardware.
- **Singapore hook:** Directly mirrors the paper-anchored "speech signal" winning formula while fitting local student life—oral presentations, PW/FYP vivas, and poly/uni project pitches—with a recognizable Singapore garden bird.
- **Safety note:** Explicitly framed as **non-clinical wellbeing / vocal-tension awareness**, never diagnosing anxiety, depression, or stress disorders (displaying individual variability disclaimers per Schewski et al. 2025). Zero raw audio recorded or transmitted; only ephemeral local numeric vectors (F0, WPM, pause ratio) stored under PDPA minimization. Crisis footer links to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** Clinical vocal-biomarker startups (Kintsugi, Sonde Health—cloud-uploaded, enterprise/clinical screening) and smartwatch stress scores (require expensive hardware). We run 100% on-device with zero hardware, zero clinical claims, and pair the cue immediately with a 30-second cute sigh reset.
- **Self-score 1–10:** W(9) R(8) C(9) L(7) B(8)

---

## mrt-decompression — Last Stop FM
- **Pitch (1 line):** Earbuds that blend the rhythm of your MRT commute into Singapore rainforest rain, timed to finish one stop before you alight.
- **Summary (≤2 lines):** Crowded peak-hour MRT rides amplify post-school exhaustion, yet abrupt "zen" playlists feel jarring against screeching rails. You pick your destination station; the app samples local rail rhythm (without recording voices), builds a soft ambient track that *matches* the train's tempo first (iso principle), and gradually slows into rain-on-HDB-window and MacRitchie forest audio right before your stop.
- **The one flow (3–5 steps):**
  1. Board the MRT with earphones in; tap your current line and destination station (e.g., Kent Ridge → Tampines, 28 mins).
  2. On-device audio analyzer detects ambient noise level and rhythmic cadence of the train (strictly spectral envelope, no speech capture).
  3. Phase 1 (first 3 stops): generates a warm lo-fi/synth texture matching the train's hum so your nervous system feels met, not clashed with.
  4. Phase 2 (middle to final stop): progressively slows BPM and crossfades into binaural Singapore rain, distant cicadas, and soft chimes—ending with a gentle 10-second chime + station reminder right before your doors open so you never miss your stop.
- **Wow moment (what the judge sees in the video):** Audio-first demo in the pitch video: judges hear real Circle Line MRT screech/rumble fade seamlessly into a rhythmic lo-fi pulse synced to the train, then melt into lush tropical rain as the animated MRT line map ticks from Clementi to Jurong East—giving instant goosebumps.
- **Character / cute factor:** Light-to-moderate — a tiny animated MRT train carriage with sleepy eyes ("Smol Train") slowly dimming its cabin lights as stations tick by on the Lock Screen Live Activity.
- **Paper anchor:** Heiderscheit & Madson 2015, *Use of the Iso Principle as a Central Method in Mood Management: A Music Psychotherapy Clinical Case Study*, Music Therapy Perspectives, https://doi.org/10.1093/mtp/miu042 + Buxton et al. 2021, *A synthesis of health benefits of natural sounds*, PNAS, https://doi.org/10.1073/pnas.2013097118 — we automate the iso-principle acoustic transition into restorative natural soundscapes.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** On-device acoustic scene classification and generative/procedural audio stem morphing adapts the soundscape in real time to actual train noise and remaining travel time instead of static MP3 loops.
- **Singapore hook:** Almost every ITE, JC, Poly, and Uni student spends 60–120 minutes daily on the MRT/bus; turning dead, overstimulating transit time into an effortless decompression ritual fits local routines with zero extra time cost.
- **Safety note:** Situational-awareness safeguard: automatically ducks audio for station announcements (transparency-mode prompt) and never uses full-volume noise masking on road crossings; mic spectral sampling never records, buffers, or uploads bystanders' speech (PDPA safe). Crisis support accessible via menu (**SOS 1767**, **mindline 1771**, **IMH 6389 2222**).
- **Closest existing thing + how we differ:** Endel (generic algorithmic soundscapes, pricey subscription, unaware of transit stops) and Spotify rain playlists (abrupt start, easy to zone out and miss your stop). We anchor specifically to Singapore MRT stop duration and apply the clinical iso principle to real transit acoustics.
- **Self-score 1–10:** W(8) R(10) C(7) L(6) B(8)

---

## podcast-for-one — Midnight Radio for One
- **Pitch (1 line):** Dump messy 30-second voice rants all week, and get a warm 3-minute Sunday-night radio show made just for you.
- **Summary (≤2 lines):** Students hate scrolling back through raw journals or relistening to their own stressed voice notes. Throughout the week you drop quick voice memos; every Sunday at 10pm, an AI late-night DJ stitches your week into a coherent, comforting 3-minute mini-podcast scored with soft rain—highlighting what you got through and one tiny win you already forgot.
- **The one flow (3–5 steps):**
  1. Whenever a week feels heavy (Mon–Sat), tap once to drop a 20–60s voice memo (or forward a Telegram voice note) and forget about it.
  2. Sunday 10pm: a notification arrives — "Your Sunday 3-min episode is ready."
  3. Put on earphones in bed and listen to a warm late-night radio host voice ("Hey Jiamin, welcome to Sunday 10pm—let's close the tabs on this week") narrating your week's arc with narrative closure, gentle lo-fi scoring, and one forgotten highlight from Tuesday.
  4. Episode ends with a soft radio sign-off and optional one-sentence intention for Monday; raw rant clips auto-expire after 7 days.
- **Wow moment (what the judge sees in the video):** Montage of three chaotic 5-second weekday student rants ("midterm killed me", "rain soaked my shoes", "ok lah got free bubble tea from CCA"), followed by pressing play on a lush, NotebookLM-quality 25-second Sunday radio snippet that turns those exact messy clips into a heartwarming story that makes the viewer smile.
- **Character / cute factor:** Moderate-to-high — a cozy retro bedside FM radio mascot with glowing amber tubes and a tiny sleeping antenna charm ("DJ Limpeh" or "DJ Milo", selectable warm local host voices).
- **Paper anchor:** Pennebaker & Seagal 1999, *Forming a story: The health benefits of narrative*, Journal of Clinical Psychology, https://doi.org/10.1002/(SICI)1097-4679(199910)55:10<1243::AID-JCLP6>3.0.CO;2-N — transforming fragmented emotional disclosures into a coherent narrative drives the mental-health benefit.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Turning unstructured multi-day spoken fragments into an emotionally intelligent, cohesive radio script + expressive broadcast-grade TTS + dynamic background music ducking was impossible before 2024 LLM+audio pipelines.
- **Singapore hook:** Directly hits the universal Singapore student "Sunday scaries" (9pm dread before Monday 8am lectures/assembly) and taps into beloved local late-night FM radio nostalgia.
- **Safety note:** Explicit weekly crisis check: if any weekday memo signals acute distress or hopelessness, the app does *not* wait until Sunday—it immediately pauses recording and offers warm direct links to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**. Raw voice notes auto-delete after episode generation (PDPA data minimization); private local playback only (no accidental social sharing).
- **Closest existing thing + how we differ:** Google NotebookLM Audio Overviews (built for PDFs/study notes, two excitable American hosts) and Daylio/audio journals (just raw logs nobody reviews). We build an intimate, 3-minute narrative-closure radio show from your *own emotional week* with a calm local host.
- **Self-score 1–10:** W(9) R(9) C(8) L(9) B(9)

---

## rehearsal-buddy — Practice Call
- **Pitch (1 line):** Rehearse the 2-minute phone call you've been dreading—with your parents, prof, or first counsellor—against a realtime voice AI that coaches you when you freeze.
- **Summary (≤2 lines):** Much of youth anxiety spikes right before one avoided spoken conversation: asking for an assignment extension, telling parents about a bad grade, or calling a helpline/CHAT for the first time. Practice Call runs a realistic, interruptible voice-to-voice roleplay at selectable difficulty and whispers a gentle starter phrase if you freeze for 4 seconds.
- **The one flow (3–5 steps):**
  1. Pick a local scenario card ("Tell Mum I'm dropping a module", "Ask lecturer for deadline extension", "First call to school counsellor / CHAT", "Confront freeloading FYP teammate") and tone slider (Gentle → Realistic).
  2. Hit "Call" — a realtime voice AI answers naturally in character (including authentic Singaporean prof/parent pacing).
  3. Speak your part; if you go silent for 4 seconds or stumble, a gentle side-coach chime whispers one short opening line in your ear ("Try: 'I want to be honest early so I can fix this'").
  4. End with a 15-second audio highlight clip of *your own* clearest sentence plus a copyable "If they say X, I'll say Y" cue card for the real call.
- **Wow moment (what the judge sees in the video):** Live 30-second roleplay: a student nervously starts telling an AI "Asian parent" they're switching poly courses, freezes mid-sentence, gets a tiny whispered coaching cue in real time, recovers smoothly, and hears their own confident playback at the end. (Impossible 3 years ago: full-duplex, low-latency, barge-in voice LLM with prosodic hesitation detection.)
- **Character / cute factor:** Moderate — a friendly little green rotary phone buddy ("Ring-a-Ding") wearing a tiny headset that cheers with confetti when you finish a tough rehearsal.
- **Paper anchor:** Gollwitzer 1999, *Implementation intentions: Strong effects of simple plans*, American Psychologist, https://doi.org/10.1037/0003-066X.54.7.493 — rehearsing concrete spoken "if–then" responses in realistic cues closes the intention–action gap under stress.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Requires full-duplex realtime voice LLMs capable of natural turn-taking, silence/hesitation detection, and culturally specific local roleplay without awkward 5-second delays.
- **Singapore hook:** Directly lowers the #1 real-world help-seeking barrier in Singapore—students report being terrified of "what do I even say when I call a counsellor or tell my parents I'm struggling?"—acting as a literal on-ramp to CHAT, school counsellors, and mindline 1771.
- **Safety note:** Roleplay guardrails prevent the AI from ever generating abusive, shaming, or gaslighting parent/peer dialogue (hard safety prompt ceiling even on "Realistic" mode). If the user rehearses a disclosure of abuse or self-harm, the session pauses gently and offers immediate real human support (**SOS 1767**, **mindline 1771**, **IMH 6389 2222**, CHAT). Zero recording retention unless user opts in to save their 15s confidence clip locally.
- **Closest existing thing + how we differ:** Interview-prep voice bots (Yoodli, Pramp—built for corporate job interviews) and static helpline scripts on websites (nobody practices reading a webpage aloud). We target emotionally loaded youth conversations and help-seeking calls with live hesitation rescue.
- **Self-score 1–10:** W(9) R(10) C(6) L(10) B(8)

---

## voice-jio — Voice Jio
- **Pitch (1 line):** A tiny Telegram bot that pairs two friends in your clique once a week for a 30-second voice note—because hearing a real friend beats texting.
- **Summary (≤2 lines):** Stressed students stop replying to group chats because texting feels draining, yet psychology shows hearing a friend's real voice boosts belonging far more than text with zero extra awkwardness. Voice Jio removes the "weird to call randomly" friction by dropping one playful 30-second voice-note prompt per week inside your existing friend group.
- **The one flow (3–5 steps):**
  1. Add `@VoiceJioBot` to an existing 3–6 person Telegram clique (poly project friends, JC classmates, hall mates); everyone opts in once.
  2. Every Wednesday 8pm, the bot randomly pairs two friends and posts one ultra-low-stakes prompt ("Tell @Aisyah the most chaotic 30 seconds of your week—voice note only, no typing").
  3. Friend A sends a ≤30s voice note; Friend B replies with a ≤30s voice note.
  4. Bot drops a cute celebratory sticker ("Voice battery +10%!") and stays completely silent until next week—no spam, no streaks that punish busy exam weeks.
- **Wow moment (what the judge sees in the video):** Simple, human, deeply relatable video moment: a lonely student staring at 14 unread dry texts on Telegram gets a Voice Jio ping, hears a friend's real laugh in a 20-second voice note, and visibly cracks a genuine smile—followed by the Kumar & Epley (2021) chart showing how hugely people underestimate the warmth of voice vs text.
- **Character / cute factor:** High — a tiny walkie-talkie/kopi-cup mascot ("Jio-Bot") with googly eyes that pops up once a week with Singlish prompts and custom celebratory stickers.
- **Paper anchor:** Kumar & Epley 2021, *It's Surprisingly Nice to Hear You: Misunderstanding the Impact of Communication Media Can Lead to Suboptimal Choices of How to Connect With Others*, Journal of Experimental Psychology: General, https://doi.org/10.1037/xge0000962 — we fix the exact miscalibrated expectation that keeps youths defaulting to text instead of voice.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI — intentionally lightweight, zero-AI Telegram bot (tiny hosting cost, near-zero privacy footprint, ultra-sustainable for schools/CCAs/NYC to scale).
- **Singapore hook:** "Jio" (to invite/hype up a friend) is core Singapore youth culture, and Telegram cliques are where students already live—tackling the post-JC/uni friend-drift loneliness wave without forcing youths onto a "mental health app".
- **Safety note:** Bot does **not** listen to, transcribe, or store any voice notes (Telegram handles audio natively; bot only checks message type = `voice` and duration). Opt-out / "Exam Pause" button prevents social pressure; pinned `/help` command provides direct access to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222** plus a "how to check on a friend who sounds off" 3-line guide.
- **Closest existing thing + how we differ:** Cappuccino (standalone voice-note app—requires convincing friends to download another app, died off) and BeReal (photo-based, performative). Voice Jio lives inside existing Singapore Telegram groups, requires zero downloads, and focuses purely on low-pressure peer voice warmth.
- **Self-score 1–10:** W(6) R(10) C(8) L(1) B(10)

---

## vent-to-lofi — Static to Lo-Fi
- **Pitch (1 line):** Vent for 30 seconds into your mic, watch your words dissolve, and study to a custom lo-fi beat made from your voice's rhythm.
- **Summary (≤2 lines):** Sometimes when you're furious at a freeloading teammate or exhausted by deadlines, you don't want AI advice or a cheerful mascot—you just want to let it out and get back to work. Static to Lo-Fi extracts only the rhythm, energy contour, and pitch warmth of your 30-second rant (discarding the words immediately) and turns it into a calm 15-minute procedural lo-fi track that slows your pulse while you study.
- **The one flow (3–5 steps):**
  1. Tap the glowing cassette button and vent aloud for 15–30 seconds—mutter, sigh, or complain freely.
  2. On screen, your spiky speech waveform visibly dissolves into floating rain particles while on-device DSP extracts only non-reversible musical seeds (tempo, energy, chord warmth) and wipes the raw audio buffer.
  3. Within 2 seconds, a bespoke ambient lo-fi track starts playing—opening with slightly pulsing synth chords that mirror your energy (iso principle), then softening into steady 70 BPM study beats for 15 minutes.
  4. At minute 15, the track fades cleanly to silence as a natural study-block finish.
- **Wow moment (what the judge sees in the video):** The presenter vents angrily for 8 seconds into the browser mic; the harsh jagged red waveform literally morphs on screen into soft blue lo-fi beats and rain ripples as a genuinely vibey, calming lo-fi track plays instantaneously out of their own cadence.
- **Character / cute factor:** Moderate — a tiny sleepy lo-fi cat DJ behind a miniature cassette deck whose headphones bounce gently as your "static" melts into music.
- **Paper anchor:** Murray & Segal 1994, *Emotional processing in vocal and written expression of feelings about traumatic experiences*, J. Traumatic Stress, https://doi.org/10.1007/BF02102784 (vocal venting benefits) + Heiderscheit & Madson 2015, *Use of the Iso Principle as a Central Method in Mood Management*, Music Therapy Perspectives, https://doi.org/10.1093/mtp/miu042 (matching then shifting arousal through music).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** On-device audio feature extraction + lightweight generative/WebAudio procedural music synthesis transforms arbitrary human speech dynamics into pleasant, non-repetitive music in real time with zero cloud storage.
- **Singapore hook:** Fits the massive Singapore "lo-fi girl / study-with-me" mugging culture at libraries, cafés, and HDB desks—giving students who cringe at therapy apps a cool, non-preachy emotional offload valve.
- **Safety note:** Ultimate privacy by architecture: raw speech is never transcribed, saved, or uploaded—only 5 scalar acoustic numbers (tempo, spectral centroid, RMS energy, pause ratio, pitch variance) survive for 15 minutes in local memory. Because it doesn't transcribe speech, it displays a persistent, unobtrusive "Need a real human right now?" button linking directly to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** Lofi Girl YouTube streams (passive, one-size-fits-all) and "scream into the void" websites (just delete your text, no acoustic payoff). We turn vocal venting directly into your personal iso-principle study soundtrack on-device.
- **Self-score 1–10:** W(8) R(9) C(7) L(6) B(9)

---

## My top 2 and why
- **`otter-hum` (Bishan Hum):** Unbeatable cute-mascot + live acoustic wow moment (a voiced Bishan otter pup harmonising with your hum), anchored in Trivedi et al. (2023) HRV humming data with 100% on-device privacy and zero AI-therapist risk.
- **`kind-echo` (Kind Echo):** Universally relatable Singapore student inner critic, instant 30-second voice-in/third-person-voice-out demo backed by Moser & Kross (2017) fMRI/ERP evidence, and unmistakably LLM+TTS-native.
- **Runner-up note:** If the team wants the single loudest "impossible 3 years ago" shock moment, pick **`future-you-call`** (Pataranutaporn 2024 in realtime cloned voice) with strict live-passphrase self-only consent guardrails.
