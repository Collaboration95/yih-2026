# v2 Ideation: Social-Norms Correction & Pluralistic Ignorance

Core thesis: Youths in Singapore often privately support help-seeking and peer care, yet stay silent because they assume their own classmates, CCA mates, hallmates, or bunkmates will judge them (**perceived public stigma > personal stigma**; Eisenberg et al., 2009; Pedersen & Paves, 2014). National awareness posters fail because distant statistics feel fake (Beyond the Label FY2025: 94.1% aware, yet attitudes and help-seeking willingness declined). Every idea below reveals the **true norm of a student's own proximal group** safely and anonymously—never exposing any individual—and immediately converts that norm shock into a **concrete everyday behaviour**.

Shared privacy & safety invariants across all 10 ideas:
- **Attitudes & hypothetical actions only:** Never polls or displays any named student's mental-health status.
- **k-anonymity floor:** No room reveal below minimum group size ($k \ge 10$ for classes/CCAs/chats; $k \ge 8$ with binned ratios for smaller squads/bunks; cohort-pooled for 4-person project teams; $k \ge 15$–$30$ for physical boxes/campus feeds). Any free-text input is paraphrased/clustered rather than quoted verbatim.
- **Boomerang guard (Dempsey et al., 2018):** If a room's supportive share falls below 60%, the tool never broadcasts a discouraging "most people here would judge you" stat; it pivots to absolute supportive headcount ("7 people right here already have your back") + broader campus norm or a Peer Support Leader reflection cue.
- **Crisis & scope boundaries:** Non-diagnostic, non-therapeutic. Always displays Singapore crisis pathways where relevant: **995** (emergency), **SOS 1767** (24h) / **SOS CareText (WhatsApp 9151 1767)**, and **mindline 1771**.

---

## blur-sotong — Blur Sotong
- **Pitch (1 line):** A blushing baby squid turns the first 60 seconds of tutorial or CCA into an anonymous guess-the-room reveal ("you thought 5 of 20 would cover for you; actually 18 of 20 would") that locks in one real class rule.
- **Summary (≤2 lines):** Students anonymously answer one weekly support dilemma and guess how many classmates agreed. Blur Sotong squirts away its ink cloud to expose the real room norm, then immediately pins a zero-side-eye support pact and 1-tap check-in sticker to the class chat.
- **The one flow (3–5 steps):**
  1. In the first 60 seconds of weekly tutorial/CCA, a QR puts **Blur Sotong** on everyone's phone (no login).
  2. Each student taps two sliders: *your honest stance* ("If a classmate missed rehearsal/class to see a counsellor, would you judge or cover for them?") and *your guess* ("How many of the 20 people here said cover?").
  3. Once $k \ge 10$ submit, Blur Sotong's ink cloud covers the room's average guess ("Class guessed: 6 of 20"), then blasts clear to light up **18 of 20 tentacles** while the squid blushes bright pink for misreading the room.
  4. Immediately, the room taps **"Pin This Room Rule"** into their class/CCA Telegram chat and saves one concrete micro-action (a "got your part covered" sticker or a private 1-tap campus counsellor / mindline 1771 bookmark).
- **Wow moment (what the judge sees in the video):** The live split-screen: the squid nervously hiding behind a dark ink cloud labelled **"Class guessed: 6 / 20"**, then *pop!*—ink vanishes, 18 neon tentacles light up across the classroom screen (**"Actually: 18 / 20 right here"**), and the room's Telegram chat immediately gets a pinned green pact card.
- **Character / cute factor:** **Blur Sotong** — a chubby, translucent baby squid who is literally "blur like sotong" about what the room thinks, wears oversized spectacles, and blushes neon pink whenever the room proves its cynical guess wrong.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Immediately equips students with room-endorsed cover-for-you/check-in phrases and stickers they use that week.
  - **(2) Inclusive spaces:** Turns unspoken goodwill into an explicit, shared tutorial/CCA norm pinned where the group lives.
  - **(3) Help-seeking as strength:** Removes fear of classmate side-eye when stepping out for counselling or a breather.
- **Barrier attacked:** **Social norms + stigma (pluralistic ignorance).** Replaces guessed peer judgment with live, undeniable proof from the exact 20 people sitting beside you.
- **Everyday touchpoint:** Weekly 60-second opener in JC civics/tutorials, Poly/ITE studios, Uni seminars, or CCA debriefs.
- **Behaviour we'd measure:** Change in Depression Stigma Scale (DSS) Perceived vs. Personal Stigma gap (Griffiths et al., 2004); General Help-Seeking Questionnaire (GHSQ; Wilson et al., 2005); weekly count of peer check-ins/task-covers reported via anonymous Friday 1-tap pulse.
- **Paper anchor:** Prentice, D. A., & Miller, D. T. (1993), *Pluralistic ignorance and alcohol use on campus*, JPSP, `https://doi.org/10.1037/0022-3514.64.2.243`; Schroeder, C. M., & Prentice, D. A. (1998), *Exposing pluralistic ignorance to reduce alcohol use among college students*, JASP, `https://doi.org/10.1111/j.1559-1816.1998.tb01365.x`; Dempsey, McAlaney, & Bewick (2018), *A Critical Appraisal of the Social Norms Approach*, Frontiers in Psychology, `https://doi.org/10.3389/fpsyg.2018.02180` — we implement proximal-group norm correction paired with immediate group-level norm consolidation and a boomerang guard.
- **Why it needed LLMs / on-device AI:** An LLM generates non-repetitive, calendar-aware Singapore micro-dilemmas (Week 6 FYP crunch, Prelims, SYF/IVP season, ITE practicals) and synthesises optional anonymous 1-line "what I'd actually say to back you up" inputs into a single de-identified **Class Support Phrasebook** (paraphrased so no student's writing style can be traced).
- **Singapore hook:** Built around Singlish *"blur like sotong"*, MOE Peer Support Leaders / poly student-care reps, and Singapore's real tutorial/CCA Telegram culture.
- **Safety note:** No individual responses or MH statuses are collected; strict $k \ge 10$ lock and <60% boomerang pivot. Includes a quiet footer link to campus counselling, **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, and **995** for emergencies.
- **Closest existing thing + how we differ:** Mentimeter / Kahoot polls show generic vote bars and stop at discussion; Blur Sotong pairs *your guess vs. your room's reality* with a built-in boomerang guard, de-identified phrasebook, and immediate chat pact.
- **Self-score 1–10:** PS 9 · W 9 · R 10 · C 9 · L 7 · B 9

---

## corporal-hamster — Corporal Hamster
- **Pitch (1 line):** A tough-acting hamster in an oversized SAF-style helmet drops its armour once your bunk or squad sees that 11 of 12 guys actually back a bro who gets help.
- **Summary (≤2 lines):** Designed for NS bunks and male Poly/ITE/Uni squads where "don't be soft" norms silence help-seeking, this 45-second Telegram Mini App exposes the squad's true respect for seeking support and unlocks banter-safe check-in vouchers.
- **The one flow (3–5 steps):**
  1. Sunday book-in or post-training, a 45-second **Corporal Hamster** challenge drops into the bunk/squad Telegram chat (runs inside a private WebView Mini App, never posting raw votes to chat).
  2. Each guy taps two honest choices: *"If a bunkmate quietly told you he hasn't slept in days and wants to talk to a counsellor / mindline 1771, would you think he's weak or respect him for handling it?"* + *"Guess how many guys in this chat would call him weak."*
  3. Once $k \ge 8$ vote (displayed in safe bands if $n < 10$ to protect outliers), Corporal Hamster's heavy green helmet *clunks* off, revealing a sweating, relieved hamster: **"Squad guessed: 8 of 12 would judge. Reality: 11 of 12 said respect / back him."**
  4. Immediately unlocks two 1-tap actions: send a zero-cringe **"Bro-Code Supper / Kopi Check-In"** message to a mate, or privately open **mindline 1771** / unit/campus counselling with zero trace in the group chat.
- **Wow moment (what the judge sees in the video):** The tiny chubby hamster saluting furiously under a giant helmet while **"Squad guessed: 8/12 think it's weak"** flashes, then dropping the helmet with a comedic *CLANG* and cheering as **"11/12 said: Handle your kit = Respect"** flips in—followed by a real banter-safe check-in text firing off.
- **Character / cute factor:** **Corporal Hamster** — a tiny, overly *garang* (tough) hamster in an oversized green helmet and PT singlet who visibly relaxes and munches a sunflower seed the moment the squad drops the fake tough-guy act.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Gives guys ready-to-send, banter-safe check-in lines so they actually reach out without feeling awkward.
  - **(2) Inclusive spaces:** Rewrites the unspoken bunk/engineering-class "man up" norm from inside the group itself.
  - **(3) Help-seeking as strength:** Explicitly reframes seeking professional or peer help as "maintaining your kit"—endorsed by their own peers, not a poster.
- **Barrier attacked:** **Social norms + gender-coded stigma.** Attacks male pluralistic ignorance, where young men privately respect help-seeking yet conform to an imagined hyper-stoic peer norm.
- **Everyday touchpoint:** Weekly Sunday-night book-in wind-down or post-training Telegram squad check-in (NS bunks, ITE/Poly engineering/IT cliques, sports teams).
- **Behaviour we'd measure:** Perceived vs. Personal Stigma on DSS (Griffiths et al., 2004); male help-seeking willingness (GHSQ; Wilson et al., 2005); count of Bro-Code check-ins sent + private clicks to mindline 1771 / counselling links.
- **Paper anchor:** Bye, H. H., Måseidvåg, F. L., & Harris, S. M. (2025), *Men's Help-Seeking Willingness and Disclosure of Depression: Experimental Evidence for the Role of Pluralistic Ignorance*, Sex Roles, 91(4), `https://doi.org/10.1007/s11199-025-01574-6`; Prentice & Miller (1993), `https://doi.org/10.1037/0022-3514.64.2.243` (men shifted most strongly toward misperceived peer norms).
- **Why it needed LLMs / on-device AI:** An LLM tailors rotating scenarios and banter-safe check-in templates to the squad's context (NS bunk vs. poly workshop vs. uni hall wing) and paraphrases anonymous "how I'd actually check on a bro" tips into 3 non-identifiable squad lines—eliminating stiff "poster English" guys instantly mock.
- **Singapore hook:** Targets Singapore's highest-stigma, lowest-help-seeking youth segment (NSFs, ITE/Poly guys) using unmistakable Sunday book-in, PT singlet, and *garang* banter without mocking service.
- **Safety note:** Ephemeral Mini App votes never enter Telegram chat logs; no individual MH status polled; no third-party messages sent to an LLM. <60% boomerang guard shows supportive headcount + national/campus peer data. Always includes private 1-tap access to **995**, **SOS 1767** / **CareText (9151 1767)**, and **mindline 1771**.
- **Closest existing thing + how we differ:** v1's `sub-in-bench` and `dial-dare` assumed guys already felt safe signalling low energy or calling; Corporal Hamster attacks the upstream norm barrier *first* by proving the bunk won't judge you.
- **Self-score 1–10:** PS 9 · W 9 · R 9 · C 9 · L 7 · B 9

---

## wobbly-tofu — Wobbly Tofu
- **Pitch (1 line):** A trembling tofu cube pools a whole tutorial cohort's group-project teams to prove 17 of 20 classmates respect an honest mental-health task swap—then stamps a "Swap-Not-Ghost Clause" into every team's charter.
- **Summary (≤2 lines):** Singapore students hide burnout during graded group projects for fear of being branded a "freeloader." Wobbly Tofu pools 4–5 teams ($N \approx 20$) for an anonymous norm reveal, then converts that trust into a signed, zero-penalty task-swap clause inside each team's Week 1 charter.
- **The one flow (3–5 steps):**
  1. During Poly/ITE/Uni Week 1 group-project kickoff, the lecturer drops a 90-second **Wobbly Tofu** cohort link pooling all 4–5 project groups in the tutorial ($N \approx 20$, protecting $k$-anonymity that a 4-person team alone lacks).
  2. Everyone anonymously answers: *"If a groupmate honestly told you 'rough mental-health week—not ghosting, can we swap Week 5 and Week 7 deliverables?', would you respect them or label them a slacker?"* + *"Guess how many in this tutorial would label them a slacker."*
  3. **Wobbly Tofu** wobbles furiously under a crack labelled **"Tutorial guessed: 12 / 20 would call you a slacker"**, then springs back smooth and bouncy: **"Actually: 17 / 20 said they'd respect the honesty and swap!"**
  4. Each 4-person group immediately taps **"Add the Tofu Clause"** to generate a cute 3-line team-charter image + pinned Telegram message pre-authorising one honest, early "swap-not-ghost" handoff per semester—plus two ready scripts (*asking for a swap* and *offering to cover*).
- **Wow moment (what the judge sees in the video):** A shaky, cracked tofu cube sweating over a Canvas deadline suddenly *boings* back whole as **"17 of 20 would swap, not judge"** drops in—and stamps an official-looking cute **"TOFU CLAUSE APPROVED"** seal right onto the group's real project charter.
- **Character / cute factor:** **Wobbly Tofu** — a jiggly silken tofu block wearing a campus lanyard who cracks slightly when stressed and bounces back with rosy cheeks the second a group backs each other up.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Gives students an exact, pre-agreed mechanism to cover for a struggling teammate or ask for a workload swap early instead of ghosting.
  - **(2) Inclusive spaces:** Embeds mental-health accommodation directly into the highest-friction everyday space in Singapore student life: graded group projects.
  - **(3) Help-seeking as strength:** Reframes asking early for breathing room as responsible teamwork rather than freeloading.
- **Barrier attacked:** **Social norms + uncertainty + stigma.** Breaks the kiasu group-work assumption that admitting struggle equals letting the team down, and removes the "how do I even ask?" uncertainty.
- **Everyday touchpoint:** Every semester's graded group-project kickoff and mid-semester sprint check-in across Poly, ITE, and Uni modules.
- **Behaviour we'd measure:** % of teams adopting the Tofu Clause in charters; anonymous end-of-semester count of honest early task swaps vs. silent ghosting; DSS Perceived Stigma change pre/post module.
- **Paper anchor:** Eisenberg, D., Downs, M. F., Golberstein, E., & Zivin, K. (2009), *Stigma and help seeking for mental health among college students*, Medical Care Research and Review, 66(5), 522–541, `https://doi.org/10.1177/1077558709335173` (N=5,555: perceived public stigma markedly exceeds personal stigma); Tankard, M. E., & Paluck, E. L. (2016), *Norm Perception as a Vehicle for Social Change*, Social Issues and Policy Review, 10(1), 181–211, `https://doi.org/10.1111/sipr.12022` (institutional/group signals crystallise perceived norms into durable behaviour).
- **Why it needed LLMs / on-device AI:** An LLM drafts module-specific Tofu Clauses and zero-guilt swap scripts calibrated to the project type (e.g., lab report vs. coding repo vs. design deck) so the contract feels practical for real poly/uni deliverables rather than generic HR text.
- **Singapore hook:** Graded FYPs and group projects (and the terror of being *arrowed* or labelled a *snake/freeloader*) are the single most universal pain point across Poly, ITE, and Uni in Singapore.
- **Safety note:** Pooling across the full tutorial ($k \ge 15$) prevents deducing any 4-person teammate's vote (directly solving why v1's `project-pulse` failed). Swap scripts never require disclosing clinical details. Footer links to campus counselling, **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, and **995**.
- **Closest existing thing + how we differ:** Standard team charters (Belbin / Canvas group contracts) police freeloaders and heighten anxiety; Wobbly Tofu proves cohort goodwill first and codifies psychologically safe workload swaps.
- **Self-score 1–10:** PS 9 · W 8 · R 10 · C 9 · L 6 · B 9

---

## kucing-peek — Kucing Peek (Physical Non-Tech Reveal Box)
- **Pitch (1 line):** A cute void-deck cat acrylic box in your hall pantry or student lounge hides everyone's blind wooden-token votes behind its paws—then slides open weekly to prove the floor actually backs help-seeking, dispensing free "walk-with-you" kopi passes.
- **Summary (≤2 lines):** Zero app, zero login: students passing the pantry microwave drop a token into an opaque honesty slot and place a sticker where they *guess* the floor stands. Every Wednesday at 7pm, sliding Kucing Peek's paws open exposes the physical tower of supportive tokens and unlocks tangible help-seeking/peer-care vouchers.
- **The one flow (3–5 steps):**
  1. Mounted beside a hall pantry microwave, poly student lounge kettle, or ITE common-room table sits **Kucing Peek**—a sleek acrylic box with a calico cat covering two glass tubes with sliding paws.
  2. All week, passersby respond to one weekly card (*"If a floor-mate told you they're seeing a counsellor, would you think less of them or think it takes guts?"*): stick a dot on the visible **"Guess where this floor stands"** scale, and drop a wooden coin into one of two **fully opaque blind chutes** (nobody watching can see which slot it enters).
  3. Wednesday 7pm pantry rush: the Hall Welfare Rep / Peer Support Leader checks the hidden counter ($k \ge 15$ and $\ge 60\%$ supportive; otherwise resets with a quiet dialogue prompt), then physically slides **Kucing Peek's paws apart**.
  4. The floor sees the stark physical contrast: guess stickers bunched in the cynical middle vs. a towering transparent tube of real tokens in **"Takes guts"**.
  5. Sliding the paws open simultaneously releases a bottom tray of **"Buddy Kopi / Walk-With-You" tear-off cards** (redeemable for a shared $2 canteen drink or a silent "I'll sit with you while you book Student Care" offer, printed with campus counselling + mindline 1771 QR).
- **Wow moment (what the judge sees in the video):** A 3-second physical shot: hands slide the cartoon calico cat's paws apart on the glowing acrylic box—revealing 38 wooden tokens stacked sky-high on the *"Takes guts"* side right beside the clustered *"We guessed only 30%"* stickers—and the tray of Buddy Kopi cards clicks open underneath.
- **Character / cute factor:** **Kucing Peek** — a chubby Singapore void-deck calico cat peeking nervously over frosted acrylic until its sliding paws reveal the floor's real heart.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Students immediately grab a physical "Walk-With-You / Kopi" card to invite a peer or check in.
  - **(2) Inclusive spaces:** Permanently shifts the felt social climate of a shared physical space (hall floor, lounge, canteen corridor) every week.
  - **(3) Help-seeking as strength:** Visually makes "takes guts to seek help" the tangible, physical majority norm of the hall/lounge.
- **Barrier attacked:** **Social norms + stigma.** Turns an invisible private consensus into an unmissable physical artefact in everyday foot traffic—no app download required.
- **Everyday touchpoint:** Daily hall pantry, campus lift lobby, CCA room, or ITE/Poly student lounge (weekly Wednesday reveal cycle).
- **Behaviour we'd measure:** Weekly Buddy Kopi / Walk-With-You card take-up and redemption; QR scans to campus counselling / mindline 1771 from the box vs. a standard static poster control on another hall floor; pre/post DSS Perceived Stigma on participating floors.
- **Paper anchor:** Berkowitz, A. D. (2004), *The Social Norms Approach: Theory, Research, and Annotated Bibliography*; Perkins, H. W., & Berkowitz, A. D. (1986), *Perceiving the community norms of alcohol use among students*, `https://doi.org/10.3109/10826088609077249`; Paluck, E. L., Shepherd, H., & Aronow, P. M. (2016), *Changing climates of conflict: A social network experiment in 56 schools*, PNAS, `https://doi.org/10.1073/pnas.1514483113` (visible local peer cues reshape everyday school climate).
- **Why it needed LLMs / on-device AI:** **Not AI** (deliberately zero-tech, laser-cut acrylic + wooden tokens, <$60/box to build and deploy across halls/ITEs/polys with zero privacy-server overhead).
- **Singapore hook:** Void-deck cat mascot + hall supper/pantry culture + $2 kopitiam vouchers; works identically in ITE, Poly, JC, and Uni halls without requiring smartphones or Wi-Fi.
- **Safety note:** Blind chute architecture prevents shoulder-surfing; no names or clinical status collected; welfare rep checks minimum $k \ge 15$ and $\ge 60\%$ boomerang guard before sliding open. Tray cards carry **995**, **SOS 1767** / **CareText (9151 1767)**, and **mindline 1771**.
- **Closest existing thing + how we differ:** Ballot-bin cigarette/feedback boxes only ask one fun question; static hall posters preach facts nobody trusts. Kucing Peek puts *your own guess stickers* physically next to *your floor's hidden real votes* and triggers a physical voucher handoff.
- **Self-score 1–10:** PS 9 · W 9 · R 9 · C 10 · L 1 · B 9

---

## kopi-o-kaki — Kopi-O Kaki (Group-Chat "Drop the 'Lol'" Norm Wipe)
- **Pitch (1 line):** A steaming kopitiam mug wipes the fog off its spectacles inside your class or CCA Telegram chat to prove 15 of 16 friends wouldn't think it's cringe if you dropped the "lol"—unlocking a group-approved "No-Lol" check-in sticker.
- **Summary (≤2 lines):** Youths mask distress behind "lol I'm dying" memes because they assume their group chat will find sincerity awkward. Kopi-O Kaki runs a 30-second anonymous Mini App myth-check in the chat, reveals the true welcome rate, and unlocks a custom No-Lol sticker plus a 3-line group reply guide.
- **The one flow (3–5 steps):**
  1. Weekly in a class, CCA, or hall Telegram group, someone launches the **Kopi-O Kaki** Mini App (all votes stay inside the ephemeral Mini App, never logged in chat history).
  2. Prompt: *"If someone in this chat said 'actually having a rough week' WITHOUT adding 'lol', would you feel awkward/annoyed or genuinely glad they trusted us?"* + *"Guess how many in this chat would feel awkward."*
  3. Once $k \ge 10$ tap, Kopi-O Kaki posts one clean image card to the chat: its glasses are steamed over with **"Chat guessed: 10 of 16 would think it's awkward."** Swiping the mug wipes the steam clear: **"Reality: 15 of 16 said they'd be glad you dropped the 'lol'."**
  4. Immediately unlocks a group-specific **"No-Lol Kopi" sticker** (a warm mug meaning *"could use a real check-in / supper / quiet company"*), paired with a 3-bullet pinned **"How Our Chat Replies to a No-Lol"** mini-guide voted by the group itself.
- **Wow moment (what the judge sees in the video):** The judge watches a finger swipe fog off a cute cartoon kopi mug's spectacles inside an actual Telegram chat—transforming **"10/16 would find it cringe"** into **"15/16 actually want you to drop the 'lol'"**—and seconds later a student uses the newly unlocked No-Lol sticker and gets two warm human replies.
- **Character / cute factor:** **Kopi-O Kaki** — a round retro kopitiam ceramic mug with tiny stick legs and round glasses that fog up whenever a chat hides behind sarcasm, and sparkle clear when real norms shine through.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Gives chat members a concrete signal ("No-Lol" sticker) and an agreed 3-bullet way to respond without panic or clichés.
  - **(2) Inclusive spaces:** Transforms the everyday Telegram group chat—where youths spend hours—from a meme-only mask into a verified supportive space.
  - **(3) Help-seeking as strength:** Lowers the social cost of asking peers for real support without hiding behind humour.
- **Barrier attacked:** **Social norms + uncertainty.** Dissolves the "if I'm sincere here I'll kill the vibe" illusion AND eliminates responder freeze by giving the group its own reply etiquette.
- **Everyday touchpoint:** Daily/weekly class, CCA, clique, or hall Telegram group chats.
- **Behaviour we'd measure:** Adoption of the No-Lol sticker + response rate/warmth within 30 minutes (self-reported weekly pulse); DSS Perceived Stigma score; GHSQ informal help-seeking intention (friends).
- **Paper anchor:** Pedersen, E. R., & Paves, A. P. (2014), *Comparing perceived public stigma and personal stigma of mental health treatment seeking in a young adult sample*, Psychiatry Research, 219(1), 143–150, `https://doi.org/10.1016/j.psychres.2014.05.017`; Prentice & Miller (1993), `https://doi.org/10.1037/0022-3514.64.2.243`.
- **Why it needed LLMs / on-device AI:** An LLM synthesises the group's anonymous taps on "how I'd want my friends to reply when I drop the No-Lol sticker" (e.g., *don't fix immediately*, *jio for supper*, *DM instead of spotlighting in main chat*) into a crisp, non-identifiable 3-bullet group norm card in the group's natural register—without ever reading the group's chat messages.
- **Singapore hook:** Kopitiam mug icon + the universal Singapore youth habit of softening every real cry for help with *"lol / haha / sian max"* in Telegram chats.
- **Safety note:** The Mini App **never reads or ingests Telegram chat history or third-party messages** (fixing v1's `whisper-bot` privacy failure). Strict $k \ge 10$ lock, <60% boomerang guard, and every No-Lol guide ends with a clear peer-boundary line: *"For safety/crisis, don't carry it alone—bring in a trusted adult, **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, or **995**."*
- **Closest existing thing + how we differ:** Standard Telegram polls expose who voted or lack a guess-vs-reality reveal; v1's `kaya-cat` gamified daily mood check-ins (streak pressure). Kopi-O Kaki never tracks moods—it fixes the *chat norm* so real human check-ins happen naturally.
- **Self-score 1–10:** PS 9 · W 9 · R 10 · C 9 · L 6 · B 9

---

## blinky-katak — Blinky Katak (Collective Firefly Room Reveal)
- **Pitch (1 line):** Dim the lecture lights for 5 seconds as a lantern-holding frog syncs every phone in the room into one glowing firefly wave—proving 81% of your cohort wants to reach out but thought they were the only one, then handing the room one custom micro-script.
- **Summary (≤2 lines):** At the start of a lecture, orientation, or hall briefing, students anonymously answer a support/inclusion norm item and guess the room's percentage. Every phone glows identically in a collective wave (zero individual exposure) as the big-screen frog pond fills from the guessed 28% to the real 81%, ending in a 30-second real check-in text.
- **The one flow (3–5 steps):**
  1. Students scan a 1-second QR on a lecture/orientation slide; **Blinky Katak** asks two anonymous questions: *"Have you ever held back from checking on a quiet classmate—or asking for help yourself—because you assumed nobody else here felt that way?"* + *"Guess what % of this room says Yes."*
  2. The room screen dims for 5 seconds showing **"Room guessed: 28%"**.
  3. **Collective privacy-safe wow:** Every phone in the theatre lights up *identically* in warm amber firefly light (synced only to the room aggregate, never your personal vote!) as fireflies stream onto the projector pond, pushing the glowing gauge from 28% up to **81%**.
  4. Optional 5-word anonymous tap: *"What's the #1 thing that still makes checking in awkward?"* Within 10 seconds, Blinky Katak clusters the room's hesitation into **one custom, zero-cringe starter line** on screen (zero verbatim quotes).
  5. **30-second live action:** Before the lecture starts, students spend 30 seconds actually sending a real check-in text to a friend using their own WhatsApp/Telegram—turning the emotional high straight into behaviour.
- **Wow moment (what the judge sees in the video):** A darkened JC/Poly lecture theatre suddenly glowing with 80 warm amber phone screens pulsing together as a tiny cartoon frog's lantern swells from **28% → 81%**, followed immediately by 80 thumbs tapping out real check-in messages to friends.
- **Character / cute factor:** **Blinky Katak** — a chubby, wide-eyed Singapore forest frog holding a tiny glowing lantern that widens its eyes in delight as the pond lights up around it.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Converts the norm reveal immediately into a real 30-second check-in message sent on students' own phones.
  - **(2) Inclusive spaces:** Creates a visceral, shared cohort memory of "almost everyone in this lecture theatre cares" that sticks across the semester.
  - **(3) Help-seeking as strength:** Breaks the "I'm the only one struggling/hesitating" isolation bias in large cohorts.
- **Barrier attacked:** **Social norms + uncertainty.** Shatters pluralistic ignorance visually at room scale, then removes "what do I say?" uncertainty with one live, room-tailored opener.
- **Everyday touchpoint:** Biweekly/monthly lecture openers, JC morning civics, Poly/ITE module check-ins, and orientation/camp briefings.
- **Behaviour we'd measure:** % of attendees reporting they sent a real check-in text in the 30-second window (anonymous 1-tap exit counter); 2-week follow-up on perceived peer openness (DSS Perceived Stigma) and GHSQ scores vs. standard wellness-briefing control classes.
- **Paper anchor:** Prentice & Miller (1993), `https://doi.org/10.1037/0022-3514.64.2.243`; Schroeder & Prentice (1998), `https://doi.org/10.1111/j.1559-1816.1998.tb01365.x` (group-level exposure of pluralistic ignorance produced lasting behavioural shifts).
- **Why it needed LLMs / on-device AI:** In 10 seconds, an LLM clusters dozens of anonymous 5-word friction notes ("scared they'll say I'm kaypoh", "we aren't close enough") into the room's single dominant barrier and outputs one fresh, Singlish-natural starter tailored to that exact hesitation—paraphrased so no student's note is ever exposed verbatim.
- **Singapore hook:** Native Singapore *katak* (frog) mascot; plugs effortlessly into JC civics, Poly Freshman Orientation, and Uni mass lectures where hundreds of youths sit isolated side-by-side.
- **Safety note:** Crucial privacy rule—every phone displays the **identical aggregate glow**, so a seatmate can never deduce what you voted. Minimum $k \ge 15$ to trigger reveal; <60% boomerang guard. Exit screen includes **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, and **995**.
- **Closest existing thing + how we differ:** Slido word clouds expose awkward raw student text and stop at passive reading; Blinky Katak choreographs a privacy-preserving collective phone-light reveal and converts the peak moment into a real 30-second check-in.
- **Self-score 1–10:** PS 8 · W 10 · R 9 · C 9 · L 7 · B 8

---

## spotter-otter — Buff-Not-Bluff Otter (Sports CCA & Gym "Mental Physio" Norm Flip)
- **Pitch (1 line):** A sweatband-wearing Bishan otter wobbling under a solo barbell gets spotted by 19 mini-otters when your sports CCA proves 19 of 22 teammates rate seeing a counsellor as smart recovery, not weakness.
- **Summary (≤2 lines):** In competitive sports CCAs, gyms, and IPPT squads, youths ice a sprained ankle proudly yet hide burnout as "mental weakness." Buff-Not-Bluff Otter runs a 45-second post-training squad norm flip and triggers a 1-tap "Spotter Check" on a quiet or benched teammate.
- **The one flow (3–5 steps):**
  1. During the 2-minute post-training stretch or weekly CCA chat, the captain/welfare IC drops a **Buff-Not-Bluff Otter** link.
  2. Teammates anonymously tap: *"If a teammate saw a campus counsellor or took one mental-recovery session before IVP/SYF/POL-ITE, would you see them as weaker or smart about recovery (like physio)?"* + *"Guess how many of our 22 teammates said smart."*
  3. Once $k \ge 10$ respond, Buff-Not-Bluff Otter strains under a barbell labelled **"Squad guessed: 8 / 22"**, then **19 tiny otters rush in to spot the bar** (**"Actually: 19 / 22 rate it as smart recovery!"**).
  4. Immediately presents **"Your Spotter Move for This Week"**: tap to pick a zero-cringe check-in line for a teammate who's been quiet, injured, or benched (*"Spotter check—how's the headspace after this week's grind?"*), or privately save campus counselling / mindline 1771 under **"Mental Physio"**.
- **Wow moment (what the judge sees in the video):** One tiny otter trembling under a giant barbell labelled **"8 / 22"**—then *whoosh*, 19 cheering mini-otters pile under the bar lifting it effortlessly under **"19 / 22: Smart Recovery"** as the captain shares the squad's new Mental Physio badge.
- **Character / cute factor:** **Buff-Not-Bluff Otter** — a tiny, overly determined Bishan otter in a red sweatband who learns that the strongest lifters always call a spotter.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Normalises and prompts a concrete weekly "Spotter Check" on quiet/benched teammates.
  - **(2) Inclusive spaces:** Makes high-pressure competitive CCAs safer for athletes managing burnout, selection stress, or anxiety.
  - **(3) Help-seeking as strength:** Directly nails Outcome 3 by anchoring help-seeking in athletic recovery ("calling a spotter / mental physio"), validated by their own teammates.
- **Barrier attacked:** **Stigma ("weak-not-sick") + social norms.** Directly attacks the Singapore youth stigma dimension documented by Pang et al. (2017), reframing help-seeking via proximal teammate endorsement.
- **Everyday touchpoint:** Weekly post-training stretch / CCA Telegram chat across JC, Poly, ITE, and Uni sports & performing-arts CCAs.
- **Behaviour we'd measure:** DSS "Weak-not-sick" personal & perceived stigma items; Pang et al. (2017) social-tolerance items; weekly count of Spotter Checks sent and Mental Physio bookmark taps.
- **Paper anchor:** Pang, S., Liu, J., Mahesh, M., ... & Subramaniam, M. (2017), *Stigma among Singaporean youth: a cross-sectional study on adolescent attitudes towards serious mental illness and social tolerance in a multiethnic population*, BMJ Open, `https://doi.org/10.1136/bmjopen-2017-016432`; Eisenberg et al. (2009), `https://doi.org/10.1177/1077558709335173`; Berkowitz (2004), *The Social Norms Approach*.
- **Why it needed LLMs / on-device AI:** An LLM customises the norm scenario and Spotter Check phrasing to the exact CCA (dragonboat, floorball, dance, band, track) and season phase (pre-selection cuts, injury rehab, post-loss), avoiding generic corporate wellness copy.
- **Singapore hook:** Bishan otter mascot + Singapore's intense POL-ITE, IVP, NSG, and SYF CCA culture where students train 3–4 nights a week.
- **Safety note:** Never asks athletes to disclose injuries/diagnoses to the squad; $k \ge 10$ floor and <60% boomerang guard. Clear crisis footer: **995**, **SOS 1767** / **CareText (9151 1767)**, **mindline 1771**.
- **Closest existing thing + how we differ:** Generic athlete mental-health posters say "it's okay not to be okay" from an authority figure; Buff-Not-Bluff Otter proves *your exact squad* views mental recovery as strength and pairs it with a teammate spotter habit.
- **Self-score 1–10:** PS 9 · W 8 · R 9 · C 9 · L 6 · B 9

---

## steamy-pau — Steamy Pau (Portal "Waitroom Norm Reveal")
- **Pitch (1 line):** A shy char siew pau sitting right on your school's Canvas/POLITEMall portal lifts its bamboo steamer lid to show 91% of your schoolmates respect booking a counsellor—then opens the real booking page or a "walk-with-you" friend invite in one tap.
- **Summary (≤2 lines):** 94.1% of Singapore youths know resources exist, yet freeze at the booking button fearing schoolmates will judge them. Steamy Pau embeds a 20-second campus-specific norm reveal right inside student portals and bridges directly to campus counselling, mindline 1771, or a buddy walk-over.
- **The one flow (3–5 steps):**
  1. Weekly when checking Canvas / POLITEMall / Brightspace / hall portal, students see a tiny **Steamy Pau** peeking from a bamboo steamer ("20-sec [School] pulse").
  2. Two anonymous taps (zero clinical disclosure): *"If a schoolmate booked a campus counsellor or texted mindline 1771 before finals, how would you view them?"* (Respect / Neutral / Judge) + *"Guess what % of [School] would judge them."*
  3. **Wow moment:** Steam puffs out as the bamboo lid pops open: **"You guessed 58% of [School] would judge. Real count from 142 schoolmates this month: 91% said Respect or Neutral."**
  4. Optional 1-tap fear chip (*"Will it show on my transcript?"* / *"Not serious enough?"*) shows the verified school/mindline answer alongside the schoolmate norm for that exact worry.
  5. Two side-by-side exits: **"Take a step for me"** (1-tap jump to real campus counselling booking or mindline 1771) or **"Back a friend"** (copies a zero-cringe *"want me to walk with you to Student Care / sit with you while you text?"* message).
- **Wow moment (what the judge sees in the video):** The shy pau nervously hiding under its bamboo steamer lid beside **"You guessed: 58% judge"**, then *pffft!*—a cozy cloud of steam rises, the pau smiles warmly under **"91% of your schoolmates respect it"**, and one tap transitions straight onto the real campus counselling booking screen.
- **Character / cute factor:** **Steamy Pau** — a round, rosy-cheeked char siew pau hiding under a bamboo steamer lid that pops open with a happy puff whenever campus myths melt away.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Offers a 1-tap "walk with you to Student Care" friend invite so bystanders actively lower friction for peers.
  - **(2) Inclusive spaces:** Normalises student-care use visibly inside the everyday academic portal every student opens weekly.
  - **(3) Help-seeking as strength:** Directly attacks the exact Beyond the Label FY2025 gap (high awareness, declining help-seeking willingness) at the point of decision.
- **Barrier attacked:** **Perceived public stigma + uncertainty.** Corrects inflated perceived judgment from your own schoolmates and clears logistical myths ("does this go on my GPA/transcript?") right before the click.
- **Everyday touchpoint:** Embedded widget/link inside Canvas, POLITEMall, Brightspace, or student-union Linktrees (met multiple times a week during timetable/grade checks).
- **Behaviour we'd measure:** Click-through & completed bookings to campus counselling / mindline 1771 vs. standard static portal banner (A/B test); GHSQ professional help-seeking intention; "walk-with-you" friend-invite copy rate.
- **Paper anchor:** Eisenberg et al. (2009), `https://doi.org/10.1177/1077558709335173`; Pedersen & Paves (2014), `https://doi.org/10.1016/j.psychres.2014.05.017`; Beyond the Label FY2025 evaluation (94.1% awareness vs. declining attitudes & help-seeking willingness, cited in `hack/PROBLEM_STATEMENT.md`).
- **Why it needed LLMs / on-device AI:** A constrained, retrieval-grounded LLM answers student-specific practical doubts ("what happens in a 1st poly Student Care chat?", "how do I tell a friend I'll walk with them without sounding intense?") strictly from verified campus/mindline FAQs—zero therapy, zero hallucination.
- **Singapore hook:** Dim sum bamboo steamer pau + native integration into Singapore IHL portals (POLITEMall, Canvas, Brightspace) and Student Care / mindline 1771 pathways.
- **Safety note:** Zero personal or clinical data stored; campus-level aggregation ($k \ge 30$); <60% boomerang guard. Never impersonates mindline or Student Care—explicitly hands off to real human services (**mindline 1771**, **SOS 1767** / **CareText 9151 1767**, **995**).
- **Closest existing thing + how we differ:** v1's `Parrot First` rehearsed the wording of a first message; Steamy Pau sits *upstream* at the portal, using live schoolmate norm proof to break the stigma wall that stops students from even clicking "Book".
- **Self-score 1–10:** PS 9 · W 8 · R 9 · C 9 · L 6 · B 9

---

## kepoh-hornbill — Kepoh Hornbill (Monday Campus-Commute Norm Boarding Pass)
- **Pitch (1 line):** On your Monday MRT/shuttle ride to campus, a lanyard-wearing hornbill prints a "Myth vs. Reality" campus boarding pass proving 84% of your schoolmates actually welcome a quiet peer reaching out—paired with one tiny inclusion dare for today.
- **Summary (≤2 lines):** Every Monday morning commute, verified campus students answer one 15-second inclusion guess-and-vote. Kepoh Hornbill reveals the real school-wide count, flips it into a comfort-calibrated micro-inclusion dare for the day, and adds each completed action as a feather to a live campus flock.
- **The one flow (3–5 steps):**
  1. Monday 8am on the MRT/campus shuttle (lock-screen widget or shuttle QR, verified by `.edu.sg` domain with zero identity stored), **Kepoh Hornbill** asks: *"At [Your School] today: if a classmate sitting alone looked overwhelmed, would you welcome them asking to join your table/study bench? Guess what % of [School] said Yes."*
  2. Once the school passes $k \ge 30$ morning votes, Kepoh Hornbill prints an animated thermal **Campus Norm Boarding Pass**: **"You guessed: 34%. Real [NP / ITE Central / NUS] count this morning: 84% say Yes."**
  3. Flipping the pass reveals **Today's 1-Minute Inclusion Dare**, matched to your chosen shyness tier (*Low:* hold a lift / offer a quiet nod; *Mid:* leave an open chair + "eh join us"; *High:* text a quiet coursemate *"surviving Week 7?"*).
  4. Tapping **"Did it today"** adds an anonymous bright feather to the live campus hornbill flock counter (*"312 quiet inclusion acts across campus today"*), reinforcing a visible descriptive norm of kindness in action.
- **Wow moment (what the judge sees in the video):** On a shaking MRT screen, a cheeky hornbill spits out a crisp EZ-Link-style boarding pass where **"34% guessed"** peels away to **"84% of your campus today"**—and tapping "Did it" launches a glowing feather into a real-time campus flock counter.
- **Character / cute factor:** **Kepoh Hornbill** — a cheeky Singapore Oriental Pied Hornbill wearing a campus lanyard and EZ-Link card who loves exposing how much nicer your schoolmates secretly are than you think.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Translates the morning norm boost into one concrete, low-friction inclusion or check-in act during the actual school day.
  - **(2) Inclusive spaces:** Live flock counter makes daily peer inclusion visible across the campus—proving people aren't just *saying* they're inclusive, they're doing it today.
- **Barrier attacked:** **Social norms + uncertainty.** Attacks the "everyone on campus is too busy/closed-off to welcome me" perception and gives shy youths an exact, low-awkwardness step.
- **Everyday touchpoint:** Weekly Monday-morning MRT / campus-shuttle commute across ITE, JC, Poly, and Uni.
- **Behaviour we'd measure:** Weekly verified self-reported completion of micro-inclusion dares; campus belonging & DSS Perceived Stigma pre/post over a 4-week term; retention rate of Monday riders.
- **Paper anchor:** Tankard, M. E., & Paluck, E. L. (2016), *Norm Perception as a Vehicle for Social Change*, `https://doi.org/10.1111/sipr.12022` (combining statistical peer-norm summary with visible institutional/collective action cues); Dempsey et al. (2018), `https://doi.org/10.3389/fpsyg.2018.02180`.
- **Why it needed LLMs / on-device AI:** An LLM generates fresh, campus-calendar-synced Monday norm questions and calibrates micro-inclusion dares to 3 comfort tiers + local campus settings (canteen, shuttle queue, lab, library) so dares never feel repetitive or forced.
- **Singapore hook:** Iconic Singapore Oriental Pied Hornbill + MRT/campus shuttle morning commute + EZ-Link boarding pass aesthetic.
- **Safety note:** Domain-only verification (`.edu.sg`) with zero personal data or location tracking; $k \ge 30$ school threshold and <60% boomerang guard. Quiet help tab links to campus counselling, **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, and **995**.
- **Closest existing thing + how we differ:** v1's `sunday-mrt` focused on solo worry-dumping; Kepoh Hornbill turns the shared campus commute into a proximal school-norm correction engine that drives real face-to-face inclusion on campus.
- **Self-score 1–10:** PS 8 · W 8 · R 9 · C 9 · L 6 · B 8

---

## kaya-capy — Kaya Capy (Weekly CCA / Hall "Open-Seat Pact" Icebreaker)
- **Pitch (1 line):** A chill capybara balances a wobbling slice of kaya toast until your CCA or hall floor discovers 19 of 22 peers actually want someone to include a quiet classmate—then locks in one tiny weekly habit the room tracks together.
- **Summary (≤2 lines):** Built for the 3-minute opening of weekly CCA sessions, hall floor meetings, or Peer Support Leader circles, Kaya Capy turns pluralistic ignorance around *including peers returning from MH leave or eating alone* into a student-voted micro-habit that the group checks back on next week.
- **The one flow (3–5 steps):**
  1. At a weekly CCA/hall/mentorship huddle, the student leader opens **Kaya Capy** on a shared screen or phone circle.
  2. Everyone anonymously votes on a real inclusion tension (*"A classmate just returned after a 2-week mental-health break and sits alone. Would inviting them to supper feel intrusive or genuinely welcomed?"*) and guesses how many in the room said *intrusive*.
  3. **Wow moment:** Kaya Capy's toast wobbles wildly under **"Room guessed: 14 of 22 think it's intrusive"**, then *plops* perfectly flat on its head: **"Actually: 19 of 22 said they'd want an invite!"**
  4. Immediately, the room votes on **ONE concrete micro-habit** for the coming week (e.g., *"Always leave 1 open chair at CCA supper"* or *"Send a no-pressure meme to anyone absent 2 sessions"*).
  5. Next week's 10-second opener shows how many anonymous taps confirmed *"saw or did our Open-Seat habit this week"*—turning one reveal into a compounding behavioural loop.
- **Wow moment (what the judge sees in the video):** The deadpan capybara's kaya toast teetering at a 45-degree angle beside **"14/22 think reaching out is intrusive"**, then snapping flat with a tiny *ding!* as **"19/22 would want the invite"** appears—followed by the room voting on its weekly Open-Seat habit.
- **Character / cute factor:** **Kaya Capy** — a blissfully calm capybara balancing a buttered kaya toast slice on its head whose toast stability visually mirrors how close the room's guess is to reality.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Students execute one specific, self-chosen inclusive habit each week instead of vague "be kind" advice.
  - **(2) Inclusive spaces:** Directly targets the hardest inclusion gap in `PROBLEM_STATEMENT.md`—welcoming peers with MH challenges or returning from MC/leave without making it weird.
- **Barrier attacked:** **Social norms + uncertainty.** Corrects the false belief that reaching out to a struggling/quiet peer is "kaypoh or intrusive," and converts the reveal into a shared weekly routine.
- **Everyday touchpoint:** Weekly 3-minute opener in CCAs, MOE/IHL Peer Support Leader circles, hall floor meetings, and poly mentorship classes.
- **Behaviour we'd measure:** Weekly anonymous self-reported execution of the group's chosen inclusive habit; Social Distance / Social Tolerance scale (Pang et al., 2017); DSS Perceived Stigma change across 4 weeks.
- **Paper anchor:** Schroeder & Prentice (1998), `https://doi.org/10.1111/j.1559-1816.1998.tb01365.x` (peer-group discussion exposing pluralistic ignorance changes subsequent behaviour); Paluck, Shepherd, & Aronow (2016), `https://doi.org/10.1073/pnas.1514483113` (peer-led social-norm rituals measurably shift school inclusion climates); Pang et al. (2017), `https://doi.org/10.1136/bmjopen-2017-016432`.
- **Why it needed LLMs / on-device AI:** An LLM generates weekly non-repetitive inclusion dilemmas tailored to that group's context (e.g., returning from LOA, ITE-to-Poly transition awkwardness, quiet Year 1 freshies) and distills anonymous student habit ideas into 3 concrete, non-cringe weekly pact choices.
- **Singapore hook:** Kaya toast + capybara (hugely viral among Singapore Gen Z) + ready-made distribution via MOE Peer Support Leaders and IHL CCA ExCos.
- **Safety note:** Never names or singles out a real absent classmate in prompts (all prompts stay general/hypothetical); $k \ge 10$ floor and <60% boomerang guard. Includes **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, and **995**.
- **Closest existing thing + how we differ:** v1's `first-three-cards` trained solo responder lines; Kaya Capy shifts the *entire room's inclusion norm* and closes the weekly habit loop so inclusion becomes visible every session.
- **Self-score 1–10:** PS 9 · W 8 · R 9 · C 10 · L 6 · B 9

---

## tray-truth — Tray-Return Chick (Canteen Tabletop "2-Tap Truth" Coaster + Live Tally)
- **Pitch (1 line):** While eating at the school canteen, tap an NFC/QR tabletop coaster to guess how many students at this canteen would welcome a friend opening up—watch a grumpy chicken-rice chick hatch into a cheering flock, and flip your coaster to signal a no-pressure "okay to sit / chat" zone.
- **Summary (≤2 lines):** Combines a daily campus canteen touchpoint with live campus-specific social-norms correction: students guess the campus norm in 10 seconds, see the real canteen-wide tally (e.g., "87% here today would listen without judging"), and get a concrete next action—either flipping the coaster to welcome company or texting a friend they've been meaning to check on.
- **The one flow (3–5 steps):**
  1. Sitting at a Poly/ITE/Uni canteen or JC recess table, a student scans/taps the cute **Tray-Return Chick** NFC/QR coaster stuck to the table corner.
  2. One 10-second prompt: *"If an acquaintance from class sat down and admitted they're struggling with anxiety/burnout, would you listen without judging?"* + *"Guess what % of students eating at [Canteen Name] today said Yes."*
  3. **Wow moment:** On screen, a nervous eggshell labelled **"You guessed: 42%"** cracks open—out pops a cheering chick surrounded by **87% of today's canteen voters** (*"87% at Koufu / Food Club today have your back"*).
  4. Immediately offers two concrete actions: **(a) Physical inclusion:** spin the table's reversible clip to the warm yellow chick side (*"Chill to sit here / quiet lunch buddy welcome"*) or **(b) Reach out:** tap one ready Singlish lunch-jio text to invite a classmate who's been eating alone.
- **Wow moment (what the judge sees in the video):** One phone tap on a cute canteen table coaster cracks an animated eggshell from **"42% guessed"** into **"87% at this canteen right now"**, and the student smoothly flips the physical clip on the table while sending a *"eh join me at Koufu?"* text.
- **Character / cute factor:** **Tray-Return Chick** — a plump little cartoon chick wearing a tiny green hawker-tray apron that hatches out of a sceptical eggshell whenever students discover how warm their own canteen actually is.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Drives immediate real-world lunch invites to isolated classmates.
  - **(2) Inclusive spaces:** Turns lonely canteen tables into visibly welcoming, norm-backed campus spaces.
- **Barrier attacked:** **Social norms + uncertainty.** v1's `chope-a-seat` tissue pack struggled because students felt too *paiseh* to flip it when they assumed nobody else was welcoming; Tray-Return Chick fixes that exact upstream norm barrier first by proving 87% of the canteen is on board.
- **Everyday touchpoint:** Daily lunch/recess at campus canteens (ITE food courts, Poly Koufu/Food Club, JC canteens, Uni deck/UTown).
- **Behaviour we'd measure:** Daily coaster taps + % clicking the lunch-jio message opener; observational count of yellow-flipped seats used per week vs. a tissue-pack-only control canteen; pre/post campus belonging & DSS Perceived Stigma.
- **Paper anchor:** Berkowitz (2004/2005), *The Social Norms Approach*; Eisenberg et al. (2009), `https://doi.org/10.1177/1077558709335173`; Dempsey et al. (2018), `https://doi.org/10.3389/fpsyg.2018.02180`.
- **Why it needed LLMs / on-device AI:** Lightly LLM-assisted (optional): generates rotating daily canteen prompts and ultra-natural lunch-jio openers tailored to the campus canteen name and time of semester; core mechanic works even without an LLM if deployed ultra-lean.
- **Singapore hook:** Singapore canteen tray-return culture + iconic campus food courts (Koufu, UTown, ITE food courts) + solves the "too *paiseh* to eat alone or invite someone" daily student moment.
- **Safety note:** Canteen-wide aggregate only ($k \ge 25$ rolling 48h window); zero personal data; <60% boomerang guard. Quiet footer provides **mindline 1771**, **SOS 1767** / **CareText (9151 1767)**, and **995**.
- **Closest existing thing + how we differ:** Explicitly upgrades v1's `chope-a-seat` / `chope-table` (which relied purely on a passive reversible tissue pack) by pairing it with a live proximal canteen norm reveal that removes the *paiseh* hesitation to signal openness.
- **Self-score 1–10:** PS 8 · W 8 · R 9 · C 9 · L 4 · B 9

---

## myth-mynah — Myth Mynah (Pre-Exam / Results-Day Cohort Reality Check)
- **Pitch (1 line):** During exam and results weeks, a noisy Javan mynah catches your catastrophic guess ("everyone else is coping fine and thinks I'm weak for panicking"), reveals that 16 of 20 cohort-mates feel the exact same way and back asking for help, and triggers a 1-tap study-break buddy check.
- **Summary (≤2 lines):** Pluralistic ignorance spikes hardest during Singapore's exam and results weeks—when everyone projects calm while spiralling privately. Myth Mynah runs a 30-second cohort norm check across a JC/Poly/ITE/Uni batch and turns the relief into a real peer check-in or counsellor step.
- **The one flow (3–5 steps):**
  1. Triggered automatically on high-pressure Singapore student calendar days (Common Tests, Prelims, FYP submissions, O/A-Level or GPA release week) via class/CCA/student-council link.
  2. Two anonymous 10-second taps: *"Honestly: if a friend told you they felt overwhelmed before/after results and wanted to talk to someone, would you look down on them or respect them?"* + *"Guess what % of our cohort feels totally fine and thinks needing help is weak."*
  3. **Wow moment:** **Myth Mynah** squawks loudly holding a fake "EVERYONE ELSE IS FINE" megaphone—then *drops it* as real cohort feathers rain down: **"You guessed 62% think needing help is weak. Reality across 88 batchmates today: 89% respect asking for help—and 76% admit they've felt overwhelmed this week too."**
  4. Immediately pivots to two actions: **"Text a batchmate you haven't heard from today"** (3 zero-cringe post-paper/results-day check-in lines) OR **"Talk to a human today"** (1-tap campus counsellor / mindline 1771 / SOS 1767).
- **Wow moment (what the judge sees in the video):** The cheeky black Javan mynah strutting with a tiny "100% FINE" cardboard megaphone, tripping over it as **"89% of your batch respects asking for help"** bursts across the screen—and an instant switch to a real *"bro how was the paper—kopi later?"* check-in.
- **Character / cute factor:** **Myth Mynah** — Singapore's iconic loudmouth void-deck Javan mynah who loudly parrots the fake "everyone else is coping" myth until your own batch proves it wrong and it sheepishly tucks its wings.
- **PS outcomes hit:**
  - **(1) Concrete respectful action:** Prompts timely, respectful post-paper and results-day peer check-ins instead of toxic "what did you get?" comparisons.
  - **(2) Inclusive spaces:** Deflates kiasu comparison culture across the entire batch during peak stress weeks.
  - **(3) Help-seeking as strength:** Directly normalises talking to a counsellor or mindline 1771 when grades/results hit hard.
- **Barrier attacked:** **Social norms + stigma.** Dismantles peak-stress pluralistic ignorance ("everyone else is effortlessly fine; needing help means I failed").
- **Everyday touchpoint:** Recurring seasonal high-risk touchpoint (every test week, submission crunch, and GPA/exam results week—6–8 times a year across JC, Poly, ITE, Uni).
- **Behaviour we'd measure:** # of post-paper/results-day check-ins initiated (1-tap share clicks); clicks to campus counselling / mindline 1771 during results week; pre/post DSS Perceived Stigma and GHSQ scores across exam fortnight.
- **Paper anchor:** Prentice & Miller (1993), `https://doi.org/10.1037/0022-3514.64.2.243`; Pedersen & Paves (2014), `https://doi.org/10.1016/j.psychres.2014.05.017`; Griffiths et al. (2004), `https://doi.org/10.1192/bjp.185.4.342` (DSS Personal vs. Perceived stigma measurement).
- **Why it needed LLMs / on-device AI:** An LLM adapts the norm prompt and check-in openers to the exact milestone (e.g., *pre-paper panic* vs. *post-results numbness* vs. *FYP defence week*) and filters/synthesises optional anonymous 1-line "what I wish a friend would text me on results day" responses into 3 non-identifiable check-in templates for the batch.
- **Singapore hook:** Singapore's unmistakable Javan mynah + exam/GPA/results-day kiasu pressure where peer check-ins matter most and comparison stigma is highest.
- **Safety note:** Batch-level aggregation ($k \ge 20$); never asks for grades or clinical status; <60% boomerang guard. Prominent results-day crisis safety strip: **995** (emergency), **SOS 1767** / **SOS CareText (WhatsApp 9151 1767)**, and **mindline 1771**.
- **Closest existing thing + how we differ:** v1's `grade-kopi` and `Worry Bird` were solo self-soothing tools; Myth Mynah breaks the *collective batch illusion* during exam/results weeks and drives peer-to-peer check-ins + real help-seeking.
- **Self-score 1–10:** PS 8 · W 8 · R 10 · C 9 · L 6 · B 9

---

## My top 2 and why
1. **Blur Sotong (`blur-sotong`)** — Hits all 3 official PS outcomes inside the single cleanest weekly everyday touchpoint (the first 60 seconds of any JC/Poly/ITE/Uni tutorial or CCA), delivers an unforgettable 3-second visual wow moment (ink cloud blasting clear from 6/20 to 18/20), pairs airtight privacy ($k \ge 10$ + boomerang guard + paraphrased phrasebook) with Prentice & Miller (1993) + Schroeder & Prentice (1998), and turns the reveal straight into a pinned room pact and real check-ins.
2. **Corporal Hamster (`corporal-hamster`)** (narrowly ahead of **Wobbly Tofu** and **Kucing Peek**) — Targets Singapore's highest-stigma, lowest-help-seeking group (NSFs and male Poly/ITE/Uni squads) with a 2025 experimental paper anchor specifically on men's help-seeking & pluralistic ignorance (Bye, Måseidvåg & Harris, 2025, *Sex Roles*), hilarious helmet-drop visual charm, and immediate zero-cringe "Bro-Code" peer check-in + private mindline 1771 action.
