# Plus-One — SPEC (v2 finalist D, canonical)

**Pitch:** Want company for the first step? Send one friend a +1 Pass.
**Deck hook:** 86.9% of 18–29s say they'd seek informal support (NPHS 2025), yet willingness to see a professional fell to 53.6%. Make the person you'd turn to the one who walks you to the door.
(Don't say "youths go to friends first": NPHS measures willingness, not order.)
**Repo:** reuse `parrot-first` (Collaboration95/parrot-first); rename at the build thread's discretion. v1 spec: hack/finalists/parrot-first/SPEC.md. Gen-2 detail: hack/v2/ideas/gen2/D-plus-one.md (variant `plus-one-pango`). Red team: hack/reviews/v2-gen1.md.

## The problem moment
You've decided you probably should see the school counsellor, or WhatsApp mindline 1771. You've had the booking page open for a week. What stops you isn't knowing where help is. It's walking in **alone**, feeling weak ("can tahan one"), and not knowing what to say. Your friends would come if you asked, but asking feels like a burden.

## Who
A 16–25 student who is ready-ish to take a first formal step (a counsellor, mindline 1771, CHAT, or telling a parent), and the one friend they trust. Guys / NS get a "spotter" skin.

## The one flow (5 screens)
1. **Step + paiseh meter.** Pick a rung on the **help-seeking ladder**: `Ask a friend for a proper talk` · `Tell my tutor / form teacher` · `School counsellor` · `mindline 1771 (WhatsApp)` · `CHAT` · `Tell a parent`. The low rungs make it an everyday tool, not a once-a-year one. Drag "how awkward will asking a friend be?" (1–10).
2. **Build the +1 Pass** (panel fix: "why not just text my friend?"). **The output is a natural WhatsApp message you send yourself**, e.g. "eh can you come with me somewhere Wed? zero questions, kopi after 🙏", with an optional tiny "how to be my +1" card link. At the top: **"Need urgent help now?"** (995 / SOS / mindline; "you don't have to wait for a reply"). Then tap boundary chips: `Zero questions` · `Don't read my screen` · `Kopi after` · `Just walk me to the door`. **Time and place are never in the pass, its link or its preview.** You arrange them in your own chat reply (e.g. "meet at the canteen 3:30?"). The card link is identical for everyone. Send the pass link to **one** friend through your own WhatsApp/Telegram. The pass carries **no reason, symptoms, service, venue, names or tracking ID**. It's a generic invitation ("Can you come with me somewhere on Wed? Zero questions.") with a neutral link preview. The requester sees exactly what the friend will see before sending, and details are arranged privately in the chat. "Continue on my own" and "cancel" are always available.
3. **Friend's Wingman card** (the friend's phone). Three moves: **1. Sit beside / walk to the door. 2. Don't peek or quiz. 3. Mark the win, then kopi.** Plus the line "You're a friend, not their counsellor." The friend gets two equally visible buttons, **"I can come"** and **"I can't today"**, with no explanation needed. The friend card also shows "Need urgent help now?" (995 first). The friend's answer goes back through the chat itself, since a tap on one phone can't notify the other.
4. **Doorway** (together). One tap opens the booking page or mindline 1771 WhatsApp, with your first line copied locally. Optional: "practise your first line", a 2-turn rehearsal (the v1 Parrot First mechanic, now a drawer). Optional Parent option: it opens with an **"Is it safe to tell them?"** chip (No / Not sure → counsellor or mindline instead). Then a draft in Mandarin, Malay or Tamil with an English back-translation.
5. **Clang + reflection.** Tap "Sent / walked in". **CLANG**: the iron **"CAN TAHAN"** plate falls off Pango. An optional "How awkward was asking, really?" lets you enter your real number, even if it's the same or worse. The demo's 8 → 3 is labelled fictional. Pango clinks an iced Milo with the friend.

The safety screen is reachable from every screen.

## Wow moment (projector, split screen, 20 s)
The requester sends a zero-questions +1 Pass → the friend's phone pops the Wingman card → "I'm your +1" → the two walk to the door → **CLANG**, the plate drops → the paiseh bar collapses 8 → 3.

## Character
**Pango**, a Sunda pangolin (native to Singapore) slumped under a clunky iron plate stamped "CAN TAHAN".
- **Poses:** Armoured (slumped) · Wingman walk (standing tall beside a mate) · Unarmoured win (plate on the floor, Milo) · **Still** (safety: seated, grey, no props).
- **Voice:** "Even pros bring a spotter." · "Zero questions. Just sit beside." · "Drop the plate." · "Your words. Your send."

## PS mapping
| Outcome | Screen | Behaviour metric | Barrier |
|---|---|---|---|
| ③ Help-seeking as strength (hero) | 1, 4, 5 | 7-day self-report, with **separate outcomes**: formal contact, attended visit, accompanied (yes/no), talked to family/tutor. Declines, solo contacts and missing follow-ups are recorded. Control: an ordinary private invitation with the same advice and link; plus GHSQ | Self-reliance stigma ("help = weak"), uncertainty |
| ① Concrete, respectful action | 3 | % of passes accepted and completed (the friend showed up) | Uncertainty for the friend ("what do I do?") |
| ② Inclusive spaces | 2–3 | Perceived respect/privacy rating; no disclosure needed to get company | Stigma (gossip), norms (solo is "normal") |

## Evidence (safe wording only)
- **Gulliver 2010 (verified):** "A review of 22 studies identified stigma, difficulty recognizing symptoms, and self-reliance among youth help-seeking barriers." Encouragement from others was a facilitator.
- **NUS (organiser reference):** "NUS researchers found that attitudes, stigma and self-reliance are relevant to young adults' mental-health help-seeking intentions in Singapore" (Chua & Lee 2024).
- **NCSS 2026:** "NCSS reports that social-circle encouragement can influence young adults' help-seeking."
- **SG:** the problem statement cites BtL FY2025: 94.1% of 2,087 programme participants aware, while help-seeking willingness fell 87.7% → 83.7% (secondary press). MOH 2026's 70% statement (safe wording in anchors-verified.md).
- **NPHS (verified, hack/v2/research/stats-round2.md):** "In NPHS 2025, 86.9% of residents aged 18–29 said they would seek informal support if unable to cope with stress. Among residents aged 18–74, willingness to seek help from healthcare professionals was 53.6%, down from 64.0% in 2024." This is the hero needs stat: youths go to friends; make the friend the door.
- **Pang 2017 (verified):** "In a survey of 940 Singapore students aged 14–18, 35.1% anticipated that most friends would see them as weak if they thought they had a mental illness."
- **Paiseh proof (verified, qualified):** "Studies suggest people can underestimate others' willingness to help and how positively helpers feel" (Flynn & Lake 2008; Zhao & Epley 2022). Don't quote a percentage.
- **Precedent (credit it):** NYP's counselling FAQ already suggests offering to accompany a friend to a first session, MindSG suggests accompanying a friend to a first consult (in its addiction guidance), and NUS has trained peer supporters (Astra: hack/v2/reviews/astra-gen2-hi-lite-plus-one.md). Our addition is a **tool for the person who needs help to ask**: boundary chips, a private generic invite, a friend role card, and a help-seeking ladder for everyday rungs. The pilot compares the pass against an ordinary private invitation with the same advice and booking link.

**No "impossible before LLMs" claim for Plus-One.** The pass and Wingman card work without a model, and that's a feature (cheap, robust). The model only powers the optional rehearsal and translation.

## Safety
- Two-beat gate (`safety.ts`, before any model call). Clear risk shows Still Pango and help now. Ambiguous input gets a check-in with help visible.
- Persistent "talk to a person now": **995 first** · **SOS 1767** · **SOS CareText WhatsApp 9151 1767** · **mindline 1771** (WhatsApp +65 6669 1771). Never 6389 2222. An SAF counselling line can be added only after verification.
- Plus-One is for a *first step*, not a crisis. "Need urgent help now?" sits before sharing and on the friend's card, so either person can bypass the pass. The first pilot tests uptake, unwanted pressure and disclosure risk.
- The Wingman card protects the friend: "You're a friend, not their counsellor."

## Privacy
- No accounts and no server database. The pass link encodes only the boundary-chip IDs plus a neutral time and place.
- Rehearsed text and the first line stay on the device (clipboard only, never in a URL). Paiseh data is local and expires in 7 days.
- No third party's text ever reaches a model.

## What we added to fit the PS (vs v1 Parrot First)
- Kept: the 390px PWA shell, `/api/llm` + demo mode, `safety.ts`, the local-copy handoff, and the 2-turn rehearsal (now optional).
- Added:
  - the **+1 Pass** and **Wingman card**, which make a solo help-seeking tool a two-person behaviour (outcome ① + ②)
  - boundary chips, so no disclosure is needed
  - Pango's **CAN TAHAN** clang as "help-seeking is strength" (outcome ③) + the spotter/NS skin
  - the paiseh-meter proof screen
  - the optional multilingual Parent option

## Distinctness
| | A Hi-Lite v2 | B Care Label | **D Plus-One** |
|---|---|---|---|
| Who's struggling | the friend | anyone | **me** |
| When | the 1 am text | calm day → read on rough days | **before the scary step** |
| Hero | ① support | ② inclusion | **③ help-seeking** |
| Wow | highlighter | stitched tag | **+1 Pass + clang** |

## Pilot + cost
- **Partners:** CCSS CareCounselling / CareYouth + one poly/ITE student wellness office (a "Bring a +1" link on the booking page) + PAYM Sengkang East YN (printable pocket +1 cards).
- **Month 1:** wk 1 co-review copy with counsellors + 5–8 youths with lived experience; wks 2–4 a feasibility pilot (18+ or with consent) vs a static resource card, measuring 7-day contact / show-up, Wingman completion and GHSQ. Kill it if there's no lift.
- **Cost:** a static PWA, with an optional model call only for the rehearsal drawer. Under S$400/yr per 10,000 sessions (estimate); S$0.15 per printed card.
