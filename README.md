# Youth Impact Hack 2026 — Mental Health track

Ideation, research, wireframes and submission material.
See hack/PLAN.md for the plan and hack/IDEAS.md for the idea board.

## Demo apps (build phase)
Each finalist is a phone-sized Vite + React demo in `apps/<slug>/`. It runs in **scripted demo mode** with no API key and no network.

| App | Run | URL |
|---|---|---|
| Hi-Lite | `cd apps/hi-lite && npm install && npm run dev` | http://localhost:5181/?demo=1 |
| Worry Bird | `cd apps/worry-bird && npm install && npm run dev` | http://localhost:5182/?demo=1 |
| Parrot First | `cd apps/parrot-first && npm install && npm run dev` | http://localhost:5183/?demo=1 |

- Add `&clean=1` to hide the "demo" tag when filming.
- Live AI mode: put `ANTHROPIC_API_KEY=...` in `apps/<slug>/.env.local`. That file is gitignored and the key stays server-side.
- `npm run shots` walks the flow headlessly and writes `apps/<slug>/shots/`.
