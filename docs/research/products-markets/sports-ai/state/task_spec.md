# Task Spec: Sports AI

## Inquiry
Map U.S., China and global Sports AI products, companies, business models and the emerging role of world models and video models in sports, with minimal sports betting focus.

## Intended reader and use
AI builders, product thinkers and engineers looking for an evidence-grounded map of where Sports AI works commercially, where world and video models are entering sports, and what physical, economic and governance boundaries still hold.

## User-supplied facts
- Geographic emphasis: primarily U.S. and China, plus standout global companies from other regions.
- Depth balance: balanced across professional/broadcast/officiating and youth/amateur/consumer coaching, with a dedicated angle on world models and video models in sports.
- Sports betting kept minimal.

## Scope and time boundary
- Evidence cutoff: 2026-12-04.
- Covers 38 company groups (16 U.S., 8 China, 14 global across Europe, Israel, Japan and Australia) with dated financing/ownership disclosures and explicit evidence boundaries.

## Exclusions
- Sports betting operators and odds-modeling platforms are excluded as a primary category (noted only briefly where official league data rights underpin broader tracking companies).
- No live hardware measurements, sensor calibration tests or proprietary model benchmarks were executed.

## Output contract
- Canonical site page: `src/content/docs/products-markets/landscapes/sports-ai.mdx`.
- Hub card added to `src/content/docs/products-markets/landscapes/index.mdx` and sidebar entry in `astro.config.ts`.
- Complete Markdown export with zero raw component tags and all 38 explorer rows and 29 citations preserved.

## Deliverables
- Canonical MDX landscape page with `LandscapeOverview` figure and searchable `ResearchTable` explorer (including U.S./China `Company base` filter).
- Reviewed 16:9 overview illustration at `public/figures/landscapes/sports-ai-overview-v1.webp` and provenance record in `visuals/overview-prompt.md`.
- Updated `src/data/company-icons.json`, `docs/branding/company-icons.json` and `scripts/landscapes-content.test.mjs`.

## Research map
1. U.S. Sports AI companies (pro tracking, broadcast, youth cameras, wearables and consumer coaching).
2. China Sports AI companies (Olympic 3D broadcast, national-team training, smart campus PE exam automation and consumer fitness).
3. Global standout leaders across Europe, Israel, Japan and Australia.
4. World models and video models in sports (3D/4D Gaussian splatting, tactical counterfactual simulation and generative video physics failure boundaries).
5. Skeptical counterevidence (ML injury-prediction overfitting, NFLPA/NBPA CBA biometric privacy governance and broadcast occlusion limits).

## Visual contract
- `figure-1`: 5-layer editorial overview illustration (`public/figures/landscapes/sports-ai-overview-v1.webp`) visually inspected for spelling, legibility and boundary accuracy, paired with complete text equivalent in `sports-ai.mdx`.

## Assumptions and decisions
- Used `basesJson` in `ResearchTable` to provide optional U.S. and China base filtering without equating company base with exclusive sales market.
- Used reviewed plain-text initials fallback in `company-icons.json` for newly added companies rather than reproducing unreviewed third-party logos.

## Budget and checkpoints
- Completed in 3 focused web-research waves (company/funding verification, China & world/video models, skeptical/physics critiques), followed by overview generation, page authoring, hub/test integration and full validation.

## Success criteria
- `npm run validate` passes (deployment tests, content tests including `sports-ai`, `astro check`, production build and `nimbus-docs lint`).
- `validate_research.py docs/research/products-markets/sports-ai` passes with zero errors.
- Live `/products-markets/landscapes/sports-ai/` HTML, image and Markdown export verified on loopback port 4327.
