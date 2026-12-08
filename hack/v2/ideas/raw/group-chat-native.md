# Group-Chat-Native Ideas (v2 Ideation)

Angle: **Where youths already are — the group chat** (class, CCA, project, hall, and NS-section Telegram/WhatsApp groups, Instagram Close Friends, and Discord). All ideas below are user-initiated, store zero sensitive mental-health disclosures in chat clouds, never passively scrape group chats, and never expose a named peer's mental-health status.

---

## tag-in-otter — Tag-In Otter
- **Pitch (1 line):** Drop a zero-drama "call a sub" otter card into your Telegram or WhatsApp group chat when your tank is low—one friend taps to silently claim the call, ending both stigma and bystander freeze.
- **Summary (≤2 lines):** Asking "I'm not ok, can someone call?" in a group chat feels like pulling a fire alarm, while 15 friends freeze assuming someone closer will reply. Tag-In Otter turns asking for backup into a 1-tap sports/NS substitution card where the first friend who taps claims a private 1-to-1 call and flips the group card to "Squad Covered."
- **The one flow (3–5 steps):**
  1. When overwhelmed, you open `@taginotter` inline in Telegram (or tap a 1-tap PWA share card into WhatsApp) and pick one of four plain-code cards—no free-text worry entered (e.g. *"5-min distraction call, don't ask why"* / *"Sit on call while I eat or pack"* / *"Low battery—open to quiet kopi"*).
  2. The animated otter drops a glowing substitution board into your group chat with one button: **"I got you 🦦"**.
  3. The first friend who taps silently claims the pass; the group card flips in-place to **"Otter Tagged In — Covered ✅"** (no public naming of who claimed, no 15-person "omg what happened?!" pile-on).
  4. The claimer gets an instant private deep-link to call/DM the requester plus one optional on-device 1-line banter opener (e.g. *"eh bro hear your playlist trash, send link"*) so picking up never feels awkward.
  5. If nobody claims within 10 minutes, the card privately prompts the requester with a gentle "want to nudge one specific friend or tap mindline 1771?" option and auto-expires after 6 hours.
- **Wow moment (what the judge sees in the video):** Inside a chaotic NS/CCA Telegram chat, a user drops an otter holding up a neon football substitution board ("SUB IN: 5-min distraction call"). One buddy taps → the otter high-fives across the card, flips the group banner to "COVERED 🦦", and pops a 1-tap voice-call button with a zero-cringe opener on the buddy's phone.
- **Character / cute factor:** A round Bishan otter in a tiny referee whistle and sweatband holding a glowing pitch-side substitution board; does a relieved thumbs-up tumble when a squadmate tags in.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Turns silent bystander reading into a 1-tap call claim with a low-awkwardness opener.
  - (2) **Inclusive spaces:** Makes low-energy nights a normal team handoff inside everyday group chats.
  - (3) **Help-seeking as strength:** Reframes "I need backup" as smart team discipline (calling a sub), not weakness.
- **Barrier attacked:** **Stigma** (asking for help feels dramatic/weak), **social norms / bystander diffusion** (everyone waits for someone closer to reply), and **uncertainty** (claimer gets a 1-line opener so they know how to start the call).
- **Everyday touchpoint:** Daily/weekly inside existing Telegram & WhatsApp clique, CCA, hall, and NS-section group chats—especially Sunday nights, exam weeks, and post-shift evenings.
- **Behaviour we'd measure:** Claim rate and median time-to-claim for Tag-In cards in a 4-week CCA/hall pilot; number of actual 1-to-1 peer calls/DMs initiated; pre/post General Help-Seeking Questionnaire (GHSQ) informal help-seeking subscale.
- **Paper anchor:** Gulliver, Griffiths, & Christensen (2010), *Perceived barriers and facilitators to mental health help-seeking in young people*, BMC Psychiatry 10:113, https://doi.org/10.1186/1471-244X-10-113 (targets self-reliance and embarrassment barriers); Chua & Lee (2024), *Young adults, mental health, and help-seeking: what difficulties do they face? A Singapore-based study*, https://doi.org/10.1080/29949769.2024.2442577; Darley & Latané (1968) bystander diffusion of responsibility (UNVERIFIED) — single-claim lock directly resolves diffusion in group chats.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Core substitution mechanic is lightweight non-AI (reliability first!); an optional tiny on-device LLM generates a fresh, non-cringe 1-line call opener matched to the selected card type (e.g. distraction vs quiet company) without ever touching a cloud server.
- **Singapore hook:** Built around Singapore's real team culture—NS buddy system, poly/uni CCA squads, hall blocks, and Telegram inline cards—using familiar Singlish/sports "sub in" framing instead of clinical therapy-speak.
- **Safety note:** **Zero-leak privacy architecture:** inline-only / client-side link card (bot is NEVER added as a group member and cannot read chat messages); ZERO free-text worries entered or stored in Telegram/WhatsApp cloud—only a 4-enum code and an ephemeral 6-hour claim token that auto-wipes. Not for acute emergencies: card footer and un-claimed fallback route directly to **995** (immediate danger), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, **mindline 1771** (24/7, WhatsApp +65 6669 1771), and **SAF Counselling Centre 1800-278-0022** (24h for NSFs). No diagnosis or clinical claims.
- **Closest existing thing + how we differ:** Closest to v1's standalone `quiet-beacon` widget and `sub-in-bench`. Differs by living directly inside the group chat youth already open 50×/day, solving the group bystander freeze with a single-claim lock, and eliminating cloud worry storage entirely.
- **Self-score 1–10:** PS 9 · W 9 · R 10 · C 9 · L 4 · B 9

---

## puff-check — Guess-the-Chat Puffer
- **Pitch (1 line):** A 90-second group-chat mini-game that exposes how badly your squad underestimates each other's willingness to pick up a "not ok" call—then pins the proof as your chat's rule.
- **Summary (≤2 lines):** Youths stay silent because of pluralistic ignorance: everyone would pick up for a friend, yet believes they'd be a burden if they asked. Puff-Check runs an anonymous 2-question vote inside your real class/CCA/NS chat, inflates to reveal the gap ("You guessed 38% → 92% of THIS chat would pick up"), and pops into a pinned Group Rule sticker.
- **The one flow (3–5 steps):**
  1. A class rep, CCA EXCO, or friend drops a stateless **Puff-Check** link into the Telegram/WhatsApp group chat during Week 1, pre-exams, or Sunday book-in.
  2. Each member anonymously answers 2 sliders in 20 seconds: (a) *"What % of THIS chat would take a 5-min call if you said you weren't ok?"* and (b) *"Honestly, if someone here texted you that, would YOU pick up or reply?"*
  3. Once at least 6 members vote (k-anonymity floor), the pufferfish **inflates dramatically** showing the gap: *"Group guess: 38% — Reality in this chat: 92% would pick up for you."*
  4. The pufferfish pops into a cute shareable **"Official Chat Receipt"** sticker pinned in the chat (*"92% of us would pick up. No need to paiseh."*).
  5. Optional 10-second closer: members tap a badge for *how* they prefer to show up (`Call twice`, `Voice note`, `Supper jio`, `Sit on Discord`) to generate a local group contact card.
- **Wow moment (what the judge sees in the video):** A pufferfish inside a live class chat swells bigger and bigger as the "Guessed 38%" bar gets blown past by the real "92% of THIS chat said YES"—then pops in confetti into a crisp pinned Telegram sticker that rewrites the group's unspoken rule in 90 seconds.
- **Character / cute factor:** A wide-eyed, blushy round pufferfish holding a megaphone; looks bashfully tiny at "38%", puffs up comically huge at "92%", and bursts into happy confetti stars when pinning the group rule.
- **PS outcomes hit:**
  - (2) **Inclusive spaces:** Replaces unspoken silence with peer-authored proof that support is welcomed in this exact group.
  - (3) **Help-seeking as strength:** Directly dismantles the "I'd be a burden / they'll judge me" myth using the group's own real votes.
  - (1) **Concrete respectful action:** Ends with each peer declaring a concrete, low-friction way friends can actually reach them.
- **Barrier attacked:** **Social norms / pluralistic ignorance** (correcting misperceived peer norms locally rather than via generic national posters) and **stigma** (making support the visible majority norm).
- **Everyday touchpoint:** Class, CCA, poly project, hall-level, and NS-section Telegram/WhatsApp groups—run once per term/exam season, with the pinned sticker staying visible at the top of the chat every day.
- **Behaviour we'd measure:** Pre/post shift in perceived peer willingness to help (0–100% slider), pre/post GHSQ help-seeking intention score, and self-reported peer reach-outs over the following 30 days vs a control class given a standard info graphic.
- **Paper anchor:** Liu et al. (2023), *The surprise of reaching out: Appreciated more than we think*, JPSP 124:754–771, https://doi.org/10.1037/pspi0000402 (people systematically underestimate social receptivity); NCSS (2026) insights summary, https://www.ncss.gov.sg/programmes/user-centric-services/insights-to-impact/ (social-circle encouragement influences young adults' help-seeking); Prentice & Miller (1993) pluralistic ignorance & social-norms correction (UNVERIFIED).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI—intentionally pure, deterministic, auditable math so every judge trusts the numbers and zero user text ever leaves the room. (An optional prompt library swaps scenarios for ITE/Poly/JC/NS contexts.)
- **Singapore hook:** Built for Singapore's real anti-paiseh culture—generic MOE/NCSS posters say "it's okay to ask for help", which youths tune out; seeing *your actual 18 classmates or bunkmates* vote 92% hits completely differently.
- **Safety note:** **Zero-leak privacy architecture:** stateless ephemeral web room (zero bot in the group chat, zero message-reading access); enforces strict k≥6 anonymity before revealing percentages; collects only two numeric/boolean votes—no free-text worries, no names, no individual vote lookup; auto-deletes in 24 hours. Pinned sticker footer includes **mindline 1771** (24/7) and **SOS 1767** / **WhatsApp 9151 1767**, plus **995** for emergencies. No clinical claims.
- **Closest existing thing + how we differ:** Closest to Kahoot/Mentimeter icebreakers or campus social-norms campaigns. Differs by running natively in 90 seconds inside the youth's *own* Telegram/WhatsApp group chat, computing their own squad's real gap, and leaving a persistent pinned norm artifact.
- **Self-score 1–10:** PS 10 · W 9 · R 10 · C 9 · L 1 · B 10

---

## tapback-cicak — Tapback Cicak
- **Pitch (1 line):** A tiny IG Close Friends sticker and zero-screenshot keyboard gecko that turns "Seen by 32, 0 replies" on 2am heavy stories into one warm, zero-awkwardness check-in.
- **Summary (≤2 lines):** Youths routinely soft-launch distress on Instagram Close Friends or WhatsApp Status, and friends swipe past out of fear of saying the wrong thing—especially if they aren't BFFs. Tapback Cicak pairs an opt-in story permission sticker (*"No need to fix—drop a 🦎"*) with an on-device reply coach that never sees or stores the friend's story.
- **The one flow (3–5 steps):**
  1. **Poster side (optional):** When posting a rough-day Close Friends story, the student pastes a free transparent Cicak sticker: *"Heavy day—no need to fix, drop a 🦎 if you're awake."*
  2. **Viewer side:** A classmate or CCA friend sees a heavy story, feels the classic 2-second freeze before swiping away, and taps the tiny gecko on their keyboard strip right inside Instagram/WhatsApp.
  3. **Zero-leak input:** The viewer NEVER screenshots or pastes the friend's story; they tap just two local chips—vibe (`cryptic 2am story` / `burnout rant`) and closeness (`clique` / `CCA friend` / `haven't talked in months`).
  4. **Micro-coaching:** The gecko gives one tailored behavioural move (e.g. *"Don't interrogate—validate and remove reply pressure"* + Liu 2023 nudge that check-ins from less-close friends are *most* appreciated) and softly squeaks if your draft contains a minimiser like *"don't think so much"*, without ever ghostwriting the message.
  5. You send your own 1-line check-in right inside IG/WhatsApp DM; the poster shifts from "Seen by 32" silence to real human presence.
- **Wow moment (what the judge sees in the video):** Split-screen of a 2am black-screen IG Close Friends story ("Seen by 19"). A semi-distant poly classmate pauses, taps the tiny neon gecko on the reply bar → gecko nudges *"Remove reply pressure; they'll appreciate it more than you guess"* and highlights *"just sleep lah"* in their draft → they swap it to *"hey saw this, no need to reply—here if you want company"* and the poster's face visibly softens.
- **Character / cute factor:** A translucent, glowing HDB wall gecko (`Cicak`) with big curious eyes that clings to the corner of the keyboard bar, waves a tiny tail when you take reply-pressure off your draft, and curls into a calm green badge on Close Friends stories.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Converts passive Close Friends viewers into active, non-minimising supporters in 10 seconds.
  - (2) **Inclusive spaces:** Normalises checking in across weaker ties (classmates, CCA acquaintances), not just inner-circle BFFs.
  - (3) **Help-seeking as strength:** The opt-in permission sticker replaces shameful "vaguebooking" with an honest, low-drama bid for presence.
- **Barrier attacked:** **Uncertainty** ("what do I even say? am I close enough?") and **social norms** (the default norm of silently tapping through heavy Close Friends stories).
- **Everyday touchpoint:** Nightly Instagram Close Friends Stories and WhatsApp Status—the #1 place SG 16–25 youths quietly signal they aren't okay.
- **Behaviour we'd measure:** Reply rate to Close Friends check-in prompts; blinded empathy rating of peer replies (using EPITOME empathy dimensions, Sharma et al. 2020, UNVERIFIED here / built into HAILEY 2023); self-reported confidence to check on a non-close peer.
- **Paper anchor:** Liu et al. (2023), *The surprise of reaching out: Appreciated more than we think*, JPSP 124:754–771, https://doi.org/10.1037/pspi0000402 (underestimation of appreciation is *largest* for socially distant/surprising reach-outs); Sharma et al. (2023) HAILEY, *Nature Machine Intelligence* 5:46–57, https://doi.org/10.1038/s42256-022-00593-2 (human-AI coaching increased conversational empathy +19.6% overall, +38.9% for those struggling to support).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** On-device small LLM (or stateless PII-stripped call on *only* the helper's own draft) spots Singlish minimising phrases ("don't think so much", "at least you...") and tailors one concise move to closeness level—impossible with rigid keyword rules.
- **Singapore hook:** Every SG student knows the 2am IG Close Friends black-screen story and the universal HDB *cicak* keeping silent watch on the bedroom wall at night.
- **Safety note:** **Zero-leak privacy architecture:** zero IG API access, zero screenshots, zero friend messages ever uploaded or stored; sticker is a plain static PNG; helper's own draft is checked locally on-device with zero retention. Includes a persistent ⚠ chip ("Worried they might hurt themselves?") that triggers a calm direct-ask script + **995** (emergency), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, and **mindline 1771** (24/7). Never replaces human support or diagnoses risk.
- **Closest existing thing + how we differ:** Closest to v1's Hi-Lite PWA (which coaches DM replies after leaving WhatsApp). Differs by targeting the **IG Close Friends bystander-swipe moment** directly with a two-sided mechanic (poster permission sticker + zero-app-switch keyboard gecko) and explicitly activating weak-tie peers.
- **Self-score 1–10:** PS 9 · W 9 · R 10 · C 9 · L 8 · B 7

---

## steamer-bao — Sunday Steamer Bao
- **Pitch (1 line):** A 60-second Sunday-night dim sum check-in for class and CCA chats that quietly pairs opted-in members—especially lurkers—for a single 5-word Monday cheer without ever outing anyone.
- **Summary (≤2 lines):** Every 30-person class or CCA chat has 15 quiet members who never speak and vanish unnoticed when stressed. Steamer Bao drops a zero-typing dim sum tray check-in each Sunday, then privately pairs opted-in tappers across clique lines to send one 5-word "good luck for Monday" sticker.
- **The one flow (3–5 steps):**
  1. Every Sunday at 8pm, a class/CCA peer supporter taps a stateless **Steamer Bao** card into the Telegram/WhatsApp chat: *"How steamed are you for Week 9?"*
  2. Members tap **one** cute bao state—no typing required (`Still frozen 🧊` / `Half-steamed 🥟` / `Overcooked 🔥` / `Just here for chilli 🌶️`), making participation effortless for shy or quiet members.
  3. Anyone who wants a buddy taps **"Pass a Bao (opt-in)"**; the tool randomly pairs opted-in members 1-to-1 across the chat (prioritising fresh pairings so quiet members aren't trapped outside cliques).
  4. You privately receive one chatmate's handle plus a 1-line micro-prompt (*"Send a 5-word 'all the best for tmr' sticker or line—no essay needed"*).
  5. All Sunday states auto-wipe at midnight; nobody ever sees a list of who didn't tap, and nobody is flagged as "quiet" or "struggling."
- **Wow moment (what the judge sees in the video):** A steaming bamboo basket pops open in a 28-person poly class chat; even the silent back-row student taps `Overcooked 🔥` without typing a word → Bao-Bao privately pairs him with a classmate he rarely speaks to → 30 seconds later his phone buzzes with a real human DM: *"eh jiayou for lab test tmr 🥟"*.
- **Character / cute factor:** A squishy, rosy-cheeked char siew bao (`Bao-Bao`) sitting in a tiny bamboo steamer basket that puffs cute steam clouds matching your Sunday energy.
- **PS outcomes hit:**
  - (2) **Inclusive spaces:** Structurally pulls quiet/peripheral class and CCA members into warm weekly 1-to-1 peer contact without singling them out.
  - (1) **Concrete respectful action:** Gives students an easy, socially scripted weekly act of checking on someone outside their immediate clique.
- **Barrier attacked:** **Social norms** (cliquey silence in big chats where checking on a quiet classmate feels "random/paiseh") and **uncertainty** (the game gives you the social excuse and a 5-word bar).
- **Everyday touchpoint:** Weekly Sunday-night routine inside JC/Poly/ITE/Uni class, CCA, hall, and NS-platoon group chats right before Monday dread hits.
- **Behaviour we'd measure:** Weekly opt-in completion rate among previously silent group members; # of cross-clique 1-to-1 check-in messages sent per week; pre/post class sense-of-belonging score (e.g. Brief Sense of Community / classroom belonging scale, UNVERIFIED).
- **Paper anchor:** Liu et al. (2023), *The surprise of reaching out: Appreciated more than we think*, JPSP 124:754–771, https://doi.org/10.1037/pspi0000402 (brief, unexpected check-ins from less-close ties yield the biggest positive surprise); Gulliver et al. (2010), https://doi.org/10.1186/1471-244X-10-113 (positive peer social encouragement facilitates openness).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Mostly lightweight non-AI; an optional stateless LLM rotates fresh, locally timed Sunday themes (O-levels, FYP week, ITE practicals, NS book-in) and offers 1 zero-cringe 5-word opener when paired with a classmate you barely know.
- **Singapore hook:** Dim sum / kopitiam bao culture + universal Singapore "Sunday scaries" before Monday lectures, lab tests, or NS book-in.
- **Safety note:** **Zero-leak privacy architecture:** user-triggered link/Mini App only—no bot reading chat history, no activity surveillance (never detects or labels "inactive members"), no shame list of non-responders; playful food states auto-delete at midnight; actual 5-word message is sent in users' own DM (never passes through our server). Includes a quiet footer link to **mindline 1771** (24/7), **SOS 1767** / **WhatsApp 9151 1767**, and **995** for emergencies. No clinical claims.
- **Closest existing thing + how we differ:** Closest to v1's `kaya-cat` (streak pet) and Slack's Donut bot. Differs from `kaya-cat` by dropping guilt-inducing streaks and creating real 1-to-1 cross-clique action; differs from Donut by being a 5-second, low-pressure student check-in (not a 30-min corporate coffee call) with zero chat surveillance.
- **Self-score 1–10:** PS 9 · W 8 · R 9 · C 10 · L 3 · B 9

---

## milo-afk — Milo Buddy (Discord VC Quiet-Presence Sidekick)
- **Pitch (1 line):** Two zero-surveillance Discord commands that let muted, low-battery gamers signal "just vibing—happy for company" and let friends privately offer a chill 2-person voice room.
- **Summary (≤2 lines):** Many SG youths—especially poly/ITE/uni guys and NSFs—sit muted in Discord voice channels when overwhelmed, wanting company without performing banter. Milo Buddy lets you set a cute steaming Milo cup status (`/milo-sit`) and lets friends send a private, ephemeral "warm Milo" check-in (`/milo-pour`) that spawns a cozy 2-person Kopi Corner VC in one tap.
- **The one flow (3–5 steps):**
  1. Feeling drained after work/class/camp, you join your clique's Discord VC muted and type `/milo-sit` → picks one plain tag: *"Just listening tonight—happy to hang, no need to ask why"* or *"Low battery—down for chill lobby, no ranked tilt."*
  2. A cute pixel Milo Dinosaur icon softly steams beside your VC name, replacing awkward "bro why muted??" teasing with a clear, respected norm.
  3. A buddy notices and types `/milo-pour @you` → sends an **ephemeral private card** (visible ONLY to you, auto-vanishes on close): *"Saw you chilling muted—want to stay here, hop in a chill game, or grab a 2-person Kopi Corner VC?"*
  4. You tap one of 3 zero-effort buttons: `Just vibing ☕` / `Yeah pull me in 🎮` / `2-person VC pls 🎧`.
  5. Tapping `2-person VC pls` auto-spawns a temporary private voice channel ("Kopi Corner") for just the two of you that auto-deletes when you leave.
- **Wow moment (what the judge sees in the video):** Inside a loud 6-person Valorant/study Discord server, a muted guy taps `/milo-sit` → a pixel Milo cup gently steams over his avatar. His buddy clicks `/milo-pour` → a private whisper card pops up; one tap glides both avatars into a cozy warm-lit "Kopi Corner" 2-person VC with zero drama in the main server.
- **Character / cute factor:** A tiny pixel-art Milo Dinosaur mug with an overflowing mountain of Milo powder and two drowsy eyes that blink warmly when a friend pours you a cup.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Gives gamers/guys a zero-cringe, 1-command way to check on a quiet friend in voice chat.
  - (2) **Inclusive spaces:** Normalises low-energy, non-verbal presence inside loud Discord servers so overwhelmed members don't isolate completely.
  - (3) **Help-seeking as strength:** Lets male-skewed gaming/NS circles ask for 1-on-1 voice company without "trauma-dumping" stigma.
- **Barrier attacked:** **Stigma** (masculine/banter norms in gaming & NS circles where saying "I'm lonely/overwhelmed" feels taboo) and **uncertainty** (friends don't know if a muted member wants space or company).
- **Everyday touchpoint:** Nightly Discord voice channels across SG poly/ITE/uni gaming cliques, IT/engineering CCAs, and late-night study servers.
- **Behaviour we'd measure:** Weekly `/milo-sit` and `/milo-pour` usage rate in pilot campus Discord servers; % of pours resulting in a 2-person VC or accepted chill invite; pre/post stigma & willingness-to-ask-a-peer-for-support score (especially among male respondents, reflecting Singapore's 65.8% male share of 2024 recorded suicide deaths across all ages in ICA/SOS data).
- **Paper anchor:** SOS (2026) citing ICA 2024 data, https://www.sos.org.sg/pressroom/suicide-stats-2026/ (290 of 441 suicide deaths in 2024 were male—highlighting why male-heavy everyday spaces matter); Gulliver et al. (2010), https://doi.org/10.1186/1471-244X-10-113 (stigma and self-reliance barriers); Chua & Lee (2024), https://doi.org/10.1080/29949769.2024.2442577.
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI—intentionally pure Discord Application Commands with zero LLM latency and zero text parsing, keeping privacy airtight and response instant.
- **Singapore hook:** Milo Dinosaur + late-night Discord voice lobbies—the actual nightly "void deck" for thousands of Singapore poly, ITE, uni, and NSF youths who never touch wellness apps.
- **Safety note:** **Zero-leak privacy architecture:** requests ONLY Discord Slash-Command + temporary VC permissions—**zero `MESSAGE_CONTENT` intent and zero audio access** (bot literally cannot read server chat or hear voice). All `/milo-pour` messages are Discord ephemeral responses (unlogged, invisible to everyone else, auto-cleared). Slash command `/milo-help` gives instant private routing to **995** (emergency), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, **mindline 1771** (24/7), and **SAF Counselling Centre 1800-278-0022**. No diagnosis or clinical claims.
- **Closest existing thing + how we differ:** Closest to standard Discord custom statuses and temporary-VC bots (like VoiceMaster). Differs by turning muted presence into a stigma-free peer check-in protocol with private 1-tap consent and zero server-wide spotlight.
- **Self-score 1–10:** PS 9 · W 8 · R 9 · C 9 · L 1 · B 9

---

## kaki-crab — Kaki Crab (Project-Group "Co-Pilot" Check-In)
- **Pitch (1 line):** A 10-second project-chat bandwidth crab that turns "MIA slacker" guilt-spirals into dignified 1-tap co-pilot swaps—keeping overwhelmed teammates included instead of ghosting.
- **Summary (≤2 lines):** When a stressed student falls behind in a poly/uni/ITE project group chat, fear of being called a freeloader makes them ghost, while teammates turn passive-aggressive. Kaki Crab replaces "where your slides??" with a zero-disclosure bandwidth check that turns *"Need a Co-Pilot"* into a concrete 15-minute team swap.
- **The one flow (3–5 steps):**
  1. At milestone check-in (e.g. Wednesday 9pm), any teammate drops a stateless **Kaki Crab** card into the Telegram/WhatsApp project group chat.
  2. Everyone taps their honest 48-hour capacity—zero mental-health explanation required: `Full Tank 🦀` / `Need a Co-Pilot 🤝` / `Swamped—Can Swap a Small Task 🔄`.
  3. If a teammate taps `Need a Co-Pilot` (and optionally types just the *task* name, e.g. *"intro slides"*, never personal worries), a stateless LLM converts it into one dignified, fair **micro-swap card**: *"Needs a 15-min call to unblock intro slides; can cover formatting & citations tomorrow."*
  4. A teammate with `Full Tank` taps **"I'll co-pilot 🦀"** → Kaki Crab links their pincers on the card and drops a clean 15-minute call time so the struggling member stays *in* the group with dignity.
  5. Groupmates see asking for backup framed as responsible project hygiene—not laziness or weakness.
- **Wow moment (what the judge sees in the video):** A poly student frozen over a blank FYP slide stares at an unread project chat. Instead of muting the chat in shame, she taps `Need a Co-Pilot` on Kaki Crab → the crab drops a crisp, fair swap card (*"15-min unblock on Method slides ↔ I'll format all citations"*) → a teammate taps `I'll co-pilot` and the crab's two cartoon claws clink together in a cheer.
- **Character / cute factor:** A bright-red, overly earnest Singapore mud crab (`Kaki Crab`) wearing tiny round glasses, waving two mini signal flags and clinking claws whenever teammates pair up.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Replaces passive-aggressive project-chat nudges with a structured 1-tap offer to co-pilot.
  - (2) **Inclusive spaces:** Prevents overwhelmed peers with mental-health challenges from being ostracised or labelled "slackers" in school teams.
  - (3) **Help-seeking as strength:** Normalises saying "I need backup on my part" early as mature teamwork rather than hiding until collapse.
- **Barrier attacked:** **Stigma** (equating low capacity with "laziness / freeloading"), **social norms** (hiding struggle in kiasu SG academic teams), and **uncertainty** (teammates know *exactly* how to help in 15 minutes without playing therapist).
- **Everyday touchpoint:** Twice-weekly inside Poly, ITE, Uni, and JC project-group Telegram and WhatsApp chats—the #1 recurring academic stress arena for SG students.
- **Behaviour we'd measure:** Rate of early co-pilot requests vs last-minute ghosting in pilot project modules; # of completed 15-min peer co-pilot swaps; pre/post attitude toward peers experiencing stress/MH challenges (adapted from NCSS "willingness to work with a person with a MH condition" axis).
- **Paper anchor:** NCSS (2021), *Attitudes towards Persons with Mental Health Conditions*, https://www.ncss.gov.sg/docs/default-source/ncss-publications-doc/ncss-study-on-public-attitudes-towards-pmhcs_4-oct.pdf (6 in 10 willing to work with a PMHC; 1 in 4 attributed conditions to lack of willpower/self-discipline—precisely the "slacker" stigma in group projects); Chua & Lee (2024), https://doi.org/10.1080/29949769.2024.2442577 (self-reliance & perceived weakness barriers).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** A lightweight stateless LLM (receiving ONLY the non-sensitive task title, e.g. *"3 slides on lit review"*) breaks a paralysing deliverable into a fair, concrete 15-minute co-pilot + trade-off card so asking for help feels equitable, not like dumping work on friends.
- **Singapore hook:** Every JC, Poly, ITE, and Uni student in Singapore has lived through the terror of group-project "slacker" drama; Kaki Crab speaks directly to FYP, PW, and module-group Telegram chats.
- **Safety note:** **Zero-leak privacy architecture:** pure shareable card / stateless web link (no bot in the group chat, zero chat reading); collects ONLY task-level bandwidth and non-personal task titles—never asks *why* someone is low-capacity and never labels anyone with a MH status; milestone cards auto-delete after 7 days. Private help tab links directly to campus counselling info, **mindline 1771** (24/7), **SOS 1767** / **WhatsApp 9151 1767**, and **995** for emergencies. No clinical claims.
- **Closest existing thing + how we differ:** Closest to Trello/Notion task boards and v1's killed `project-pulse` (which failed because "anonymous" pulse checks still exposed the sole person in a role). Differs by being **user-initiated, non-anonymous, action-oriented task swapping**—never a surveillance pulse or rating of teammates.
- **Self-score 1–10:** PS 9 · W 8 · R 10 · C 8 · L 6 · B 9

---

## draft-safe-mynah — Draft-Safe Mynah
- **Pitch (1 line):** An on-device keyboard mynah inside WhatsApp and Telegram that kills the "type, delete, give up" loop—helping you either poke a quiet friend or dial down the awkwardness of asking for a call.
- **Summary (≤2 lines):** Two everyday messages die in the text box: checking on a quiet friend you haven't texted in weeks, and telling a friend "I'm not ok, can we call?" Draft-Safe Mynah sits quietly on your keyboard bar (zero incoming-message access) with a 1-tap "Poke a Quiet Friend" spark and a "Casual-to-Direct" slider for your own honest draft.
- **The one flow (3–5 steps):**
  1. Right inside WhatsApp or Telegram (zero app-switching), you freeze while typing—and tap the tiny mynah icon on your keyboard bar.
  2. Pick one of two user-initiated modes: **(A) Check on a Quiet Friend** or **(B) Ask for a Call / Backup**.
  3. In **Mode A**, pick closeness (`classmate` / `old friend` / `NS buddy`) → the mynah gives one non-cringe Singlish/natural starter structure + a Liu (2023) nudge (*"They'll almost certainly appreciate this more than you guess"*); you make it yours and send.
  4. In **Mode B**, you type your messy raw line in your own box (*"idk lah brain totally fried today"*) and drag a **"Drama Dial"** slider from *Low-Key* (*"rough week, free for a 10-min call later?"*) to *Honest* (*"not doing great today, could really use a friend on the phone"*)—you pick your exact comfort level and tap Send.
  5. If your own draft signals acute crisis or self-harm, the mynah immediately stops drafting, folds its wings, and shows a calm 1-tap bridge to **995** / **SOS 1767** / **mindline 1771** plus a "text a trusted friend now" starter.
- **Wow moment (what the judge sees in the video):** Live WhatsApp chat screen—cursor blinking after the user types *"hey sorry random, actually I'm not..."* and backspaces it twice. They tap the tiny mynah on the keyboard → drag the smooth **Casual ↔ Direct** slider until a line finally sounds like *them* ("rough week ngl, got 10 mins to call later?") → hit Send in 4 seconds without ever leaving WhatsApp.
- **Character / cute factor:** A cheeky, glossy black-and-yellow Singapore Javan mynah (`Kaki Mynah`) perched on the corner of your keyboard strip, hopping between slider notches and puffing up proudly when you finally hit Send.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Turns "I should text them" intentions into actual sent check-ins for quiet or dormant peers.
  - (3) **Help-seeking as strength:** Eliminates the "too dramatic / too paiseh to ask for a call" wall right at the keyboard moment.
  - (2) **Inclusive spaces:** Normalises random, no-agenda reach-outs to peers who have gone quiet.
- **Barrier attacked:** **Uncertainty** (blank-page freeze on both reaching out and asking for help) and **stigma** (feeling "dramatic" or "cringe" when asking a peer for a call).
- **Everyday touchpoint:** Directly inside the WhatsApp and Telegram keyboard youths open dozens of times daily—zero extra app habit needed.
- **Behaviour we'd measure:** Draft-to-send conversion rate (vs abandoned drafts), weekly # of quiet-friend check-ins and peer-call requests sent (counted locally as anonymized counters), and pre/post GHSQ informal help-seeking scores.
- **Paper anchor:** Liu et al. (2023), *The surprise of reaching out: Appreciated more than we think*, JPSP 124:754–771, https://doi.org/10.1037/pspi0000402; Gulliver et al. (2010), https://doi.org/10.1186/1471-244X-10-113; Cross et al. (2011), *Behavioral Rehearsal on Suicide Prevention Gatekeeper Skills*, https://doi.org/10.1007/s10935-011-0250-z (practising phrasing raises real helping action).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** An on-device small language model (e.g. Apple Intelligence / Gemini Nano / WebGPU local model) smoothly shifts register along the *Casual ↔ Direct* slider in the user's own Singapore English voice without turning it into robotic templates—impossible pre-LLMs, and zero cloud transmission needed.
- **Singapore hook:** Javan mynahs are everywhere in SG hawker centres and bus stops—bold, chatty, zero-paiseh—literally coaching Singapore youths out of overthinking a 10-word WhatsApp text.
- **Safety note:** **Zero-leak privacy architecture:** user-initiated keyboard button ONLY (no background keylogging, no "Full Access" cloud upload, physically cannot read incoming friend messages); runs 100% on-device so nothing sensitive touches Telegram/WhatsApp bots or external servers. Built-in on-device safety gate routes crisis language directly to **995** (emergency), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, and **mindline 1771** (24/7). No diagnosis or therapy claims.
- **Closest existing thing + how we differ:** Closest to v1's Hi-Lite (coaches replies to distressed friends in a separate PWA) and Parrot First (rehearses messaging a counsellor). Differs by living **inside the native chat keyboard** (fixing Hi-Lite's 1am app-switch friction) and targeting **proactive peer check-ins + peer call requests** rather than clinical hotlines.
- **Self-score 1–10:** PS 9 · W 8 · R 10 · C 8 · L 9 · B 7

---

## chope-chick — Small-Table Chope Chick
- **Pitch (1 line):** A group-chat "Max 2–3, Headphones-Friendly" micro-jio card that lets anxious or low-energy students join quiet walks, canteen meals, and library tables without facing a noisy 10-person crowd.
- **Summary (≤2 lines):** Group chats only broadcast loud, high-energy jios ("SUPPER 10PAX!!"), leaving anxious or overwhelmed students eating and commuting alone. Chope Chick drops a capped 1–2 seat "Small Table" card into your class/CCA/hall chat that auto-locks once filled, normalising low-sensory, quiet company.
- **The one flow (3–5 steps):**
  1. Leaving lecture, CCA, or camp, any student drops a stateless **Chope Chick** card into their class/hall/CCA Telegram or WhatsApp chat.
  2. They pick 3 quick chips: coarse landmark (`Jurong East MRT walk` / `Canteen` / `Library L4`), seat cap (`Max 1` or `Max 2`), and vibe tag (`Headphones-friendly 🎧` / `Quiet kopi 🧋` / `Zero small talk 📚`).
  3. The fluffy chick sits on a mini hawker tissue packet inside the chat with 1–2 clickable **"Chope seat 🐥"** spots.
  4. The moment 1–2 peers tap, the card auto-flips to **"Cozy Table Full 🐥✅"** (opening a quick 1-to-1/group-of-3 meetup ping with zero public rejection if someone arrives late).
  5. Both quiet members and peers with anxiety get an effortless, low-stimulation way to stay socially included in daily campus life.
- **Wow moment (what the judge sees in the video):** A noisy class Telegram chat scrolls past a chaotic 12-person supper thread; underneath, a tiny fluffy chick drops a calm amber card: *"Walking to Dover MRT 5:30pm · 1 seat · Headphones-friendly 🎧."* A quiet classmate taps `Chope seat 🐥` → two tiny chicks walk side-by-side across the card, locking it cleanly at 2/2.
- **Character / cute factor:** A round, fluffy Singapore HDB junglefowl chick (`Chope Chick`) wearing oversized studio headphones and perched on a yellow pocket-tissue packet.
- **PS outcomes hit:**
  - (2) **Inclusive spaces:** Redesigns group-chat socialising to include low-energy, socially anxious, or neurodivergent peers who opt out of loud big-group hangouts.
  - (1) **Concrete respectful action:** Makes hosting a low-pressure 1-to-1 space a 5-second everyday peer habit.
  - (3) **Help-seeking as strength:** Normalises asking for quiet company without needing to justify why you're drained.
- **Barrier attacked:** **Social norms** (the default norm that "hanging out" requires loud high-energy extroversion) and **stigma** (feeling embarrassed to admit big crowds overwhelm you).
- **Everyday touchpoint:** Daily post-class MRT walks, canteen lunches, hall suppers, and library mugging windows inside existing class/CCA/hall group chats.
- **Behaviour we'd measure:** Weekly # of Small-Table cards created and filled in pilot class/hall chats; % of seats claimed by self-identified quiet/socially anxious students; pre/post UCLA Loneliness (short form, UNVERIFIED) or campus belonging score.
- **Paper anchor:** Gulliver et al. (2010), https://doi.org/10.1186/1471-244X-10-113 (positive social connection and low-stigma peer environments); Liu et al. (2023), https://doi.org/10.1037/pspi0000402 (low-stakes social bids are valued more than initiators expect); NCSS (2021), https://www.ncss.gov.sg/docs/default-source/ncss-publications-doc/ncss-study-on-public-attitudes-towards-pmhcs_4-oct.pdf (inclusion in everyday social spaces).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI—deliberately simple, fast, and zero-bloat so students actually use it between lectures without friction.
- **Singapore hook:** Fuses Singapore's universal *chope* tissue-packet ritual and iconic HDB junglefowl chicks with daily MRT-walk and campus-canteen routines.
- **Safety note:** **Zero-leak privacy architecture:** stateless inline card / shareable link (no bot reading group chats); uses ONLY user-selected coarse campus/MRT landmarks (never live GPS tracking); cards auto-expire after 2 hours with zero attendance history or user profiling stored. Always restricted to existing closed school/CCA/hall chats (never open to strangers). Includes footer routing to **mindline 1771** (24/7), **SOS 1767** / **WhatsApp 9151 1767**, and **995** for emergencies. No clinical claims.
- **Closest existing thing + how we differ:** Closest to v1's physical `chope-a-seat` tissue packet and standard Telegram polls. Differs from physical tissues by working digitally before students leave class (zero print logistics); differs from polls by enforcing a strict 1–2 seat auto-lock and explicit "headphones-friendly / zero small talk" norm tags.
- **Self-score 1–10:** PS 8 · W 7 · R 9 · C 9 · L 1 · B 10

---

## relay-hornbill — Care-Baton Hornbill
- **Pitch (1 line):** A 7-day crunch-week "care baton" inside your class, CCA, or NS group chat that guarantees every single opted-in member—including the quietest—gets one real, named 1-to-1 check-in.
- **Summary (≤2 lines):** During exam weeks or NS outfield prep, everyone retreats into their own stress bubble and quiet classmates disappear completely. Relay Hornbill runs a hidden Secret-Santa-style loop where each day one person sends a real, non-anonymous 1-to-1 micro-check-in to their assigned peer, passing a cute hornbill baton across the group chat.
- **The one flow (3–5 steps):**
  1. Before prelims, FYP crunch, or book-in week, a class rep or peer supporter drops a stateless **Relay Hornbill** link into the group chat; members opt in with one tap (zero account needed).
  2. Relay Hornbill generates a hidden single-cycle loop (A → B → C → … → A) so **every opted-in member gives once and receives once**—mathematically guaranteeing the quietest person is never left out.
  3. On your assigned day, you privately see your peer's name plus 3 concrete, zero-cringe micro-actions (e.g. *"Send a 10-second voice note wishing them luck"*, *"Chope/pass them a $1.20 drink or specific compliment"*, *"DM 'how's your week actually going?' and listen without fixing"*).
  4. You do the real check-in in your own WhatsApp/Telegram DM or face-to-face (never anonymous—eliminating bullying risk!), then tap **"Pass the Baton 🐦"**.
  5. The hornbill swoops across the group chat with a single celebration sticker (*"Baton #7 landed! 🐦✨"*)—building visible team momentum without spotlighting anyone's personal business.
- **Wow moment (what the judge sees in the video):** A 7-day exam-week timelapse of a class Telegram chat: each night the hornbill sticker swoops one notch further across a glowing progress bar (*"14/14 check-ins landed!"*) while cutting to real, ordinary 1-to-1 moments—a quiet student smiling at a classmate's 10-second voice note on the MRT.
- **Character / cute factor:** A proud Singapore Oriental Pied Hornbill (`Relay`) wearing a tiny postal satchel, clutching a glowing mini relay baton in its big yellow beak and doing a victory hop at every handoff.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Converts vague "hope everyone is okay" awareness into a scheduled, concrete 1-to-1 act of peer support.
  - (2) **Inclusive spaces:** Mathematically guarantees peripheral and quiet group members receive genuine human check-ins rather than only popular cliques checking on each other.
- **Barrier attacked:** **Social norms** (stress-week tunnel vision and clique insularity) and **uncertainty** (gives three concrete, non-awkward micro-actions so students know *how* to check in).
- **Everyday touchpoint:** Exam weeks, FYP submission weeks, CCA competition weeks, and NS book-in periods inside existing class/CCA/NS group chats.
- **Behaviour we'd measure:** Baton completion rate (% of opted-in loop completed within 7 days); # of verified 1-to-1 peer check-ins delivered; pre/post perceived social support and peer-inclusion scores.
- **Paper anchor:** Liu et al. (2023), *The surprise of reaching out: Appreciated more than we think*, JPSP 124:754–771, https://doi.org/10.1037/pspi0000402; Kumar & Epley (2018), *Undervaluing Gratitude*, Psychological Science 29:1423–1435, https://doi.org/10.1177/0956797618772506 (direction: expressers underestimate positive recipient reactions; exact Ns UNVERIFIED); Morgan, Ross, & Reavley (2018), https://doi.org/10.1371/journal.pone.0197102 (concrete helping confidence & behaviour).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI—pure deterministic cycle-shuffle + curated SG student micro-actions; ultra-fast to build and zero AI hallucination risk.
- **Singapore hook:** Singapore's beloved urban Oriental Pied Hornbills + MOE/HPB Peer Support Leader networks (2,200+ IHL peer supporters trained in 2023 per MOH 2024) who already run exam-week welfare drives and need a zero-budget digital ritual that actually reaches quiet students.
- **Safety note:** **Zero-leak privacy architecture:** zero group-chat bot (stateless opt-in web link only); the real check-in happens 1-to-1 in users' own DM or face-to-face—**never anonymous** (directly preventing v1's `secret-kueh` coded-insult/bullying kill); zero message content ever passes through our server; shuffle state auto-deletes at the end of the 7-day relay. Includes a quiet safety card with **995** (emergency), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, and **mindline 1771** (24/7). No clinical claims.
- **Closest existing thing + how we differ:** Closest to Secret Santa / "Secret Angel" school camps and v1's killed `secret-kueh`. Differs from `secret-kueh` by being **named 1-to-1 check-ins** (zero anonymous-wall moderation risk) and from Secret Santa by requiring zero money, taking 15 seconds, and happening inside the crunch-week group chat.
- **Self-score 1–10:** PS 9 · W 8 · R 9 · C 8 · L 1 · B 10

---

## green-light-pangolin — Green-Light Pangolin (Group-Chat "Check-In Pact" & Practice Spark)
- **Pitch (1 line):** A shy Sunda pangolin that turns a chaotic group-chat banter thread into a 30-second private "how do I actually ask?" rehearsal before you DM a struggling friend.
- **Summary (≤2 lines):** When a friend drops a half-joking heavy line in a group chat ("haha genuinely want to disappear lol"), everyone reacts with a crying-laughing emoji because nobody knows how to pivot from banter to a real check-in without making it weird. Green-Light Pangolin is a 1-tap private side-card (zero forwarded messages!) that lets you practise one 2-turn banter-to-care pivot and then jumps straight into their DM.
- **The one flow (3–5 steps):**
  1. You spot a half-joking heavy message in your class/CCA/NS chat and hesitate—you want to DM them, not ignore it, but don't know how to break the banter tone.
  2. You tap your pinned **Green-Light Pangolin** shortcut (never forwarding or pasting their message!) and pick one generic scenario chip: `joked about being "done"` / `went totally quiet after bad news` / `sounded stressed about family or grades`.
  3. The curled-up pangolin uncurls and plays **1 quick 20-second practice turn** (simulating the classic defensive SG reply: *"nah bro I'm fine lah just tired haha"*), coaching your follow-up with one crisp MHFA/gatekeeper move (*"Acknowledge the 'fine', leave the door open, don't force a confession"*).
  4. When your practice line hits the mark, the pangolin flashes a warm **green light** and opens your native WhatsApp/Telegram contact picker with *your* own rehearsed phrasing ready to send.
  5. If you picked `joked about being "done"` or tapped the ⚠ safety chip, the pangolin explicitly coaches **asking directly** (*"Just checking properly—are you safe tonight?"*) alongside 1-tap **995** / **SOS 1767** / **mindline 1771** cards you can share *with* your friend.
- **Wow moment (what the judge sees in the video):** Inside a group chat filled with laughing stickers after someone writes *"haha honestly so done with everything lol"*, one friend silently pops open the curled-up pangolin → practises navigating the *"nah I'm fine lah"* brush-off in 20 seconds → pangolin uncurls with a glowing green lantern → friend sends a grounded, genuine DM that breaks through the banter wall.
- **Character / cute factor:** A shy, scaly Singapore Sunda pangolin (`Pango`) that starts curled in a tight armoured ball (mirroring how both friends curl up behind banter) and uncurls holding a tiny green MRT-signal lantern once you nail one honest check-in turn.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Trains and triggers the hardest real-world peer move—pivoting from group-chat banter to a caring, non-pushy DM (including handling the *"I'm fine lah"* brush-off).
  - (2) **Inclusive spaces:** Breaks the group-chat norm of laughing off distress with meme stickers.
- **Barrier attacked:** **Uncertainty** (not knowing how to get past *"I'm fine lah"* or switch out of banter mode) and **social norms** (ironic meme culture masking real distress in SG chats).
- **Everyday touchpoint:** Right beside Telegram/WhatsApp class, CCA, and NS group chats whenever a friend drops a half-joking distress signal—plus 2-minute weekly practice in MOE/HPB Peer Support Leader CCAs.
- **Behaviour we'd measure:** Observer-rated gatekeeper/check-in quality on standardized SG banter vignettes (pre/post vs static tip-card control, mirroring Cross 2011); self-reported follow-through DM check-ins over 30 days.
- **Paper anchor:** Cross et al. (2011), *Does Practice Make Perfect? A Randomized Control Trial of Behavioral Rehearsal on Suicide Prevention Gatekeeper Skills*, Journal of Primary Prevention 32:195–211, https://doi.org/10.1007/s10935-011-0250-z (brief role-play rehearsal significantly improved observed gatekeeper helping skills); Sharma et al. (2023) HAILEY, https://doi.org/10.1038/s42256-022-00593-2 (+38.9% empathy boost among supporters who found helping difficult); Morgan et al. (2018), https://doi.org/10.1371/journal.pone.0197102 (MHFA helping confidence).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** An LLM plays the realistic, unscripted *"nah bro I'm fine lah"* Singlish brush-off across varied scenarios and gives 1-line specific coaching on *your* actual follow-up phrasing—impossible with static flowcharts.
- **Singapore hook:** Targets Singapore's signature defence mechanism—wrapping genuine overwhelm in *"lol die liao"*, *"sian"*, and *"I'm fine lah"*—with Singapore's critically endangered Sunda pangolin as the mascot for gently uncurling.
- **Safety note:** **Zero-leak privacy architecture:** strictly **user-initiated with zero forwarded messages** (directly solves v1's `whisper-bot` leak kill!); rejects pasted quotes/names on-device before any LLM call; stateless session auto-wipes on close; never stored in Telegram cloud. Mandatory direct-ask safety rail for coded-risk phrases (*"done"*, *"disappear"*) with **995** (emergency), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, and **mindline 1771** (24/7). Explicitly reminds the helper *"never promise secrecy; you don't carry this alone."* No diagnosis claims.
- **Closest existing thing + how we differ:** Closest to v1's `whisper-bot` (killed for forwarded-message leaks) and Hi-Lite's `rewind-booth`. Differs by zero-forwarding chip-only entry, specifically targeting the **group-chat banter-to-DM pivot** (handling the *"I'm fine lah"* brush-off rather than polishing a long DM reply).
- **Self-score 1–10:** PS 8 · W 8 · R 9 · C 9 · L 9 · B 9

---

## kopi-ping-cat — Two-Tap Kopi Ping (Low-Stakes "Thinking of You" Group-to-DM Spark)
- **Pitch (1 line):** A playful kopitiam-cup sticker pack for Telegram and WhatsApp where tapping a friend's custom "kopi order" sends an effortless, zero-cringe check-in—and tracks how badly you underestimated how glad they'd be.
- **Summary (≤2 lines):** Checking on a quiet classmate or dormant NS buddy feels weirdly heavy, so youths never send the text. Kopi Ping lets your group chat set fun kopi-order stickers once, then turns a 2-tap sticker into a personal DM check-in paired with a 1-second Liu (2023) "guess how glad they'll be" reveal when they reply.
- **The one flow (3–5 steps):**
  1. In your class/CCA/NS group chat, everyone creates their own cute illustrated **Kopi Order sticker** once (`Teh Bing Siew Dai 🧊`, `Kopi O Kosong ☕`, `Milo Gao 🍫`)—a fun 15-second icebreaker that lives in the chat's shared sticker pack.
  2. Weeks later, you remember a quiet classmate or dormant buddy you haven't heard from; instead of agonising over what to text, you tap their Kopi sticker in the **Kopi Ping** mini-card and pick 1 micro-line (*"Saw a teh bing and thought of you—hope Week 10 isn't cooking you"*).
  3. Before sending (via *your* own WhatsApp/Telegram DM, zero bot in the middle!), the kopi-uncle cat asks one 2-second bet: *"Out of 5, how glad do you think they'll be to hear from you?"* (Most students guess 2/5—"probably busy/paiseh").
  4. You send the sticker + line natively; if they reply warmly, you tap **"They replied!"** back in the card and watch the cat flip your pessimistic 2/5 receipt into a keepsake **"Underestimated Again!"** stamp.
  5. Over a semester, each student builds quiet proof that reaching out to quieter peers is welcomed—permanently rewiring their hesitation norm.
- **Wow moment (what the judge sees in the video):** A student hesitates before texting a quiet CCA mate ("probably annoying them—bets 2/5"), sends their custom animated *Teh Bing Siew Dai* sticker right in WhatsApp, gets an immediate *"OMG thank you I needed this today 😭"* reply, and the kopitiam cat stamps a thermal receipt: **"Bet: 2/5 · Reality: You made their night."**
- **Character / cute factor:** A tiny calico kopitiam sock-filter cat (`Uncle Socks`) wearing a white singlet and towel over its shoulder, dramatically pouring steaming kopi into personalised sticker cups.
- **PS outcomes hit:**
  - (1) **Concrete respectful action:** Turns silent goodwill toward quiet/dormant peers into actual sent check-in messages.
  - (2) **Inclusive spaces:** Uses a shared group-chat sticker pack so checking on quieter members feels playful and culturally normal, not clinical.
- **Barrier attacked:** **Uncertainty & social norms** (systematically underestimating how warmly peers welcome an unprompted check-in, plus blank-page friction).
- **Everyday touchpoint:** Telegram and WhatsApp sticker trays—opened dozens of times a day in every SG youth group chat.
- **Behaviour we'd measure:** Weekly # of unprompted DM check-ins sent to non-inner-circle chatmates; pre/post change in expected-vs-actual appreciation ratings; perceived social belonging among recipients.
- **Paper anchor:** Liu et al. (2023), *The surprise of reaching out: Appreciated more than we think*, JPSP 124:754–771, https://doi.org/10.1037/pspi0000402 (initiators reliably underestimate recipients' appreciation, especially for weaker/dormant ties).
- **Why it needed LLMs / on-device AI (or "not AI" if non-tech):** Not AI (pure sticker-pack generator + local bet-tracker); optional tiny on-device suggestion chip for the 1-line check-in note.
- **Singapore hook:** Kopitiam kopi-ordering slang (`siew dai`, `gao`, `kosong`, `peng`) meets Singapore's obsession with Telegram/WhatsApp sticker packs.
- **Safety note:** **Zero-leak privacy architecture:** sticker pack is static media; bet-tracker lives 100% locally in browser/device storage (zero messages read, zero friend replies ever uploaded, zero recipient names stored on any server). Respects v1's Astra feedback: never scores or rates a specific friend's reply—only logs *your own* self-reported surprise so there's zero weird gamification of friends. Includes quiet footer routing to **mindline 1771** (24/7), **SOS 1767** / **WhatsApp 9151 1767**, and **995** for emergencies. No clinical claims.
- **Closest existing thing + how we differ:** Closest to v1's `bet-you-wrong` (bench #1) and custom Telegram sticker bots. Differs by anchoring the reach-out inside an everyday **group-chat shared sticker pack** (lowering initiation friction to 2 taps) and removing any server-side scoring of friends' replies.
- **Self-score 1–10:** PS 8 · W 8 · R 9 · C 9 · L 1 · B 9

---

## My Top 2 and Why
1. **`tag-in-otter` (Tag-In Otter):** Hits all three PS outcomes inside the Telegram/WhatsApp group chats SG youths already live in, turning the hardest taboo ("I'm not ok, can someone call?") into a zero-stigma sports/NS "call a sub" card whose 1-tap single-claim lock kills bystander freeze while storing zero worries in the cloud.
2. **`puff-check` (Guess-the-Chat Puffer):** Delivers an unforgettable 5-second visual wow moment (the pufferfish inflating from "You guessed 38%" to "92% of THIS chat would pick up" and popping into a pinned Group Rule sticker), directly shatters pluralistic ignorance inside the user's *actual* class/CCA/NS squad with strict k≥6 zero-leak privacy, and is 100% buildable and pilot-measurable in under a day.
3. Together, they even form a clean Day-1 → Everyday pair (run `puff-check` once to prove 92% of your chat has your back, then keep `tag-in-otter` ready whenever anyone's tank runs low)—though each stands alone as a crisp, single-flow winner.
