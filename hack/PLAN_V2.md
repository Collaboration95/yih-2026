# PLAN v2: re-run against the official problem statement

Read first: hack/PROBLEM_STATEMENT.md (the official Mental Health brief), then RUBRIC.md, EVENT.md and PLAN.md. The methodology is unchanged from PLAN.md: research → divergent ideation → Astra review → Opus scoring/culling → evolution → Opus review thread → Neon judge panel. What's new is the problem statement, which is now the primary gate.

**Hard deadline: Wed 9 Dec 12:00 PM SGT.**

## Phase A: ideation v2 (now → about 23:30 Tue)
Work lives in `hack/v2/`. Never delete v1 work.

1. **Research refresh (parallel):**
   - Find and verify the three organiser references: the Beyond the Label FY2025 evaluation (94.1% figure), the MOH National Mental Health & Well-Being Strategy, and the NUS FASS stigma / self-reliance / help-seeking research.
   - Collect evidence on what changes *behaviour* (not awareness): contact-based stigma reduction, bystander/gatekeeper training (e.g. MHFA, QPR), help-seeking interventions, inclusion and belonging.
   - Find Singapore programmes that already do this (Beyond the Label, CHAT, TOUCH, Limitless, peer-supporter programmes, MOE/IHL peer support, PA youth networks).
   - Learn the curating partners (Care Community Services Society, IMPART, Together for Good, PA Youth Movement Sengkang East). Their programmes are realistic pilot partners.
2. **Re-score everything from v1** (92 gen-1 ideas, the bench, and the 3 finalists Hi-Lite, Worry Bird, Parrot First) against the PS gate. Expect Hi-Lite (offering support) and Parrot First (help-seeking) to fit. Worry Bird (self-help worry) likely needs mutating toward inclusion or support, or it drops out.
3. **New divergent ideation aimed at the HMW**, across angles: everyday micro-practice of empathy; inclusion moments in CCA, class and NS; making help-seeking visibly normal or strong; peer-to-peer; parents and families; non-tech in physical spaces; "impossible before LLMs"; cute or character-led.
4. **Astra review, then Opus scoring** (RUBRIC + PS gate + W·R·C·L·B), then **evolution** (Neon mutate, Astra re-check, Opus re-score) for 2 generations, with the review thread red-teaming each generation.
5. **Funnel to the TOP 3.** For each one, write `hack/v2/finalists/<slug>/SPEC.md` and `PACK.md` (5-min presentation storyboard, wow moment, paper/evidence slide, Q&A, PS-outcome mapping, comparison table, cost) and a lean audited wireframe in `hack/v2/wireframes/<slug>/`. Then run the 5-persona Neon judge panel → `hack/v2/FINAL_EVAL.md`.
6. Write **`hack/v2/TOP3.md`**: slug, name, ≤2-line pitch, PS outcomes hit, and whether it reuses an existing repo (hi-lite / worry-bird / parrot-first) or needs a new one. Log "TOP3 READY" in STATUS.md. The root-thread supervisor then launches the build threads.

## Phase B: three Opus build loops (as soon as TOP3 is ready → 07:00 Wed)
There is one public GitHub repo and one Opus T3 thread per finalist. The brief template is in `hack/v2/BUILD_THREAD_BRIEF_TEMPLATE.md`. In short:
- **Coding:** Gemini 4 Neon swarms write all the code. There's no code review: it just has to work.
- **UI/UX audit:** GPT-6.2 Sol (xhigh, priority) and GPT-6.2 Astra audit UI/UX only.
- **UI/UX:** Opus, styled on Prompt-Fu.
- **README:** in Prompt-Fu's "golden" format.
- **Each loop:** build → smoke-check → UI/UX audit → judge panel → EVAL → repeat. Each thread runs its own heartbeat.
- **Deploy:** AWS Lightsail (needs IAM permission; see STATUS). The fallback is a Tailscale Funnel link.

## Phase C: media (07:00 → about 10:30 Wed)
Each finalist gets:
- a product demo video and a tooltip walkthrough video;
- the **official deliverables**: a ≤5-min presentation video and a deck PDF.

The production rules:
- Neon agents plan the shot framing first, then Opus agents produce the video.
- Every changed frame is audited by Neon swarms, then fixed and re-rendered.
- No zoom and no crops; fonts must be readable at full frame.

The team submits one idea by 12:00.
