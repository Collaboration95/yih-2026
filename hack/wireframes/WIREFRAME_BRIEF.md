# Wireframe brief (all finalists)

The user **hates HTML slop.** These are lean wireframes of ONE main flow, not a landing page.

## Must
- One self-contained `index.html` per finalist in `hack/wireframes/<slug>/`. Inline CSS + vanilla JS. No frameworks, no CDN except one Google Font if needed. Opens from a local static server.
- A **phone frame** (~390×780) centred on a plain warm off-white page. Click/tap or press → to advance through the screens of the main flow. A tiny dot pager at the bottom. ← goes back.
- **5–7 screens** that match the spec's flow exactly, including **one** calm "still" safety screen. It's reachable but not the last screen; the last screen is the human/payoff moment.
- **Character-led:** the mascot is an inline SVG drawn with simple shapes (round body, big eyes, one signature prop). Give it 3–4 poses or expressions across screens. Simple CSS transitions only (gulp, squeak, hop, still). The character does the explaining through pose, not text.
- **Almost no copy:** ≤6 words of UI text per screen (sample user-typed content and button labels excepted). No headings like "Welcome to…", no feature bullets, no taglines, no "AI-powered", no lorem ipsum, no emoji soup.
- Palette: an off-white background, one ink colour, ONE accent colour per product, soft greys. Rounded but not bubbly. Generous whitespace. System font or one rounded sans.
- Sample content is realistic SG student content (H2 Chem, prelims, book-in, mum), written plainly. No generated Singlish parody.
- Accessible: real buttons, visible focus, `prefers-reduced-motion` respected, contrast ≥ 4.5:1 for text.

## Must not
- No gradients everywhere, glassmorphism, drop-shadow stacks, confetti spam, or dashboard chrome.
- No nav bars, settings, onboarding carousels, or extra features beyond the flow.
- Never use the retired IMH number 6389 2222. Crisis numbers: SOS 1767, SOS CareText (WhatsApp 9151 1767), mindline 1771, 995.

## Deliver
`index.html` + a 5-line `README.md` (what each screen is). Keep the file under ~500 lines.
