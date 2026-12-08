# Social & Peer Support — Raw Ideas (10)

## otter-ear — OtterEar
- **Pitch (1 line):** A cute Bishan-otter Telegram coach that turns your awkward "bro don't think so much" draft into a genuinely empathic reply in your own Singlish voice.
- **Summary (≤2 lines):** Youth text friends before counsellors, but friends freeze up or give dismissive advice. Paste what your friend said and your rough draft into OtterEar; it coaches your reply using HAILEY's peer-empathy model and catches crisis cues instantly.
- **The one flow (3–5 steps):**
  1. Your friend texts you something heavy at 1am; you DM `@OtterEarBot` a brief paraphrase (no names needed) plus your draft reply ("aiyah just sleep lah").
  2. OtterEar scores your draft on 3 HAILEY empathy moves—*emotional reaction, validation, gentle question*—and shows an otter holding up a tiny magnifying glass.
  3. It offers 2 natural rewrites matching your tone ("casual bro" or "warm close friend") while letting you edit every word.
  4. You copy and send it yourself in your own chat—your friend hears *you*, never a bot.
- **Wow moment (what the judge sees in the video):** Side-by-side split screen: a student types *"just don't stress bro"* -> OtterEar's otter gently taps the draft and transforms it into *"sian that sounds really heavy leh, no wonder you can't sleep—want to call for 10 mins or just distract?"*—then tests a suicidal disclosure and watches the otter immediately flip to a calm red-amber Crisis Card with a ready-to-send script + SOS 1767 tap-to-call.
- **Character / cute factor:** A round Bishan river otter wearing oversized headphones who nods excitedly when you add a validating sentence and holds a little umbrella on heavy nights.
- **Paper anchor:** Sharma, Lin, Miner, Atkins & Althoff (2023), *Human–AI collaboration enables more empathic conversations in text-based peer-to-peer mental health support*, *Nature Machine Intelligence*, 5, 46–57, https://doi.org/10.1038/s42256-022-00593-2 — directly implements HAILEY's "AI-in-the-loop" just-in-time empathy feedback (which boosted peer-supporter empathy by 19.6% overall and 38.9% for supporters who struggled).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Impossible before LLMs: static empathy templates sound robotic and break trust with friends. Only an LLM can parse messy Singlish/contextual student situations, diagnose *what* is missing in a specific draft, preserve the sender's personal register, and detect subtle crisis euphemisms ("want to disappear after A-levels").
- **Singapore hook:** Singapore youths live on Telegram and default to awkward Singlish minimization ("don't think so much", "bo bian"). OtterEar speaks local youth contexts—A-levels, GPA, BMT book-in, poly FYP—without sounding like an American therapy pamphlet.
- **Safety note:** Privacy by design: OtterEar never joins or reads anyone's chat; it only sees the single anonymized snippet the supporter chooses to paste, and does not store message logs. Crisis safeguard: if self-harm or suicidal intent is detected, OtterEar disables reply-polishing, reminds the supporter they are a friend (not a therapist), and shows a warm bridge script + **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** HAILEY (research prototype on TalkLife) and general ChatGPT. Unlike ChatGPT, OtterEar is a 10-second structured HAILEY coach inside Telegram with tone preservation, anti-minimizing Singlish tuning, and hardcoded Singapore crisis handoffs.
- **Self-score 1–10:** W(9) R(10) C(9) L(10) B(10)

## jio-pigeon — JioPigeon
- **Pitch (1 line):** A weekly postal-pigeon nudge that beats the "they probably forgot about me" fear by pairing one dormant friend with three zero-cringe Singlish openers.
- **Summary (≤2 lines):** People systematically underestimate how much an old friend appreciates a surprise text. JioPigeon holds a tiny opt-in list of 5 people you miss and delivers one low-pressure weekly reach-out card anchored on a shared memory.
- **The one flow (3–5 steps):**
  1. During 30-second setup, you manually add 3–5 friends you've drifted from (e.g., "Ryan — Tekong bunk", "Mei — Sec 4 Bio")—no contact-list scraping.
  2. Every Sunday evening, a pixelated pigeon lands in your Telegram/widget carrying 1 name and asks you to slide *"How much do you think they'll appreciate a text? (1–10)"*.
  3. Pigeon reveals Liu et al.'s "Surprise Gap" bar (showing recipients consistently rate unexpected check-ins far higher than senders predict).
  4. Pigeon generates 3 short, natural openers referencing your 2-word memory tag ("eh saw someone suffering with Bio notes and thought of you lol, how's poly?")—you tap to copy and send yourself.
- **Wow moment (what the judge sees in the video):** The user slides their guess to "3/10 (probably awkward)", Pigeon flaps its wings and animates the research-backed "Surprise Gap" jumping up, then spits out a hilarious, hyper-specific Singlish text that gets an instant warm reply on screen.
- **Character / cute factor:** A plump HDB void-deck pigeon wearing a tiny SingPost-style satchel who does a happy hop when you mark "Sent!".
- **Paper anchor:** Liu, Rim, Min & Min (2022/2023), *The Surprise of Reaching Out: Appreciated More Than We Think*, *Journal of Personality and Social Psychology*, https://doi.org/10.1037/pspi0000402 — operationalizes the core finding across 13 experiments (~5,900+ participants) that senders underestimate recipients' appreciation of brief, surprising check-ins, especially when the surprise is salient.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Impossible before LLMs: generic "Hey, how have you been?" templates feel stiff and kill the reach-out impulse. An LLM turns a 2-word personal tag ("JC PW", "BMT outfield") into casual, culturally fluent, non-awkward openers that actually sound like a Singaporean friend.
- **Singapore hook:** Built around Singapore's exact friendship cliff moments—JC-to-NS, Poly-to-Uni, post-internship, and hall move-out—where close friends silently drift because both sides feel *paiseh* to text first.
- **Safety note:** Zero contact scraping or background message reading; user enters nicknames and tags manually. Includes a "What if they reply that they're really not okay?" quick-button that hands off to gentle listening prompts plus **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**; no diagnosis or clinical claims.
- **Closest existing thing + how we differ:** Personal CRMs like Clay or Fabriq (built for networking professionals, awkward for students). JioPigeon is playful, zero-setup, explicitly debunks the Surprise Gap before you send, and speaks local youth vernacular.
- **Self-score 1–10:** W(8) R(10) C(9) L(8) B(10)

## kaya-cat — KayaCat
- **Pitch (1 line):** A shared kaya-toast cat in your class, CCA, or NS Telegram group that stays toasted only when the squad does a 10-second nightly check-in.
- **Summary (≤2 lines):** Group chats buzz with memes and deadlines while quiet members burn out unnoticed. KayaCat turns your existing Telegram group into a low-friction 9pm ritual where tapping a weather icon feeds a shared pet and quietly pairs struggling friends with opted-in buddies.
- **The one flow (3–5 steps):**
  1. Add `@KayaCatBot` (Telegram Privacy Mode ON—never reads normal chat) to a class, CCA exco, hall floor, or NS bunk group.
  2. At 9pm, KayaCat posts one compact card: *"Toast me for tonight!"* with 4 mood buttons (☀️ Sunny / ⛅ Meh / 🌧️ Rainy / ⛈️ Overwhelmed) plus an optional 5-word "tiny win today" tap.
  3. When 3+ members tap, KayaCat's bread pops out golden-brown with a celebratory animation, and the bot prompts one teammate to react warmly to someone's shared win (active-constructive responding).
  4. If someone taps 🌧️ or ⛈️, KayaCat does *not* publicly spotlight them—it privately DMs 2 opted-in "Kopi Buddies" from the group: *"A squadmate had a heavy day—good time to drop a meme or check in."*
- **Wow moment (what the judge sees in the video):** Inside a real Telegram group chat, 3 students tap buttons -> KayaCat pops out of a toaster wearing a butter pat hat, while on a buddy's phone a gentle private nudge pops up so a quiet friend isn't left alone at 11pm.
- **Character / cute factor:** A chubby loaf cat sandwiched between toasted bread with a melting butter square on its head; it looks soggy if nobody checks in and crispy-happy when the squad shows up.
- **Paper anchor:** Gable, Reis, Impett & Asher (2004), *What Do You Do When Things Go Right? The Intrapersonal and Interpersonal Benefits of Sharing Positive Events*, *Journal of Personality and Social Psychology*, 87(2), 228–245, https://doi.org/10.1037/0022-3514.87.2.228 — implements capitalization (sharing small daily wins) and prompts peers toward active-constructive responses, which boost both individual affect and group closeness.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Lightweight bot first (works without heavy AI); optional LLM layer customizes gentle celebratory prompts for shared wins and detects crisis language in optional text logs.
- **Singapore hook:** Nearly every JC class, poly project group, uni hall floor, CCA exco, and NS section already runs on Telegram—zero new app downloads, wrapped in Singapore's most iconic comfort food.
- **Safety note:** Telegram Privacy Mode strictly enforced (bot only receives explicit button taps and `/win` commands). Opt-in buddy pool prevents burdening unwilling peers; if someone taps ⛈️ twice in 48h or types distress keywords, KayaCat privately sends them **SOS 1767**, **mindline 1771**, **IMH 6389 2222**, and **SAF Counselling Hotline 1800-278-0022** without outing them to the group.
- **Closest existing thing + how we differ:** Finch (solo self-care pet) or Discord check-in bots (clinical/cold). KayaCat is *co-owned* by an existing real-life friend group inside Telegram, combining positive capitalization wins with discreet peer check-in nudges.
- **Self-score 1–10:** W(9) R(10) C(10) L(5) B(9)

## rehearsal-kopi — Rehearsal Kopi
- **Pitch (1 line):** A 90-second voice/text roleplay booth where you practice checking on a defensive or overwhelmed friend before you meet them for real.
- **Summary (≤2 lines):** You notice a CCA mate or bunkmate withdrawing, but fear saying the wrong thing and making them shut down. Rehearsal Kopi lets you rehearse the chat against realistic Singapore student personas while a tiny kopi-uncle coach scores each turn on Mental Health First Aid steps.
- **The one flow (3–5 steps):**
  1. Pick a real scenario (e.g., *"Hall mate hasn't left their room in 3 days"*, *"NS buddy says 'I'm fine lah' but looks wrecked"*, *"Project mate broke down over GPA"*).
  2. Practice a 4-turn text or voice conversation with an LLM roleplaying a guarded, realistic SG peer (not an unrealistically cooperative textbook patient).
  3. After each turn, Uncle Kopi taps his sock-filter and gives 1 crisp tip grounded in MHFA's ALGEE framework (e.g., *"Nice! You asked open-ended instead of jumping straight to fixes"*).
  4. Finish with a pocket "3-Line Cheatsheet" you can glance at before meeting your friend—including a clear boundary script for when to bridge to professional help.
- **Wow moment (what the judge sees in the video):** The student speaks out loud: *"Bro you okay or not? Just study harder lah."* The simulated friend instantly shuts down (*"nvm lah I go first"*); Uncle Kopi pauses the scene like a video-game replay, rewinds 10 seconds, and lets the student try again—watching the friend actually open up.
- **Character / cute factor:** A cheerful cartoon Kopitiam Uncle mascot pouring teh tarik whose cup overflows with stars when you listen without judging.
- **Paper anchor:** Morgan, Ross & Reavley (2018), *Systematic review and meta-analysis of Mental Health First Aid training: Effects on knowledge, stigma, and helping behaviour*, *PLOS ONE*, https://doi.org/10.1371/journal.pone.0197102 — translates evidence-based MHFA helping principles (18 trials, 5,936 participants showing improved confidence and helping behaviour) into 90-second just-in-time micro-rehearsals rather than a 12-hour workshop.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Impossible before LLMs: branching decision trees fail the moment a user phrases something naturally. Only an LLM can roleplay realistic, guarded Singlish resistance dynamically AND evaluate the user's free-form response against MHFA listening criteria in real time.
- **Singapore hook:** Full-day MHFA courses cost time and money students don't have, yet peer leaders, hall OGLs, CCA captains, and NS commanders face real conversations at 11pm over supper. Rehearsal Kopi makes MHFA rehearsal instant and culturally local.
- **Safety note:** Zero real third-party chat data required (user chooses generic scenarios). Strictly framed as peer-listening practice, never clinical training or diagnosis; every scenario includes a dedicated "Crisis Escalation" drill practicing how to stay calm and call **SOS 1767**, **mindline 1771**, **IMH 6389 2222**, or **SAF Counselling 1800-278-0022** together.
- **Closest existing thing + how we differ:** Static MHFA courses or generic AI roleplay apps. Rehearsal Kopi is built specifically for 90-second pre-conversation practice with a "rewind & retry" mechanic tuned to Singapore student speech.
- **Self-score 1–10:** W(9) R(9) C(8) L(10) B(9)

## chope-a-seat — Chope-a-Seat
- **Pitch (1 line):** Reversible Singapore tissue packets for campus canteens: flip green to chope solo, flip yellow to signal "okay to sit and chit-chat or mug quietly together."
- **Summary (≤2 lines):** Eating or studying alone on a crowded campus is the loneliest everyday moment for ITE, poly, and uni students—yet everyone feels too awkward to ask to share a table. Chope-a-Seat hacks Singapore's existing tissue-chope culture into an effortless, non-tech opt-in beacon for casual weak-tie connection.
- **The one flow (3–5 steps):**
  1. Student unions, hall welfare committees, and poly/ITE clubs slip free Chope-a-Seat tissue packs into exam welfare packs and canteen dispensers.
  2. Sitting at a canteen, library, or food court, you place the pack on the table: **Cool Mint side** (*"Chope'd — recharging solo today"*) or **Warm Kaya side** (*"Seat open — join for kopi or silent mugging!"*).
  3. Another student spots the yellow Kaya side, sits down without awkwardness, and sees 3 zero-cringe starter prompts printed on the pack (*"What's one mod killing you right now?"*, *"Best stall here?"*).
  4. When either person wants to wrap up, flipping back to mint or packing up ends it cleanly with zero social friction.
- **Wow moment (what the judge sees in the video):** Live footage in a real NUS/Poly canteen: a student eats alone staring at their phone, flips a bright yellow kaya-toast tissue packet face-up—and 20 seconds later a classmate slides into the opposite seat laughing, pointing at the prompt printed on the pack.
- **Character / cute factor:** Two twin mascots on opposite sides of the tissue pack—a sleepy iced-milo packet with headphones ("Solo Mode") on the mint side, and a smiling kaya toast waving a kopi cup ("Open Seat") on the yellow side.
- **Paper anchor:** Sandstrom & Dunn (2014), *Social Interactions and Well-Being: The Surprising Power of Weak Ties*, *Personality and Social Psychology Bulletin*, 40(7), 910–922, https://doi.org/10.1177/0146167214529799 — showed that students experience significantly greater daily happiness and sense of belonging on days they interact with more classmates and casual weak ties.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI — deliberately non-tech, zero battery, zero privacy risk, and piggybacks on a physical object Singapore students already carry in their bags every day.
- **Singapore hook:** Unmistakably Singaporean: repurposes the iconic *chope*-with-tissue-packet habit into an anti-loneliness social norm across ITE colleges, poly food courts, JC canteens, and uni halls.
- **Safety note:** Explicit consent norm printed on the wrapper ("Flip back to mint anytime—respect solo recharge") to prevent unwanted approaches. Inside the resealable flap (visible only to the owner when pulling a tissue) sits a quiet crisis card with **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** "Chatty Cafe" tables in the UK (fixed signage people feel stigmatized sitting at). Chope-a-Seat is portable, reversible, normal-looking, and woven into existing exam welfare packs so nobody feels labelled "lonely."
- **Self-score 1–10:** W(9) R(10) C(10) L(1) B(10)

## secret-kueh — Secret Kueh
- **Pitch (1 line):** An LLM-guarded anonymous kindness drop-box for class, CCA, and hall Telegram groups that delivers Friday kueh-card shoutouts—with sarcasm, bullying, and distress filtered out before posting.
- **Summary (≤2 lines):** Students rarely tell teammates how much small favours meant to them, while existing anonymous apps (NGL, Sarahah) implode into cyberbullying. Secret Kueh lets peers send specific anonymous shoutouts as cute kueh cards, using an LLM bouncer to block snark and gently upgrade vague praise into heartfelt notes.
- **The one flow (3–5 steps):**
  1. A CCA exco, JC class, project group, or hall floor opens a 5-day "Kueh Box" via `@SecretKuehBot` during hell week or finals.
  2. Any member privately DMs the bot a quick shoutout for a teammate (e.g., *"thanks Wei Ming for helping with my slides"*).
  3. The LLM bouncer checks for veiled sarcasm, backhanded insults, or personal distress, then optionally prompts: *"Add 1 tiny detail so it hits home!"* -> *"Thanks for staying up till 2am fixing my messy Figma slides without complaining."*
  4. Every Friday at 6pm, the bot drops illustrated collectible Kueh Cards into the group (Ang Ku Kueh, Ondeh-Ondeh, Kueh Lapis), turning silent appreciation into a joyful shared ritual.
- **Wow moment (what the judge sees in the video):** Demo tests two inputs live: a sneaky passive-aggressive message (*"wow thanks for finally showing up lol"*) gets gently bounced by a stern Kueh Lapis bouncer (*"Nice try—keep the Kueh Box warm!"*), while a genuine shoutout blooms into an illustrated Ondeh-Ondeh card dropping into the class chat.
- **Character / cute factor:** A team of smiling Peranakan kueh mascots—Ondeh-Ondeh ("Bursting with gratitude"), Ang Ku Kueh ("Steady carry"), and a tiny sunglasses-wearing Kueh Lapis ("Vibe Bouncer").
- **Paper anchor:** Kumar & Epley (2022/2023), *A Little Good Goes an Unexpectedly Long Way: Underestimating the Positive Impact of Kindness on Recipients*, *Journal of Experimental Psychology: General*, 152(1), 236–252, https://doi.org/10.1037/xge0001271 — showed that people systematically underestimate how warmly small acts of kindness and appreciation affect recipients, holding back prosocial gestures.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Impossible before LLMs: keyword filters fail completely against Gen-Z sarcasm, Singlish mockery, and coded bullying—which is why past anonymous compliment apps turned toxic. An LLM detects veiled snark in context, refuses cruel messages, and coaches vague one-liners into specific gratitude.
- **Singapore hook:** Tailored to Singapore's mugging culture—SYF/IVP season, poly FYP crunch, hall RAG/orientation committees, and NS field-camp debriefs—where appreciation is felt deeply but rarely spoken aloud.
- **Safety note:** Privacy: bot runs with Privacy Mode ON and never reads group chats; sender identity is hidden from peers, while rate-limits and a 1-tap "Hide/Report Card" button protect recipients. Crisis safeguard: if someone writes a distressed or self-harming note into the box, it is *never* broadcast to the group—the bot replies privately with warmth and **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** NGL, Tellonym, and school confession pages (notorious for cyberbullying). Secret Kueh is closed-group only, strictly positive-appreciation scoped, and uses an LLM sarcasm/safety bouncer before anything is delivered.
- **Self-score 1–10:** W(9) R(9) C(10) L(9) B(9)

## quiet-beacon — Quiet Beacon
- **Pitch (1 line):** A 1-tap "send memes, don't ask why" lantern widget that lets you signal your 3–5 closest friends *exactly* how to support you without having to explain yourself.
- **Summary (≤2 lines):** When you're overwhelmed, typing out *why* feels exhausting, so you say nothing—and when friends guess wrong (giving lectures when you wanted distraction), it feels worse. Quiet Beacon lets you light one of three tiny lanterns for your inner circle with zero explanation required.
- **The one flow (3–5 steps):**
  1. You invite 3–5 trusted friends into your private "Lantern Circle" via a one-time Telegram/web link.
  2. On a rough night, you tap one of 3 icons on your phone widget or Telegram mini-app: 🧋 **Distract me** (*"Send memes / random TikToks, don't ask why"*), 🎧 **Silent company** (*"Sit on muted call / study beside me"*), or 🗣️ **Need a 10-min vent** (*"Just listen, no fixing"*).
  3. Your circle sees your capybara holding that exact lantern—along with the exact instruction so nobody freezes up wondering what to say.
  4. Friends tap *"On it!"* (so you aren't flooded or ignored) and follow through in your normal chat.
- **Wow moment (what the judge sees in the video):** A stressed student lying in bed taps one glowing boba lantern -> instantly, their best friend's phone lights up with a sleepy capybara holding a bubble tea and the banner *"Aisha lit the Distract Lantern — send 1 stupid meme, zero questions needed"* -> a hilarious cat meme arrives 10 seconds later and Aisha smiles.
- **Character / cute factor:** A chill, sleepy capybara floating in a kopi mug holding color-coded paper lanterns (boba amber, lo-fi lavender, warm coral).
- **Paper anchor:** Coan & Sbarra (2015), *Social Baseline Theory: The Social Regulation of Risk and Effort*, *Current Opinion in Psychology*, 1, 87–91, https://doi.org/10.1016/j.copsyc.2014.12.021 — shows the brain literally reduces perceived threat and cognitive load when trusted social partners share the burden, even through quiet presence rather than active problem-solving.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Minimal/optional AI — core flow is intentionally 1-tap zero-text so it works when you have zero mental energy; optional lightweight LLM suggests 3 tailored care ideas for the friend if they tap *"Give me a quick idea"*.
- **Singapore hook:** Directly attacks Singapore youth's *"paiseh to trauma-dump"* barrier during exam season, internship burnout, and Sunday-night NS book-in blues—where you want company without turning it into a heavy drama.
- **Safety note:** Invite-only circle of 3–5 mutually accepted friends; zero location tracking and zero chat reading. Includes a subtle 4th option ("Need real help tonight") that bypasses peer burden and links straight to **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**; reminds friends not to act as therapists if a beacon stays lit repeatedly.
- **Closest existing thing + how we differ:** How We Feel (broadcasts mood labels to friends without telling them *what to do*) and Locket (photo sharing). Quiet Beacon broadcasts an actionable *care preference* ("memes only / silent call / vent"), eliminating the friend's guesswork.
- **Self-score 1–10:** W(8) R(10) C(9) L(3) B(10)

## mugger-bonfire — Mugger's Bonfire
- **Pitch (1 line):** A shared 25-minute silent study campfire where friends mug together without cameras—and end every sprint with a 30-second "toss one worry ember" ritual.
- **Summary (≤2 lines):** Solo late-night mugging spirals into isolation and doomscrolling, while Zoom study calls feel awkward and performative. Mugger's Bonfire gathers 2–6 friends as cute pixel avatars around one shared fire that only stays bright while everyone focuses, closing with a brief collective exhale.
- **The one flow (3–5 steps):**
  1. Drop a 1-click Bonfire link into your study group, hall floor, or JC clique chat; 2–6 friends join as tiny animated avatars (chick, otter, shiba) around a crackling fire—no mic, no webcam.
  2. Everyone sets a 1-line sprint goal ("finish tutorial Q3") and mugs quietly for 25 minutes while gentle rain + campfire audio plays.
  3. When the bell chimes, the fire dims into a 30-second **Closing Ritual**: each friend types one 5-word "worry ember" to toss into the flames (*"still clueless on recursion"*) where it visually sparks and fades.
  4. Everyone taps 1 marshmallow cheer onto a friend's avatar before heading to sleep or starting the next sprint.
- **Wow moment (what the judge sees in the video):** Four avatars sit quietly around a glowing campfire during a 1am finals sprint; when the timer hits 00:00, four little glowing worry-notes float out of their hands into the flames and burst into warm fireflies as marshmallow cheers pop over each head.
- **Character / cute factor:** Chubby pixel-art animals roasting tiny marshmallows on sticks around a crackling kampong campfire; if you open a distracting tab, your avatar comically nods off until you come back.
- **Paper anchor:** Hobson, Schroeder, Risen, Xygalatas & Inzlicht (2018), *The Psychology of Rituals: An Integrative Review and Process-Based Framework*, *Personality and Social Psychology Review*, 22(3), 260–284, https://doi.org/10.1177/1088868317734944 — implements the three core regulatory functions of short, repeatable group rituals: emotion regulation (the worry-ember exhale), goal regulation (the 25-min sprint), and social connection (the shared closing cheer).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not strictly AI-dependent (lightweight multiplayer web/Telegram mini-app); optional on-device/LLM safety check catches crisis words in worry-embers so they aren't ignored as ordinary study stress.
- **Singapore hook:** Built for Singapore's late-night mugging culture (Utown, NLB study tables, JC prelims, poly exam weeks) when friends are physically scattered at home across the island at 1am.
- **Safety note:** No camera, no microphone, no persistent logging of worry-embers (auto-cleared when the campfire closes). If an ember contains crisis/self-harm keywords, only the author sees a gentle private pause overlay with **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**; not a clinical tool.
- **Closest existing thing + how we differ:** Forest (solo tree timer, no emotional decompression) and StudyStream (cameras-on with strangers). Mugger's Bonfire is zero-camera, real-friends-only, and pairs Pomodoro focus with a structured 30-second emotional unloading ritual.
- **Self-score 1–10:** W(8) R(9) C(10) L(3) B(9)

## project-pulse — Project Pulse
- **Pitch (1 line):** A 60-second pre-meeting check-in duck that turns unspoken poly/uni project-group burnout and resentment into one blame-free team weather report.
- **Summary (≤2 lines):** Group projects are one of Singapore students' biggest hidden anxiety triggers, because teammates hide overload until they ghost or explode. Before a weekly meeting, each member privately logs their real bandwidth and one friction point; an LLM duck synthesizes a neutral, constructive gameplan without exposing who said what.
- **The one flow (3–5 steps):**
  1. 5 minutes before a project meeting, the team taps a `/pulse` link in their Telegram project chat.
  2. Each member privately picks a battery level (🪫 20% to 🔋 100%) and types 1 honest sentence (e.g., *"I have 2 quizzes tomorrow and feel stuck on the backend, paiseh to ask"*).
  3. Once all members submit, an LLM mediator deletes the raw identities and synthesizes one calm **Team Weather Report** read by a rubber duck: *"Average energy: 55% (heavy week!). One teammate is blocked on backend—suggestion: swap slide formatting with backend pairing for 48h."*
  4. The team starts the meeting solving workload together instead of stewing in silent resentment.
- **Wow moment (what the judge sees in the video):** Three raw, messy, stressed private inputs (*"I'm drowning in FYP"*, *"Nobody replied my slides"*, *"Scared to say I don't know React"*) visibly swirl into a cute hard-hat duck and come out as a shockingly kind, actionable 3-bullet agenda that makes all three groupmates visibly exhale.
- **Character / cute factor:** A calm yellow rubber duck wearing a tiny safety helmet and holding a clipboard ("Chief Vibe Officer") who mediates group drama without ever taking sides.
- **Paper anchor:** Edmondson (1999), *Psychological Safety and Learning Behavior in Work Teams*, *Administrative Science Quarterly*, 44(2), 350–383, https://doi.org/10.2307/2666999 — operationalizes team psychological safety by lowering the interpersonal risk of admitting overload, confusion, or mistakes before deadlines fail.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Impossible before LLMs: raw anonymous polls either expose who complained (via writing style) or turn into venting walls. Only an LLM can strip identifying phrasing, neutralize blame, spot complementary bandwidth across 4–6 free-text entries, and propose a concrete redistribution plan.
- **Singapore hook:** Every ITE, poly, JC (PW), and uni student in Singapore has trauma from group projects and passive-aggressive Telegram silence; turning project meetings into peer support hits a universal weekly pain point.
- **Safety note:** Privacy: raw submissions are purged immediately after synthesis; requires at least 3 respondents before outputting so individuals cannot be deanonymized. Safety: LLM strips personal attacks/naming-and-shaming; if a member discloses severe distress or crisis in their private box, it is excluded from the group summary and privately triggers **SOS 1767**, **mindline 1771**, and **IMH 6389 2222**.
- **Closest existing thing + how we differ:** Team retro tools like EasyRetro or Slack polls (built for corporate Agile teams; raw sticky notes expose blame). Project Pulse is 60 seconds inside a student Telegram chat and uses LLM de-escalation to protect psychological safety.
- **Self-score 1–10:** W(9) R(10) C(8) L(10) B(9)

## kampong-jar — Kampong Jar
- **Pitch (1 line):** A retro Khong Guan biscuit tin for NS bunks, hall floors, and CCA rooms that hosts a 3-minute Sunday ritual of anonymous stressors and teammate shoutouts.
- **Summary (≤2 lines):** In high-pressure living groups—NS sections, uni halls, boarding schools—everyone hides stress to look tough, assuming they're the only one struggling. Kampong Jar is a zero-tech physical ritual tin where members drop one anonymous Blue stressor and one Yellow shoutout each week, read aloud in a quick circle to turn private dread into shared support.
- **The one flow (3–5 steps):**
  1. A hall RA, CCA captain, or NS section commander places a mini Khong Guan-style tin in the pantry/bunk with pre-cut Blue (*"One thing heavy this week"*) and Yellow (*"One small win or shoutout"*) slips.
  2. Every Sunday night (book-in / pre-Monday blues), everyone drops 1 Blue and 1 Yellow slip inside—identical pens so handwriting blends in.
  3. In a 3-minute circle, the group draws 3 Yellows (instant warmth/laughter) and 1 Blue aloud, then offers 1 tiny practical offer (*"whoever's stressing over IPPT/CS2040, let's train/mug together Tue 8pm"*) without guessing who wrote it.
  4. Nobody has to raise their hand to admit they're struggling, yet everyone hears *"oh, I'm not the only one."*
- **Wow moment (what the judge sees in the video):** Real-life clip of a retro red biscuit tin passed around a hall pantry / bunk circle: laughter erupts over a Yellow shoutout (*"thanks for sharing maggi at 2am"*), followed by a quiet, grounding moment when a Blue slip (*"honestly terrified of failing this sem"*) makes three people immediately say *"eh same, let's mug tomorrow."*
- **Character / cute factor:** Styled after Singapore's nostalgic red-and-yellow Khong Guan biscuit tin with a cheerful illustration of little iced-gem biscuits holding hands ("Sweet & Salty, All Inside").
- **Paper anchor:** Rimé (2009), *Emotion Elicits the Social Sharing of Emotion: Theory and Empirical Review*, *Emotion Review*, 1(1), 60–85, https://doi.org/10.1177/1754073908097189 — applies evidence that structured, supportive social sharing of emotional experiences strengthens interpersonal bonding, validates distress, and builds collective resilience.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI — works inside NS camps (green-zone/red-zone phone restrictions), camp retreats, and screen-fatigued hall lounges where apps fail.
- **Singapore hook:** Built around Sunday-night NS book-in blues, hall pantry culture, and Singapore's iconic biscuit-tin nostalgia—and works even in phone-restricted SAF bunk environments.
- **Safety note:** Facilitator card glued inside the lid sets 3 strict rules: never guess who wrote a Blue slip, no mocking, and if any slip signals self-harm or acute crisis, pause the game and follow the escalation card (**SOS 1767**, **mindline 1771**, **IMH 6389 2222**, **SAF Counselling Hotline 1800-278-0022**, plus hall RA / unit paracounsellor).
- **Closest existing thing + how we differ:** Generic icebreaker card decks (used once at orientation, then forgotten) or anonymous online walls (prone to trolling). Kampong Jar is a weekly 3-minute physical ritual anchored to Sunday blues with balanced warmth (3 Yellows : 1 Blue) and built-in crisis cards.
- **Self-score 1–10:** W(8) R(9) C(9) L(1) B(10)

## My top 2 and why
1. **OtterEar (`otter-ear`)**: Universally relatable ("I don't know what to say"), genuinely impossible before LLMs, live Telegram demo with an adorable Bishan otter, and directly anchored in Sharma et al. (2023) HAILEY with ironclad privacy + Singapore crisis handoffs.
2. **Chope-a-Seat (`chope-a-seat`)**: Unmistakably Singaporean non-tech hack of tissue-chope culture backed by Sandstrom & Dunn (2014) weak-tie research—instantly visual in a pitch video and pilotable on campus in days.
Together they bookend the strongest winning lanes—high-craft LLM-native peer coaching (`otter-ear`) vs. unforgettable physical Singapore campus ritual (`chope-a-seat`), with `kaya-cat` as the cutest group-bot backup.
