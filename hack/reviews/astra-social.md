# Social and peer support review

**Correction for all ten pitches.** Remove the retired IMH number (6389 2222) from every demo, script and printed card. IMH’s temporary forwarding ended in September 2025. MOH distinguishes SOS crisis support, national mindline for mental health support, and emergency departments for immediate psychiatric help. For a life-threatening medical emergency, SCDF’s ambulance number is 995. MINDEF confirms the SAF counselling number in the three NS pitches. [IMH retirement notice](https://www.nhghealth.com.sg/imh/about-us/news/imh-discontinues-its-mental-health-helpline-number-with-the-launch-of-national-mindline-1771) · [MOH services](https://www.moh.gov.sg/seeking-healthcare/find-a-facility-or-service/mental-health-services/) · [SCDF](https://www.scdf.gov.sg/home/about-scdf/emergency-medical-services) · [MINDEF](https://www.mindef.gov.sg/contact-us/)

**Data boundary.** The brief requires no personal data. Use fictional people and simulated accounts for demos that would otherwise need identifiers. In a live bot, Telegram delivers private messages and user identifiers to the bot. Group Privacy Mode also permits replies and service messages, and bot admins receive ordinary group messages. For any later pilot involving minors, explain who sees each input in age-appropriate language and make participation genuinely voluntary. Consent from a group admin or a friend does not establish consent from the person described. [Telegram bot features](https://core.telegram.org/bots/features#privacy-mode) · [Telegram FAQ](https://telegram.org/faq) · [Singapore PDPC guidance on minors, chapter 7](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Advisory-Guidelines/AG-on-Selected-Topics/Advisory-Guidelines-on-the-PDPA-for-Selected-Topics-4-Oct-2021.pdf)

## otter-ear

- **1. Exists.** HAILEY already suggests edits as a supporter drafts a reply. OtterEar’s contribution is letting a student choose and edit a Singlish response to a friend. [University of Washington’s HAILEY demo](https://news.cs.washington.edu/2023/01/23/with-hailey-researchers-demonstrate-how-ai-can-lend-a-helping-hand-for-mental-health-support/)
- **2. Paper.** Sharma et al. (2023), *Nature Machine Intelligence*, is correctly cited. The underlying empathy dimensions are emotional reactions, interpretations and explorations. Label “validation” and “gentle question” as adapted coaching prompts. Crisis recognition and performance in Singlish require separate evidence. [HAILEY paper](https://doi.org/10.1038/s42256-022-00593-2) · [Original empathy framework](https://aclanthology.org/2020.emnlp-main.425/)
- **3. Stats.** In the 300-person TalkLife trial, 19.6% was the relative increase in an automated expressed-empathy score. The 38.9% figure was for supporters who reported difficulty writing responses. Neither measures whether a friend felt helped. [Authors’ manuscript, Fig. 2](https://behavioral-data.github.io/resources/pubpdfs/sharma2023human.pdf#page=17)
- **4. Safety.** A friend can be identifiable from a paraphrase. Replace paste/forward with a fictional scenario selector and the user’s own practice draft. Make urgent-help guidance reachable manually even when the model misses a cue. Remove “catches crisis cues instantly.”
- **5. FLAG.** Keep Singlish draft coaching with fictional context and an always-available help card.

## jio-pigeon

- **1. Exists.** Fabriq already reminds people to contact friends and suggests conversation starters. Asking the sender to predict appreciation before showing the research is the distinct interaction. [Fabriq](https://apps.apple.com/us/app/fabriq-stay-in-touch/id1460143202)
- **2. Paper.** Liu, Rim, Min & Min, *Journal of Personality and Social Psychology* (online 2022, issue 2023), found that senders underestimated appreciation on average, especially for more surprising outreach. The finding cannot predict how a named friend will respond. [Paper](https://doi.org/10.1037/pspi0000402)
- **3. Stats.** The authors report 13 experiments and over 5,900 participants. A jump from the user’s 3/10 guess to a supposed recipient score has no empirical basis. Show the group finding in words and label the demo reply as scripted. [Authors’ account](https://www.post-gazette.com/news/health/2022/07/23/friendship-relationships-connection-pitt-peggy-liu/stories/202207240020/)
- **4. Safety.** Nicknames paired with bunk or class memories can identify others. Let users think of someone privately, choose a generic memory prompt and skip contact. Keep names and tags out of the bot and model.
- **5. FLAG.** Keep the prediction prompt and remove the invented friend score and stored contact list.

## kaya-cat

- **1. Exists.** Pengu already lets friends raise a pet together. The specific addition is a whole group celebrating one voluntarily shared win inside its existing chat. [Pengu](https://play.google.com/store/apps/details?id=com.slay.pengu)
- **2. Paper.** Gable et al. (2004), *Journal of Personality and Social Psychology*, studied sharing good news and enthusiastic responses. The studies linked these behaviours to positive affect and close-relationship well-being. They did not establish better class cohesion or validate mood surveillance. [Paper](https://doi.org/10.1037/0022-3514.87.2.228)
- **3. Stats.** The three taps, two buddies and two distress taps in 48 hours are design choices. No source supports the escalation threshold or “nearly every” local student group using Telegram.
- **4. Safety.** In a small group, the timing of a buddy DM can reveal who tapped. A buddy’s opt-in covers only the buddy. Drop mood histories, automatic alerts and a pet that looks neglected when members abstain. Let the student choose whether to request a named friend’s help.
- **5. FLAG.** Keep the shared-win pet and remove automatic disclosure of distress.

## rehearsal-kopi

- **1. Exists.** NTU already offers its students generative-AI peer-support roleplay in the Empathy App for Psychological First Aid. Kognito also simulates speaking with a distressed college peer. The defensible difference is a brief Singlish rewind immediately before a real conversation. [NTU](https://blogs.ntu.edu.sg/wellbeing/learn-psychological-first-aid/) · [Kognito](https://kognito.com/solution/at-risk-for-college-students/)
- **2. Paper.** Morgan, Ross & Reavley (2018), *PLOS ONE*, reviewed Mental Health First Aid courses. Confidence improved and trainees reported a small increase in help provided at follow-up. The quality of that help remained unclear. The review did not evaluate this roleplay or its scoring. [Paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0197102)
- **3. Stats.** The 18 trials and 5,936 participants are correct. Twelve hours describes a standard adult course. Ninety seconds and four turns are prototype choices with no established equivalence. [Review](https://doi.org/10.1371/journal.pone.0197102) · [Standard course](https://www.mhfa.com.au/our-courses/adults-supporting-adults/standard-mental-health-first-aid)
- **4. Safety.** Use fictional text scenarios and reviewed tips. Voice recordings or details about actual peers defeat the no-personal-data brief. Drop numerical competency scores and any suggestion that a real friend will open up after the “right” line. Give the learner a clear route to adult or emergency help.
- **5. FLAG.** Position it as a short rehearsal beside NTU’s existing training and drop competency claims.

## chope-a-seat

- **1. Exists.** Oregon State piloted an almost identical reversible “sit with me / prefer to sit alone” sign. It ended because the signs kept disappearing. A student carrying their own tissue pack addresses that specific problem and fits Singapore canteens. [Oregon State’s pilot and closure note](https://guides.library.oregonstate.edu/c.php?g=1455565&p=11303294)
- **2. Paper.** Sandstrom & Dunn (2014), *Personality and Social Psychology Bulletin*, found students reported greater happiness and belonging on days they interacted with more classmates. The association supports testing the invitation. It does not establish that the packet reduces loneliness. [Paper](https://doi.org/10.1177/0146167214529799)
- **3. Stats.** The 20-second arrival is a staged demo beat. “Loneliest everyday moment” lacks local evidence. A campus pilot could count, without names, how often people understand each side.
- **4. Safety.** Print words and icons on both sides. Ask before sitting or chatting, allow either person to decline, and avoid implying the holder controls other public seats. Use consenting actors and keep bystanders out of frame.
- **5. KEEP.** The portable tissue pack addresses a documented failure of a comparable campus pilot.

## secret-kueh

- **1. Exists.** Valid already offers positive anonymous polls about classmates. Secret Kueh adds public Friday cards and free-text Singlish messages. Free text also creates the main abuse channel. [Valid, Singapore App Store](https://apps.apple.com/sg/app/valid-compliment-classmates/id6755367062)
- **2. Paper.** Kumar & Epley, *Journal of Experimental Psychology: General* (online 2022, issue 2023), found that givers underestimated the positive impact of acts of kindness. The experiments provide no evidence about anonymous class broadcasts, adolescent bullying or AI moderation. [Paper](https://doi.org/10.1037/xge0001271)
- **3. Stats.** No moderation accuracy or false-negative rate is supplied. A single successfully blocked insult demonstrates one example. Five days is a design choice.
- **4. Safety.** Inside jokes, outing and coordinated exclusion can all look complimentary. A recipient cannot undo a screenshot by hiding a card. The FTC specifically challenged NGL’s claims about AI moderation. Distress submitted privately must never enter the group queue. [FTC case](https://www.ftc.gov/legal-library/browse/cases-proceedings/ngl)
- **5. KILL.** An unvalidated filter decides which anonymous, named messages reach an entire class, including minors.

## quiet-beacon

- **1. Exists.** notOK pioneered a single button that alerts trusted contacts. Signal & Support prepares a message for a trusted person. Quiet Beacon adds a choice among three everyday requests and lets one friend acknowledge it. [notOK founders’ description](https://solve.mit.edu/solutions/10066) · [Signal & Support](https://apps.apple.com/md/app/signal-support/id6758867206)
- **2. Paper.** Coan & Sbarra (2015), *Current Opinion in Psychology*, review Social Baseline Theory. Access to familiar people may reduce perceived risk and effort. A change in cognitive load after sending a widget notification is untested. [Paper](https://doi.org/10.1016/j.copsyc.2014.12.021)
- **3. Stats.** Three to five friends and a ten-minute vent are design choices. A meme arriving in ten seconds is a scripted outcome. An acknowledgement cannot guarantee follow-through.
- **4. Safety.** Individual approval for each invite, an expiring request, discreet lock-screen text and a visible “no reply yet” state protect the sender. Let friends decline. Keep direct help visible regardless of who acknowledges. Use simulated identities in the demo.
- **5. KEEP.** The sender can request one specific, low-pressure action without disclosing a private story.

## mugger-bonfire

- **1. Exists.** Focusverse already synchronises a timer and ambience among friends without video. Forest also supports group planting. The closing worry-ember ritual is the meaningful difference. [Focusverse shared sessions](https://focusverse.io/features/shared-sessions/) · [Forest](https://forestapp.cc/)
- **2. Paper.** Hobson et al. (2018), *Personality and Social Psychology Review*, organise ritual research around emotion, performance goals and social connection. The review supplies a rationale for a closing ritual. It never tested a study timer or worry disposal with friends. [Paper](https://doi.org/10.1177/1088868317734944)
- **3. Stats.** Two to six participants, 25 minutes of study, five words and 30 seconds of reflection are product settings. No outcome data are supplied.
- **4. Safety.** An ember can disappear on screen after other participants have read or captured it. Keep words on the author’s device, broadcast only an animation, allow a blank ember, and avoid revealing when a student changes tabs. Provide a private help link independently of keywords.
- **5. FLAG.** Keep the closing ritual, make worry text local, and drop public focus monitoring.

## project-pulse

- **1. Exists.** TeamRetro already offers energy, weather and psychological-safety check-ins plus AI-generated summaries and proposed actions. Telegram delivery for student teams is a modest change. [TeamRetro check-ins](https://help.teamretro.com/article/395-check-in-check-out-questions) · [AI features](https://help.teamretro.com/article/445-ai-features)
- **2. Paper.** Edmondson (1999), *Administrative Science Quarterly*, found an association between team psychological safety and learning behaviour in 51 manufacturing-company teams. The study did not test anonymous input, LLM mediation or workload allocation among students. [Paper](https://doi.org/10.2307/2666999) · [Full text](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Leadership/Edmondson_1999_Psychological_safety.pdf)
- **3. Stats.** Three respondents offer no anonymity guarantee. The 55% battery is an illustrative self-rating average, with no validated interpretation as team burnout. “One of the biggest” local anxiety triggers is unsourced.
- **4. Safety.** “Blocked on backend” identifies the only backend developer even after names disappear. Requiring everyone to submit pressures the last holdout. A safer workload poll would use optional, preset team actions and let each person volunteer for a task. A crisis disclosure must never be summarised to peers.
- **5. KILL.** The promised privacy fails in the pitch’s own example, and existing tools already supply the check-in and AI summary.

## kampong-jar

- **1. Exists.** A published classroom study describes paired happiness jars and worry boxes, anonymous slips, and some classes reading slips aloud. The Sunday bunk or hall setting and biscuit tin are local adaptations. [School study](https://doi.org/10.1080/01425692.2024.2362821)
- **2. Paper.** Rimé (2009), *Emotion Review*, reviews why emotional experiences prompt social sharing and its interpersonal and collective consequences. It does not establish that a compulsory anonymous circle validates distress or builds resilience. [Paper](https://doi.org/10.1177/1754073908097189)
- **3. Stats.** Three minutes and the three-yellow-to-one-blue draw are untested choices. A weekly random draw can leave a serious disclosure unread.
- **4. Safety.** Identical pens leave handwriting and circumstances recognisable. A commander-led circle makes passing conspicuous. Reading an acute disclosure aloud exposes the author while anonymity can prevent private follow-up. Use optional, prescreened practical requests and a separate, directly staffed route for urgent concerns.
- **5. KILL.** A compulsory anonymous draw can both expose a distressed student and delay help.

| slug | verdict | one-line reason |
|---|---|---|
| otter-ear | FLAG | Keep the Singlish draft coach, use fictional scenarios and remove the crisis-detection promise. |
| jio-pigeon | FLAG | The research supports a group-level surprise effect. Remove the predicted friend score and stored names. |
| kaya-cat | FLAG | Celebrate shared wins and let members choose whether to disclose distress. |
| rehearsal-kopi | FLAG | NTU already offers AI practice. Pitch the short rewind and drop competency scoring. |
| chope-a-seat | KEEP | A personal tissue pack addresses the missing-sign problem that ended a comparable campus pilot. |
| secret-kueh | KILL | An AI filter cannot justify broadcasting anonymous free text about minors to classmates. |
| quiet-beacon | KEEP | Choosing a specific kind of company adds value to the trusted-contact button. |
| mugger-bonfire | FLAG | Group timers already exist. Keep worry text private and the closing ritual optional. |
| project-pulse | KILL | A unique project role identifies its owner even after the AI removes names. |
| kampong-jar | KILL | A compulsory anonymous draw can expose the writer or leave an urgent note unread. |
