# Review of the ten LLM-native ideas

**All ten proposals carry a retired IMH helpline.** Remove the legacy entry and retain the existing national mindline contact, [1771](tel:1771?oai_link_source=model_response_hotline). Keep a visible human-help option that works even when the model misses distress or the student declines to enter text. Use each service's published contact channel. [IMH service transition](https://www.channelnewsasia.com/singapore/national-mindline-1771-mental-health-helpline-textline-5188686)

The brief requires a demo without personal data. Use fictional student text, staged images, and original or licensed voices. Deleting an input after processing still leaves questions about collection, third-party processing, and logs, especially for students under 18. Any live privacy promise needs a verified data flow. [Singapore PDPC guidance on minors](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Advisory-Guidelines/AG-on-Selected-Topics/Advisory-Guidelines-on-the-PDPA-for-Selected-Topics-4-Oct-2021.pdf?la=en)

Across the ten entries, self-scores, scripted clock times and generation times are illustrative. None is a measured result for a Singapore prototype. Product comparisons use documented features. Reliability would require hands-on testing.

## otter-narrator

- **1. Prior art.** Rosebud already accepts voice journals and gives spoken replies. Charlie Holtz demonstrated documentary-style AI narration of everyday life in 2023. The distinctive step is the student coaching the otter’s protagonist in their own words. [Rosebud](https://help.rosebud.app/tools-for-growth/voice-journaling) · [Documentary prototype](https://arstechnica.com/information-technology/2023/11/unauthorized-david-attenborough-ai-clone-narrates-developers-life-goes-viral/)
- **2. Paper.** Kross et al. (2014, JPSP) found less distress during social-evaluative tasks when participants used their name or non-first-person language in their own reflections. Hearing an AI explain a supposed thinking error changes the intervention. [Study](https://pubmed.ncbi.nlm.nih.gov/24467424/)
- **3. Numbers.** Seven studies, 585 participants in total. Three-second generation and 15-second narration are demo targets. The “4 hours of sleep” in the example never appeared in the student's input.
- **4. Safety.** Let the student correct the transcript and approve the retelling. Use an original otter voice and nickname. Avoid celebrity imitation, invented facts, and judgments about what others think.
- **5. FLAG.** Keep the self-coaching question. Replace the interpretation of a “hidden cognitive leap” with a retelling the student verifies.

## tipex-hamster

- **1. Prior art.** Mental Health America already offers guided thought reframing. Grammarly already suggests sentence-level tone rewrites. Dragging tape over a selected phrase is a tangible difference, although the underlying rewrite is familiar. [Overcoming Negative Thoughts](https://screening.mhanational.org/diy/overcoming-negative-thoughts/) · [Grammarly](https://support.grammarly.com/hc/en-us/articles/10674801783309-How-do-Grammarly-s-tone-suggestions-work)
- **2. Papers.** Both Sharma citations match. ACL 2023 examined preferences for generated reframes. CHI 2024 studied interactive cognitive restructuring on a mental-health website and reported worse outcomes among adolescents relative to other users. Neither evaluated ambient detection in private drafts or Singlish sarcasm. [ACL](https://aclanthology.org/2023.acl-long.555/) · [CHI](https://hcirxiv.org/2024.chi.862/)
- **3. Numbers.** CHI enrolled 15,531 participants. The proposal gives no measured accuracy for distinguishing quoted material, sarcasm, and self-criticism. [CHI abstract](https://hcirxiv.org/2024.chi.862/)
- **4. Safety.** Opting into a tab can expose other people's words and school material. For the demo, let the student select a phrase in a dedicated editor, preview alternatives, and keep the original. Avoid labeling a report of bullying as a thinking error.
- **5. FLAG.** Make reframing student-initiated and confine it to the selected text.

## mochi-mirror

- **1. Prior art.** Neff publishes the friend exercise. A VR experiment already had people comfort a character voicing their self-criticism, then receive their own words. The postcard makes that interaction available without a headset. [Neff exercise](https://self-compassion.org/exercises/exercise-1-how-would-you-treat-a-friend) · [VR experiment](https://pubmed.ncbi.nlm.nih.gov/38141543/)
- **2. Paper.** Neff & Germer (2013, Journal of Clinical Psychology) evaluated an eight-week program in adults. The closer VR experiment found no added benefit from switching perspective after giving compassion. Pitch the flip as a way to read your own reply. [Program trial](https://doi.org/10.1002/jclp.21923) · [Perspective-switch comparison](https://pubmed.ncbi.nlm.nih.gov/38141543/)
- **3. Numbers.** The randomized program study assigned 25 adults to training and 27 to a waitlist. A 60-second postcard has no verified effect size. [Trial](https://doi.org/10.1002/jclp.21923)
- **4. Safety.** Mark the incoming message as fictional from the outset. Use a plushie avatar, allow editing, and offer a discard option if the student writes something harsh. A generic friend prompt can also work without AI.
- **5. KEEP.** The user authors the kind line. A fictional postcard is a workable, low-data adaptation with a clear visual payoff.

## desk-capy

- **1. Prior art.** Room Cleaning AI already spots objects, gives one tiny step, zooms to its location on the photo, and waits for “Done.” Tidy Steps also breaks down a photographed desk. The capybara, study examples, and timer add little to this flow. [Room Cleaning AI](https://play.google.com/store/apps/details?id=com.waytoplan.snapstart) · [Tidy Steps](https://apps.apple.com/us/app/tidy-steps-adhd-cleaning/id6829984244)
- **2. Papers.** Lejuez et al. (2011, Behavior Modification) is a depression treatment manual covering activity selection and scheduling. Gollwitzer (1999, American Psychologist) describes linking a specific cue to an intended action. The demo gives two instructions and never elicits an if–then commitment. [Manual](https://pubmed.ncbi.nlm.nih.gov/21324944/) · [Implementation intentions](https://www.prospectivepsych.org/publications/implementation-intentions-strong-effects-simple-plans)
- **3. Numbers.** The two-second response and 90-second timer are targets. Neither citation establishes that 90 seconds breaks study paralysis.
- **4. Safety.** Bedrooms and screenshots can reveal faces, addresses and private messages before deletion. Use a staged desk if demonstrating. Let the user reject a misidentified object or unsafe instruction.
- **5. KILL.** An existing app already performs the proposed photo-to-one-highlighted-task interaction.

## riso-frog

- **1. Prior art.** Project YES already invites teens to give advice and publishes selected responses. The four-panel Singapore comic and junior’s blank speech bubble distinguish this version. [Project YES](https://www.schleiderlab.org/YES.html)
- **2. Papers.** Both Schleider citations match. The 2020 JMIR study measured acceptability and before/after changes among completers. The 2022 Nature Human Behaviour trial randomized adolescents to structured interventions or a supportive control. Neither isolated the advice bubble or tested generated comics. [Platform evaluation](https://mental.jmir.org/2020/6/e20513/) · [Randomized trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC8881339/)
- **3. Numbers.** Project YES reports 187 of 539 starters completed a 30-minute session. The proposed five minutes is an untested duration. [JMIR results](https://mental.jmir.org/2020/6/e20513/)
- **4. Safety.** Use reviewed story panels. Let the student keep their advice private. A public wall can expose identifiable school incidents and harmful peer advice even under pseudonyms.
- **5. FLAG.** Pitch a private local comic inspired by one Project YES exercise. Remove the claim of validated five-minute treatment.

## worry-fold

- **1. Prior art.** WorryTree already asks whether the worry is actionable, supports a next step, and schedules worry time. Folding several concerns from a single entry into an editable plan is the meaningful difference. [WorryTree](https://www.worry-tree.com/)
- **2. Papers.** Gollwitzer (1999) supports the cue–action plan. The cited Borkovec et al. (1983, Behaviour Research and Therapy) paper studied worry characteristics and attention. The same year's separate stimulus-control paper is the relevant source for postponement. [If–then plans](https://www.prospectivepsych.org/publications/implementation-intentions-strong-effects-simple-plans) · [Cited paper](https://pubmed.ncbi.nlm.nih.gov/6830571/) · [Correct postponement paper](https://pubmed.ncbi.nlm.nih.gov/6615390/)
- **3. Numbers.** The 80% parked is a scripted example. The claim of six mandatory competitor dropdowns lacks support. WorryTree describes one decision question. The claimed Singapore “epidemic” has no cited prevalence estimate. [WorryTree flow](https://www.worry-tree.com/)
- **4. Safety.** A model can park an urgent threat or deadline. Students must choose what can wait and when to revisit it. Leave the raw dump and lock-screen text out of storage by default.
- **5. FLAG.** Keep the origami plan, correct the worry citation, and give the student the final say on postponement.

## postbox-2028

- **1. Prior art.** MIT Future You simulates a personalized future self. Meet Future Self already generates personalized letters on demand and reads them aloud. The HDB mailbox and near-term milestone are the main differences. [MIT](https://www.media.mit.edu/publications/future-you-a-conversation-with-an-ai-generated-future-self-reduces-anxiety-negative-emotions-and-increases-future-self-continuity/) · [Meet Future Self](https://apps.apple.com/us/app/meet-future-self-ai-mentor/id6778960136)
- **2. Papers.** Chishima & Wilson (Self and Identity, 2021 issue) studied students writing both sides of a letter exchange and measured continuity and planning. Pataranutaporn et al. reported immediate self-rated anxiety changes for the age-60 simulation. The DOI matches the 2024 IEEE FIE conference, with MIT listing publication in 2025. Neither tested one generated postcard. [Letter study](https://doi.org/10.1080/15298868.2020.1754283) · [MIT paper record](https://www.media.mit.edu/publications/future-you-a-conversation-with-an-ai-generated-future-self-reduces-anxiety-negative-emotions-and-increases-future-self-continuity/)
- **3. Numbers.** MIT reports 344 participants and a 10–30-minute experimental chat. Calling it a mandatory 30-minute interview misstates the comparison. The proposed 18-month horizon and four-second delivery are design choices. [Study methods](https://iaensalud.es/wp-content/uploads/2024/10/53.-20XX.-Art.-Future-You-A-Conversation-with-an-AI-Generated-Future-Self-Reduces-Anxiety-Negative-Emotions-and-Increases-Future-Self-Continuity.pdf#page=5)
- **4. Safety.** “Emailing the TA … unstuck the whole sem” invents a successful outcome in the student's voice. Use explicitly possible futures, an original narrator, and local display. Delayed email would collect contact details.
- **5. KILL.** On-demand future-self letters already exist, and the example's strongest reassurance depends on a fabricated memory.

## kopi-receipt

- **1. Prior art.** Moment AI Diary already turns details in an ordinary photo into an emotional journal entry. Day One supports photo entries. The itemized kopi receipt and the student's choice of which detail to savor give this version a distinct purpose. [Moment AI Diary](https://apps.apple.com/us/app/moment-ai-diary/id6770855401) · [Day One](https://dayoneapp.com/guides/getting-started-with-day-one/adding-media-in-day-one/)
- **2. Papers.** Both citations match. Jose, Lim & Bryant (2012, Journal of Positive Psychology) associated daily savoring with happy mood in diary data. Kurtz (2015, Journal of Basic & Applied Sciences) found benefits when undergraduates took mindful, creative photos versus neutral photos. Neither studied a model doing the noticing. [Diary study](https://doi.org/10.1080/17439760.2012.671345) · [Photography experiment](https://jaimekurtz.com/wp-content/uploads/2016/04/kurtz_jbas.pdf)
- **3. Numbers.** Kurtz randomized 38 participants. Drop the unsupported assertion that gratitude journals lose users by day three. Five seconds is a design target. [Kurtz](https://jaimekurtz.com/wp-content/uploads/2016/04/kurtz_jbas.pdf)
- **4. Safety.** A time, MRT station, or feeling can be invented or identify the photographer. Show visible details only, let the user select or correct one, and keep original photos and location metadata off any shared receipt.
- **5. KEEP.** The receipt works as a prompt when the student chooses the detail that mattered to them.

## kopi-mood

- **1. Prior art.** How We Feel offers a rich emotion vocabulary. Pensio already extracts emotions from journal text. The useful distinction is a student mixing Singlish terms into a kopi order they recognize. [How We Feel](https://marcbrackett.com/how-we-feel-app-3/) · [Pensio](https://apps.apple.com/us/app/pensio-ai-journal/id6768776627)
- **2. Papers.** Lieberman et al. (2007, Psychological Science) found reduced amygdala activity during a laboratory affect-labeling task. Torre & Lieberman (2018, Emotion Review) reviewed affect labeling as regulation. Neither tested model inference from speech, the accuracy of blends, or calming effects of this app. [Experiment](https://pubmed.ncbi.nlm.nih.gov/17576282/) · [Review](https://doi.org/10.1177/1754073917742706)
- **3. Numbers.** The 55/30/15 recipe has no measurement basis. How We Feel's founder documented 144 words, and the current app allows search and custom words. Users need not scan 144 English tiles. [Founder](https://marcbrackett.com/how-we-feel-app-3/) · [App features](https://apps.apple.com/gb/app/how-we-feel/id1562706384)
- **4. Safety.** Inferring hidden pride or telling someone what their feeling “really” is can invalidate them. Offer optional words, including “none fit,” and let the student choose the blend. Remove the accuracy streak and voice-based scoring.
- **5. FLAG.** Keep the kopi vocabulary and let the student name their feelings. Drop the model-assigned percentages.

## mynah-mail

- **1. Prior art.** Goblin Tools' Formalizer already offers social tones and tone strength. DEAR MAN worksheets already structure interpersonal requests. Local recipient-specific drafts could matter if students recognize their own voice and can preserve their boundary. [Formalizer](https://goblin.tools/Formalizer) · [DEAR MAN worksheet](https://dbt.tools/interpersonal_effectiveness/dear-man.php)
- **2. Papers.** Rickwood et al. (2005, Australian e-Journal for the Advancement of Mental Health) identify several Australian youth help-seeking barriers. Linehan's 2015 Guilford manual is a valid skills source. McCauley et al. (2018, JAMA Psychiatry) tested six months of DBT in high-risk adolescents. Those results cannot establish that a rewritten text improves help-seeking or safety. [Rickwood](https://doi.org/10.5172/jamh.4.3.218) · [Linehan handout](https://www.guilford.com/add/linehan6_old/lin-c-handouts.pdf#page=57) · [McCauley](https://pubmed.ncbi.nlm.nih.gov/29926087/)
- **3. Numbers.** The 45-minute drafting example is anecdotal. Calling message wording a leading local barrier lacks support. A Singapore young-adult study identifies stigma, self-reliance and time among barriers to intended help-seeking. [Singapore study](https://doi.org/10.1080/29949769.2024.2442577)
- **4. Safety.** The sample adds a Sunday commitment the student never made. Have them approve the request and every promise. Keep drafts private and copy-only, omit simulated replies from an unsafe recipient, and offer help independently of abuse detection. MSF confirms the National Anti-Violence and Sexual Harassment Helpline at 1800-777-0000. [MSF](https://familyassist.msf.gov.sg/content/coping-with-family-stress/seeking-safety/getting-help/support-services-available/)
- **5. FLAG.** Preserve the student's boundary and remove invented commitments, predicted replies, and implied DBT outcomes.

| slug | verdict | one-line reason |
|---|---|---|
| otter-narrator | FLAG | The sample invents facts. Let the student verify the retelling before coaching themselves. |
| tipex-hamster | FLAG | Existing tools reframe thoughts. Keep the tape gesture and review only student-selected text. |
| mochi-mirror | KEEP | The student writes the kind reply. The postcard makes a studied perspective exercise easy to try. |
| desk-capy | KILL | An existing app already highlights one tiny task on a photo of the actual mess. |
| riso-frog | FLAG | The 30-minute intervention cannot validate a five-minute comic. Keep the advice private. |
| worry-fold | FLAG | Correct the postponement citation and let the student decide what can wait. |
| postbox-2028 | KILL | On-demand future-self letters already exist, and the sample invents a successful outcome. |
| kopi-receipt | KEEP | The receipt gives the student a reason to notice and choose one detail in their photo. |
| kopi-mood | FLAG | Let the student choose the kopi blend. Model-assigned emotion percentages have no basis. |
| mynah-mail | FLAG | A local drafting aid is plausible once the student controls every boundary and promise. |
