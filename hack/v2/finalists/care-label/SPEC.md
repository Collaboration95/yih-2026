# Care Label — SPEC (v2 finalist B, canonical)

**Pitch:** Everyone gets a care label that tells friends exactly what helps on bad days.
**Tagline:** Not a diagnosis. A care label.
(Don't use "Beyond the Label? We gave everyone one": BtL's message is "see the person, not the label", so NCSS/TOUCH judges would read it as anti-campaign. Present it as complementary to BtL.)
**Repo:** new, `care-label`. Source: hack/v2/ideas/gen2/B-care-label.md (variant B1), review thread V1 (hack/reviews/v2-blind-ideas.md), red team hack/reviews/v2-gen1.md.

## The problem moment
A friend texts "rough day" or goes quiet for three days. You care, but you don't know whether they want advice, company or to be left alone, so you send a 😢 or nothing (uncertainty). The friend doesn't want to explain what helps, because asking feels like being a burden (stigma, self-reliance). Groups quietly stop inviting the quiet one (norms).

## Who
ITE / poly / JC / uni students (16–25) in an existing small group: a CCA, project group, NS section, hall floor or friend trio. Everyone **can** make a label, not just "the person with depression", so nobody is singled out. In group sessions, anyone can try a fictional example, keep a private draft, share later, or pass invisibly. There are no round-robin swaps and no participation tallies.

## The one flow (5 screens)
1. **Basket.** Two doors: "Ramble 30 s" (voice or text: *when I'm low I…* / *what helps* / *please don't…*) or **"Just vibes"**, a ready-made generic label. Just vibes is first-class, with no disclosure pressure.
2. **Stitch (the wow).** Peggy stitches your ramble, in your words, into a cotton laundry tag:
   - **3 wash symbols** redrawn as care icons. One or two are highlighted as "mine": **Just Listen** (a hand-wash bowl), **Help Me Sort** (a fold square), **Distract Me** (a tumble circle).
   - **Keep jio-ing me:** "If I'm quiet 3 days, still invite. No need to reply."
   - **Please don't:** one line ("Do not wring for details").
   - **Who I'd want looped in:** "If it's ever really heavy, bringing in an adult is loyalty, not snitching", plus a chosen person. Options are offered in this order: school counsellor · mindline 1771 · a trusted adult I name. Nothing is pre-filled (not Mum by default). Never called a "safety plan", and never makes a friend the rescuer.
   - Fine print: "A care label, not a diagnosis."
3. **Swap.** Edit any line, then share as a PNG or sticker to chosen friends. **The label image living in the chat is the everyday touch.** If shared by link, the label data sits in the URL **fragment** (#…), so link previews never fetch it. Sharing is owner-only, and nothing is group-visible by default.
4. **Clothesline (a convenience).** Friends' labels you've saved hang on a little HDB bamboo pole (the label image in the chat works without it). When a friend says "rough day", you tap their tag.
5. **Move card (the behaviour).** It shows their symbol (e.g. **Just Listen**) and one move in their own words ("sit with me, no advice"). You do it in WhatsApp. Tap "Did it ✓" (stored locally). Peggy nods: "Seat saved."

The safety screen is reachable from every screen (see below).

## Wow moment (projector)
A messy 30-second Singlish ramble ("idk when I'm sian I just go MIA, don't lecture me, just bring bubble tea and sit") collapses stitch by stitch into a crisp, unmistakably personal laundry tag. The group's tags then clip onto a clothesline. One tap flips a friend's tag into tonight's exact move.

## Character
**Peggy**, a plump olive-backed sunbird (a common Singapore garden bird) with a wooden clothes-peg beak and a red thread.
- **Poses:** Stitching (bobbing with thread) · Clipping (on the pole) · Nod (wing tuck) · **Still** (safety: wings folded, muted, no puns).
- **Voice (≤6 words):** "Spill messy. I'll stitch neat." · "Just vibes? Also valid." · "Loyalty, not snitching." · "Seat saved."

## PS mapping
| Outcome | Screen | Behaviour metric | Barrier |
|---|---|---|---|
| ① Concrete, respectful action | Clothesline → Move card | **Primary: a friend acted on your label within 14 days** (owner self-report) + "Did it" taps | Uncertainty ("what do they want?") |
| ② Inclusive spaces | Universal labels + "keep jio-ing me" + Just vibes | Re-invites sent after a quiet stretch; BtL-comparable attitude item | Stigma (no one is singled out), norms ("leave them alone") |
| ③ Help-seeking as strength | "Who I'd want looped in" | % who name an adult/service; BtL-comparable willingness item | Self-reliance ("help = weakness") |

## Evidence (safe wording only; see hack/v2/research/behaviour-evidence.md)
- **Problem gap:** the problem statement cites Beyond the Label FY2025: 94.1% of 2,087 programme participants were aware of support, yet positive attitudes and help-seeking willingness declined (secondary press; primary report not opened). Hart 2022: "Teen MHFA improved students' intended responses to a peer in a vignette, while measured peer-helping behaviours did not significantly improve at 12 months." Knowing ≠ doing.
- **Design anchors:**
  - Mulfinger 2018 (HOP): "A small adolescent trial found that peer-led support for personal disclosure decisions reduced stigma stress and improved short-term quality of life." This is why the user chooses what to share.
  - WRAP's supporter section (Cook 2012, adults with serious mental illness, multi-session): **cite as inspiration only, with no effect claim**.
- **SG:** Pang 2017: "In a 2016 survey of 940 Singapore students aged 14–18, 44.5% associated at least one pejorative term with mental illness."
- **What we'll test:** label vs generic tip card, with the **same outcome in both arms**. Recipients are asked: "In the past 14 days, did your friend offer company or invite you again in a way you wanted?" (yes / no / no opportunity / unwelcome / skip). Counts and denominators are reported by arm.

## Safety
- **Every export and every move card** carries a footer legible at chat size: "Everyday preference. Ask what helps today. Danger now? Call 995." A screenshot of "leave me alone" must never stop a friend from getting help.
- **Testable gate:** the full draft is held before animation, save or export. On detected danger, uncertain transcription, a failed check or a timeout, no tag is generated, and plain human-help options show instead. Help stays reachable regardless of detection. The test set covers indirect Singlish distress, a transcription error, a timeout and unsafe instructions.
- **Two-beat gate:** on-device keyword pre-screen, then a model risk check. Crisis or self-harm text **never becomes a cute tag**. It switches to Still Peggy and the human card.
- **Persistent "talk to a person now":** **995** (danger now) · **SOS 1767** · **SOS CareText WhatsApp 9151 1767** · **mindline 1771** (WhatsApp +65 6669 1771). Never 6389 2222.
- The move card for a friend never asks the reader to diagnose or rescue. "Who I'd want looped in" is shown whenever the reader marks "this feels heavy".

## Privacy
- No accounts and no server database. Friends' labels, names and "Did it" taps stay on the phone.
- Only the owner's own ramble is sent, transiently, to the model to stitch. It isn't retained. Just vibes is fully offline. Honest caveats: an owner could still name a peer or an adult in a ramble (the prompt strips names), browser speech recognition may send audio to a vendor, and exported images can be forwarded. Per-tag deletion is available, but copies already shared persist. The pilot uses typed text or presets, and the demo uses fictional voice.
- **Consent:** under PDPC guidance, 13–17-year-olds can consent if they understand the collection, use and withdrawal. Otherwise guardian consent applies, and the host school's policy can be stricter. Agree this with the host's data-protection lead, with a private, plain-language opt-out.

## What's new vs existing
- **Prior art (credit it):** Iowa State's child-welfare curriculum already has students make laundry-style care labels about stress and support (Astra: hack/v2/reviews/astra-gen2-care-label.md). Our additions: (1) the label is stitched **in your own words** from a messy ramble, (2) it lives in the friend's chat and is **read and acted on at the moment** ("want me to save you a seat again?"), and (3) we **count** whether a friend acted.
- **BtL "half steps":** they're content you watch. This is a personal instruction read at the moment, with a counted action.
- **Kognito Friend2Friend:** a simulated peer. This is your real friends' real preferences.
- **Chat Circles:** scheduled groups. This takes 2 minutes to make, 5 seconds to read, inside chats you already use.
- **MOE PSL / HPB peer supporters:** a few trained helpers. This is universal, so everyone is a supporter and nobody is "the case".
- **mindline 1771:** a helpline. This pre-authorises looping in help as loyalty.

## Distinctness vs the other finalists
| | A Hi-Lite v2 | **B Care Label** | D Plus-One |
|---|---|---|---|
| Who's struggling | the friend | anyone (universal) | me |
| When | the 1 am text | made on a calm day, read on rough days | before the scary step |
| Hero outcome | ① support | ② inclusion (all 3) | ③ help-seeking |
| Wow | the highlighter on your draft | the ramble stitches into a tag | the +1 Pass + the plate clangs off |

## Pilot + cost
- **Partners:** PAYM Sengkang East Youth Network (Rivervale CC) "Hang Your Label" icebreaker at an intake, with prompt co-review by Impart NEXT lived-experience mentors. A printable cardstock tag kit means volunteers can run it with no tech.
- **Month 1:** wk 1 co-review copy; wk 2 a 10-min session (n≈40); wks 3–4 measure the 14-day "acted on" + BtL items.
- **Cost (estimates pending quotes):** about S$300 for the month-1 pilot (printing about S$180, model calls about S$0.01/label), and about S$0/month to run (static hosting). Funding: PAYM YN project grant / NYC Microgrant (verify caps).

## Demo/build notes
- PWA, mobile-first, scripted demo mode (works with no key).
- Live mode: one LLM call (ramble → label JSON with fixed fields), with the safety gate before and after.
- The label is an SVG → PNG export. The clothesline uses local storage.
