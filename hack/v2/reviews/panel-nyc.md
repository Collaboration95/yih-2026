# First-Cut Panel Review — National Youth Council (NYC) Officer

**Judge lens:** NYC officer (event supporter). Watching the 5-minute video and deck for youth agency, fit with the MOH National Mental Health & Well-Being Strategy (2023) and SG Youth Plan (2026–2030), a realistic low-cost scale path (NYC Microgrant / Young ChangeMakers, PAYM Youth Networks, Youth Corps Singapore), clean PDPA and minors' data hygiene, accurate public-sector numbers, and zero headline risk.

**Cross-cutting note before individual scores:** All three packs are unusually disciplined on citations—none misquotes the Beyond the Label FY2025 participant base (94.1% of 2,087 participants) or conflates NPHS age bands in their spoken scripts. That already puts them ahead of most hackathon submissions. On the flip side, **none of the three has spoken to a single real Singapore youth yet** (every needs check is "proposed", every dialogue is scripted), and **none explicitly anchors its scale plan to the MOH National Mental Health & Well-Being Strategy, the SG Youth Plan 2026–2030, or Youth Corps**. All three also have concrete mismatches between what their `PACK.md`/`SPEC.md` promise on safety/privacy and what is actually drawn in their `preview.png` wireframes.

---

## 1. Hi-Lite v2 (`hi-lite`)

- **PS gate score:** **7 / 10** (Passes gate, narrowly)
  - **Outcomes truly hit:** **Outcome ① (Concrete, respectful action)** is genuinely hit—coaching a live reply removes the "freeze over Send" uncertainty. **Outcome ② (Inclusive spaces)** is partially hit via Chip 2 ("they opened up" + Balance Beam against pity in a group project), though it is narrower than shifting an ongoing group norm. **Outcome ③ (Help-seeking as strength)** is only indirectly touched: the crisis bridge is an emergency escalation for the helper, not a strength-based help-seeking shift for the struggling youth. Everyday touchpoint is decent (texting friends), though the 1:14 am acute-distress moment is episodic rather than daily.
- **Rubric scores:**
  - **N (25%):** 6/10
  - **F (25%):** 5/10
  - **E (20%):** 7/10
  - **S (20%):** 5/10
  - **P (10%):** 7/10
  - **Weighted total:** `0.25(6) + 0.25(5) + 0.20(7) + 0.20(5) + 0.10(7) = 5.85 / 10`
- **Gut score (put through to finals?):** **5 / 10**

### What's better than typical entries
- **Real youth agency in the UX:** Refusing to include a "rewrite" button—highlighting one phrase so the student keeps their own Singlish voice—avoids the creepy "AI ghostwriting empathy" trap and directly respects peer autonomy.
- **Sharp inclusion insight on benevolent stigma:** The Balance Beam (`Avoid ← Equal teammate → Pity`) over *"poor thing, we'll take your slides"* is one of the smartest single beats in the hackathon; it shows how well-meaning classmates sideline peers with mental-health conditions.
- **Disciplined citation and measurement honesty:** Accurately cites HPB's >2,200 IHL peer supporters (2023), MOH's 2026 statement (70% citing the 2024 National Youth Mental Health Study), and HAILEY's adult-trial caveats, and cleanly separates local `reply copied` taps from 7-day self-reported `reply sent`.

### What's bad / what I would attack in Q&A
- **Minors' data, third-party privacy, and PDPA hand-waving:** You target 16–25s including a **JC Peer Support Leader cohort (minors)**, yet offer an opt-in live cloud mode sending a teen's typed draft about a **non-consenting struggling friend** to an LLM proxy—while admitting *"a typed name or identifying detail can escape the blocker."* Unlike Care Label, you do not cite the PDPC's March 2024 children's personal data guidelines and simply punt consent to "agree with the host's DPO." Meanwhile, if real drafts default to local regex/pattern rules, why should I believe local rules handle Singlish nuance or the Balance Beam without pushing teens onto the cloud?
- **Unacceptable headline risk and wireframe safety failures:** Operating at 1:14 am on `"I'm so done lol"` with a cute lime highlighter is maximum reputational risk if a crisis is missed—your own pack admits *"a harmless draft like 'still awake?' could follow a frightening message."* Worse, your `SPEC.md` and `PACK.md` promise **"First and largest button: '⚠ I'm worried they may be unsafe'"** above the chips and a **"Dramatised"** label on the incoming WhatsApp reply, yet in `preview.png`, `⚠ scared for them` is buried at the **bottom** in the same small muted grey box, the `"even if they say no"` line is missing from the bridge screen, and the incoming `"actually yeah, can call for 10 mins?"` bubble has no `Dramatised` label.
- **No youth validation and fragile scale/sustainability:** Zero primary youth input (*"The needs check is proposed"*), and Slide 2 wastes time defensively telling the panel *"we couldn't independently verify the original evaluation."* Operationally, a server-side LLM proxy (S$380–620/yr per 1,000 students plus unpriced practitioner review, log audits, and monitoring) dies the moment the student team graduates, and pitching a JC cohort ignores school/MOE approval friction. You also never connect to the MOH Strategy, SG Youth Plan, or an actual NYC grant/Youth Corps pathway (your SPEC literally still says *"verify caps"*).

### The ONE change that would most raise my score
- **Kill live cloud processing for real conversations completely:** Make Hi-Lite an **offline-only / on-device** peer-supporter workshop & practice tool (pair the printable Marker & Beam cards with fictional cloud practice only, targeting HPB IHL peer-supporter clubs and Youth Corps mental-health volunteers aged 18+ first) and fix `preview.png` so the urgent-help exit is unmistakably first and largest.

---

## 2. Care Label (`care-label`)

- **PS gate score:** **9 / 10** (Strongest PS fit of the three)
  - **Outcomes truly hit:** Hits **Outcome ② (Inclusive spaces)** better than any entry here—universal design (everyone makes a tag, nobody is singled out), `"Keep jio-ing me"` directly addresses social withdrawal norms, and `"Just vibes"` / invisible passing remove disclosure pressure. Hits **Outcome ① (Concrete, respectful action)** via a chat-native PNG/sticker read at the next lunch plan, measured from the *recipient's* perspective. Partially hits **Outcome ③ (Help-seeking as strength)** via the optional `"Who I'd want looped in"` field (`"Loyalty, not snitching"` → school counsellor / mindline 1771 / trusted adult), though it starts blank and records preference rather than actual service use. Truly everyday (existing chats + CC/CCA intakes), behavioural, and barrier-anchored.
- **Rubric scores:**
  - **N (25%):** 7/10
  - **F (25%):** 7/10
  - **E (20%):** 7/10
  - **S (20%):** 8/10
  - **P (10%):** 8/10
  - **Weighted total:** `0.25(7) + 0.25(7) + 0.20(7) + 0.20(8) + 0.10(8) = 7.30 / 10`
- **Gut score (put through to finals?):** **8 / 10**

### What's better than typical entries
- **Best PDPA and minors' data literacy in the cohort:** Explicitly cites the **PDPC Advisory Guidelines on the PDPA for Children's Personal Data in the Digital Environment (March 2024, §§4.2–4.4)** (13–17 meaningful-consent threshold, guardian fallback, stricter school policies), uses no accounts or central database, puts optional share links in the URL fragment (`#…`), and keeps the Month-1 pilot strictly on local typed text, offline presets, or cardstock—zero minors' data on servers.
- **Genuine low-cost, grassroots scale path with high youth agency:** S$300 month-1 pilot, S$0/month static hosting, ~$10 per 1,000 live labels, and a reusable cardstock kit that PAYM Sengkang East Youth Network volunteers at Rivervale CC (or any IHL CCA / Youth Corps cohort) can run next month without an engineering team. Every line is owner-authored, owner-edited, and shared only with chosen friends.
- **Strongest behavioural outcome metric and intellectual honesty:** Measuring success from the *recipient's* side at 14 days—with explicit `"Unwelcome"`, `"No opportunity"`, and `"Prefer to skip"` choices—against a generic tip card is far more credible than counting app taps. Crediting Iowa State's *Handle with Care* curriculum up front also builds immediate trust.

### What's bad / what I would attack in Q&A
- **Glaring safety and privacy mismatches in `preview.png`:** Your `SPEC.md` and `PACK.md` rightly insist that **every export and every Move card** must display `"Everyday preference. Ask what helps today. Danger now? Call 995."` at chat size—yet `preview.png` omits that footer completely from both the stitched tag (Screen 2) and the Move cards (Screens 5 & 5b). Worse, Screen 2 shows `"Counsellor · Ms Tan"` pre-filled even though the ramble never mentioned her (contradicting "starts blank"); Screen 4 (Clothesline) shows a red `"rough day"` pill on Jie Wen's tag (how did the phone know that if there's no server or monitoring?); and Screen 1 shows a `• voice` button even though your own pack admits browser speech recognition sends audio to third-party vendors.
- **Unvalidated "cringe" / social-fallout risk in real SG friend groups:** You have talked to zero students. Would a 17-year-old poly or ITE guy actually send a cotton laundry-tag PNG to his friend group, or would it die on arrival as cringe? And what happens when a private screenshot of a teen's care label gets forwarded to a class WhatsApp chat during friend-group drama? Saying *"copies persist"* in fine print is not a safeguarding answer for minors.
- **Missed national-strategy alignment and thin AI justification once de-risked:** You never position Care Label within the **SG Youth Plan 2026–2030** (Connected / Contributing / third-space peer connection), **Youth Corps**, or **MOH's National Mental Health & Well-Being Strategy**, nor size the ask explicitly to NYC's Microgrant (≤$1k) / Young ChangeMakers (≤$3k/$5k) ladder—and you barely differentiate from NYC's own **Chat Circles**. Also, if the Month-1 pilot drops the LLM for local text/presets/cardstock, judges will press you on what's truly new beyond a cute Singaporean adaptation of Iowa State's worksheet.

### The ONE change that would most raise my score
- **Bring `preview.png` into 100% alignment with your safety/privacy spec** (put the legible 995 footer on every tag and Move card, remove the phantom `"Ms Tan"`, `"rough day"` badge, and browser `• voice` button) **and add a 15–20 youth reality check + explicit NYC scale slide** showing how a S$1k NYC Microgrant / S$3k PAYM YN pilot at Rivervale CC feeds into Youth Corps and complements Chat Circles under the SG Youth Plan.

---

## 3. Plus-One (`plus-one`)

- **PS gate score:** **7 / 10** (Passes gate; strongest on ③, weakest on ② and "everyday")
  - **Outcomes truly hit:** **Outcome ③ (Help-seeking as strength)** is nailed—turning "CAN TAHAN" self-reliance into bringing a "spotter" to the door directly answers the NUS/NPHS/MOH gap. **Outcome ① (Concrete, respectful action)** is clearly hit through the 3-move Friend's Wingman card and equal-emphasis `"I can come"` / `"I can't today"` choices. **Outcome ② (Inclusive spaces)** is thin: keeping a 1-on-1 request private avoids gossip, but doesn't reshape everyday peer spaces for youths living with mental-health challenges. Calling the help-seeking ladder an "everyday experience" feels stretched—the real hero moment is an episodic first visit to Student Care or mindline 1771.
- **Rubric scores:**
  - **N (25%):** 7/10
  - **F (25%):** 8/10
  - **E (20%):** 5/10
  - **S (20%):** 7/10
  - **P (10%):** 7/10
  - **Weighted total:** `0.25(7) + 0.25(8) + 0.20(5) + 0.20(7) + 0.10(7) = 6.85 / 10`
- **Gut score (put through to finals?):** **7 / 10**

### What's better than typical entries
- **Lowest headline risk and cleanest technical privacy architecture:** The core +1 Pass and Wingman card require **no LLM, no accounts, no server database, and no third-party text**. Crucially, the Month-1 pilot starts with **18+ adults** before involving minors (explicitly gating under-18s behind host DPO and safeguarding review), and the Parent drawer opens with `"Is it safe to tell them?"` to prevent harm in unsafe homes.
- **Most honest wireframe-to-safety execution:** Unlike the other two, `preview.png` actually matches its core safety commitments—`"Need urgent help now?"` (with 995 first) sits prominently at the top of both the requester's and friend's screens, `"I can come"` and `"I can't today"` have equal visual weight, and the `8/10 → 3/10` reflection is clearly stamped `DEMO`.
- **Strongest help-seeking data and scientific pilot rigour:** Properly separates NPHS 2025's `86.9%` (aged 18–29, informal support) from `53.6%` (aged 18–74, healthcare professionals, down from `64.0%` in 2024) in `PACK.md`, and tests Plus-One against an **ordinary private text invitation** with identical advice and booking link—measuring formal contact, attendance, accompaniment, solo steps, and declines separately, with an explicit kill criterion.

### What's bad / what I would attack in Q&A
- **Direct privacy contradiction between `PACK.md` and `SPEC.md`/`preview.png`:** `PACK.md` §4 claims *"Keep venue, service, appointment or meeting time... out of the pass, URL and preview. Use the same neutral card link for everyone"* and says `"Meet at the canteen"` happens only in a separate chat reply. Yet `SPEC.md` and `preview.png` Screens 2–3 explicitly put **`Wed 3:30pm · meet at canteen`** (and an **`MRT gantry`** chip) inside the +1 Pass preview and Wingman card! And in `SPEC.md`'s deck hook, you drop the `18–74` qualifier next to `53.6%`—do not accidentally misquote NPHS on stage by implying 53.6% is 18–29.
- **Unanswered "why wouldn't I just text?" and missing local ecosystem comparison:** With no youth interviews, you have zero evidence that sending a formal `"+1 Pass"` link with boundary chips feels *less* awkward than texting *"eh free 3.30pm? accompany me somewhere don't ask haha."* Your own `preview.png` Screen 4 exposes the lack of youth co-design with the copy **`"struggling since poly FYP & prelims"`** (mixing poly FYP with JC prelims!). Your comparison table also completely ignores **Beyond the Label**, **NYC's Chat Circles**, **MOE Peer Support Leaders**, and **mindline 1771**—listing only NYP's FAQ, MindSG, and NUS Peer Supporters.
- **No NYC/national scale narrative and deferred minors' PDPA:** Despite targeting 16–25s, you omit PDPC's 2024 children's guidelines and punt under-18 consent to a future host DPO. Worse from an NYC funding desk perspective, your pack names **no grant ladder, no Youth Corps/SG Youth Plan link, no MOH National Mental Health & Well-Being Strategy alignment**, and relies on unconfirmed poly/ITE wellness offices to embed a booking-page link and assume year-two ownership.

### The ONE change that would most raise my score
- **Reconcile the pass URL/wireframe privacy spec** (remove time/venue from `preview.png` and `SPEC.md` so it matches `PACK.md`'s truly generic link, fix `"poly FYP & prelims"`, and lock the `18–74` qualifier onto every NPHS slide) **and validate with 15+ poly/ITE/NS youths** that the +1 Pass actually beats an ordinary WhatsApp text, paired with a concrete NYC Young ChangeMakers / Youth Corps / MOH Tiered-Care distribution plan.

---

## Final Ranking (NYC Officer)

1. **Care Label (`care-label`) — 7.30 weighted | PS 9/10 | Gut 8/10:** Best fit with all three problem-statement outcomes (especially everyday inclusion), strongest PDPA/minors' data discipline, lowest cost (S$300 pilot, S$0/mo static hosting, paper cardstock kit), and most immediately runnable through grassroots youth networks and Youth Corps without headline-risky crisis tech.
2. **Plus-One (`plus-one`) — 6.85 weighted | PS 7/10 | Gut 7/10:** Cleanest zero-server/18+-first safety posture and most rigorous pilot evaluation, with a strong help-seeking-as-strength hook, but weaker on everyday inclusion, thin on local ecosystem differentiation, and still unproven against a simple WhatsApp text.
3. **Hi-Lite v2 (`hi-lite`) — 5.85 weighted | PS 7/10 | Gut 5/10:** Clever no-rewrite coaching mechanic and great Balance Beam moment, but carries the highest minors'-data, third-party-privacy, and 1 am crisis headline risk—compounded by a wireframe that contradicts its own safety placement.

### Single entry I would advance if only one could go
**Care Label (`care-label`).** From an NYC desk, it is the only entry that genuinely moves everyday peer-group norms (Outcome ②) alongside concrete action (Outcome ①) while staying cheap, youth-owned, non-clinical, and PDPA-literate enough to pilot next month through a PAYM Youth Network or Youth Corps intake—provided the team fixes the wireframe footer/badge mismatches and runs a quick youth sense-check before finals.
