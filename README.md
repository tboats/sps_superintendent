# Ben Shuldiner Public-Record Profile & Policy Simulation Kit

> **Interactive HTML Report (GitHub Pages):** https://tboats.github.io/sps_superintendent/  
> **Share With QAE Families / Any AI:** https://tboats.github.io/sps_superintendent/#ask-ai ([`HOW-TO-SHARE.md`](./HOW-TO-SHARE.md) · [`prompt.txt`](./prompt.txt) · [`llms.txt`](./llms.txt))  
> **Scope:** Independent, source-verified research dossier and stakeholder-simulation framework for **Benjamin O. "Ben" Shuldiner**, Superintendent of Seattle Public Schools (effective February 1, 2026; formerly Lansing School District Superintendent, 2021–2026; NYC Panel for Educational Policy appointee, 2015–2018; ASCD President, 2016–2018; Founding Principal of HSPS Brooklyn, 2003–2013).  
> **Cutoff Date:** December 19, 2026 (incorporating the December 16, 2026 SPS Board preliminary school-merger presentation and 144-page official PDF).

---

## Integrity, Ethics & Disclaimer

This repository/folder is built strictly for **public-interest education policy analysis** — understanding how a public executive evaluates policy briefs, community feedback, and school-closure decisions based on his documented public record.

- **Verified Record vs. Simulation:** Facts, dates, votes, transcripts, and short attributed quotes come from public records, journalism, newsletters, and official district documents. Any simulated reaction, predicted monologue, or scoring matrix is explicitly labeled **`[INFERRED SIMULATION]`** — these are analytical models, **never** real statements by Ben Shuldiner.
- **No Impersonation / No Private Data:** Contains zero private emails, non-public records, residential addresses, or personal contact data. Do not use `simulation-prompt.md` to fabricate real-world quotes or impersonate a living person.
- **Fair Use & Attribution:** Full copyrighted news articles are **not** reproduced here. Short attributed excerpts are cited with direct source links and bibliographic metadata.
- **Analyst-Derived Weights:** Numeric weights (`0.0–1.0` and `1–5` ratings) in `data/persona-spec.json` and `school-closures-analysis.md` are analyst-derived calibrations anchored to observed 2003–2026 behavior — not self-reported figures.
- **Pending Verification Caveats:** Key archival caveats (notably NYC PEP Feb. 28, 2018 signed roll-call PDFs, *Lansing State Journal* paywalled items, and untranscribed YouTube audio) are transparently documented in [`verification-and-red-team.md`](./verification-and-red-team.md).

---

## Quick Start: Simulate a Reaction to Any Document

1. **With any LLM (Claude, Gemini, ChatGPT, etc.):**
   - Attach or paste [`simulation-prompt.md`](./simulation-prompt.md) as the system prompt (and optionally attach [`data/persona-spec.json`](./data/persona-spec.json) + [`school-closures-analysis.md`](./school-closures-analysis.md) for maximum grounding).
   - Provide the target document (policy brief, parent letter, Board motion, op-ed, or spoken hearing script) plus the venue/audience context (e.g., `"Jan 9, 2027 QAE public hearing"` or `"private email to Superintendent"`).
   - The prompt forces strict epistemic labeling (`[INFERRED SIMULATION]`), evaluates which claims land vs. bounce, predicts Shuldiner's likely **mode switch** (`Consensus` vs. `Tactical Pivot` vs. `Defensive Lockdown` vs. `Repair`), and proposes honest, higher-leverage revisions.
2. **Programmatic Pipelines:** Load [`data/persona-spec.json`](./data/persona-spec.json) directly into your evaluation script.

---

## Top-Line Findings Snapshot

| Dimension | Headline Evidence-Backed Finding |
| :--- | :--- |
| **Credentials & Research Output** | A.B. *magna cum laude*, Harvard (1999); MS.Ed., Baruch College (no PhD/EdD). **0 peer-reviewed papers, 0 books, 0 dissertations**; 1 co-authored non-peer-reviewed *Educational Leadership* article (Apr. 2020, `peerreviewed: "F"`). |
| **23-Year Closure Arc** | Small-school founder (`17K546` HSPS, Wingate carve-out, 2003) → NYC PEP appointee (`YEA` on Jun 2015 SA Midwood; deduced `YEA` on 10 approved + 2 deadlocked Feb 2018 closures, *pending signed DOE PDFs*) → Lansing Reo & Kendon closures (**Dec 16, 2022**) → Seattle 9-closure / 11-receiving proposal (**Dec 16, 2026**). |
| **Core Operating Style** | Pragmatic executive consolidator wearing a *Whole Child* / *tikkun olam* moral mantle. Disarmingly candid on flaws (*"Are we bloated? Yes."*), high execution speed, coalition-loyal, tactically reversible via carve-outs when confronted with **hard operational/walkthrough facts**, **NOT** by pure fiscal critiques or abstract meta-analyses. |
| **Verbal Thermostat** | Across ~39,125 parsed live SPS Board words, his consensus tag **`"right?"`** dropped **44×** — from **`4.4 / 1k words`** on onboarding persuasion (Feb. 4, 2026) to **`0.1 / 1k words`** defending the Dec. 16 school-merger proposal. |
| **Highest-Leverage Inputs** | (1) **In-person physical walkthrough + sightline/kitchen/play audit** (`5/5`), (2) **SpEd / IDEA / Medically Fragile operations memo** (`5/5`), (3) **His own rulebook math** (e.g., `0.5 FTE` music dilution, WSS Year 2 cliff), (4) **Quantified barrier revolt** (`98%` I-5 survey + alternate campus). |
| **Lowest-Leverage / Backfire Inputs** | (1) **Accusing him of hiding a secret budget motive**, (2) **Pure fiscal-savings critiques** (`"net zero"` deflection), (3) **Academic `SD/year` headlines or Chicago-only analogies**, (4) **Hostile `"Save Our School"` moral petitions** (triggers lockdown). |
| **Watch-Outs from Lansing** | 2022 `\$129.7M` bond's 7 named items escalated to **`\$151.76M+`**; graduation rose `62.1% → 93.81%` (post-exit) alongside **59% chronic absenteeism** & low M-STEP scores; **50+ central-office cuts** followed **14 weeks after he left** due to a post-ESSER structural deficit (~`\$20M` implied gap). |

---

## Directory Map

```text
ben-shuldiner-profile/
├── README.md                              # Front page, ethics disclaimer, quick start & snapshot
├── profile.md                             # Master synthesis profile (bio, axioms, voice, Lansing->Seattle)
├── school-closures-analysis.md            # 23-yr closure arc, PDF zero-hit audit, pivot tree, 8-doc matrix
├── simulation-prompt.md                   # Copy-paste LLM system prompt & reaction-scoring rubric
├── simulation-dry-run-qae-hay.md          # Applied dry-run on QAE->John Hay Brief, Exec Summary & Lit Review
├── verification-and-red-team.md           # 45-item cross-dossier audit, false attributions & open gaps
├── data/
│   ├── persona-spec.json                  # Machine-readable persona weights, triggers & rhetorical markers
│   ├── closure-matrix-oct-vs-dec-2026.csv # Oct vs. Dec 16, 2026 SPS 10-pairing metrics & pivots
│   └── sources-catalog.csv                # Deduplicated registry of unique cited public URLs
└── evidence/
    ├── 01-bio-nyc-early-career.md         # Background, HSPS, NYC PEP/BERS votes, Hunter, ASCD (1977-2021)
    ├── 02-writings-papers-opeds.md        # Academic nulls, op-eds, ASCD, 12 Lansing & 35 SPS newsletters
    ├── 03-lansing-record.md               # Lansing SD tenure, closures, bonds, ESSER cliff, departure (2021-26)
    ├── 04-seattle-tenure-2026.md          # SPS hiring, 100 days, budget, tech/AI, SEA union, Board (2025-26)
    ├── 05-seattle-closures-2026.md        # Oct->Dec 16 proposal, 144-page PDF audit, Policy 6883, hearings
    └── 06-speeches-interviews.md          # 55 speeches/podcasts/interviews + ~39K parsed SPS Board words
```

*Standalone GitHub tip:* This folder contains zero local paths or external workspace dependencies and can be published inside a larger analysis repo or split directly into its own standalone GitHub repository.
