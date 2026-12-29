# Task specification: Communication

## Inquiry

What makes human communication work, how AI changes writing, listening, trust, and coordination, and what practices reliably improve shared understanding without ignoring power, hierarchy, and context?

## Intended reader and use

Curious builders, researchers, engineers, and general readers navigating human collaboration in an era of cheap AI-generated text and media, looking for an evidence-grounded mental model and practical habits they can test in real work.

## Output contract

- Canonical output: `src/content/docs/human-capabilities/communication.mdx`
- Route: `/human-capabilities/communication/`
- Navigation: Added to `Human Capabilities` in `astro.config.ts` and surfaced on `src/content/docs/index.mdx`.
- Exports: Standard Nimbus HTML, Markdown (`/human-capabilities/communication/index.md`), MDX, and `/llms.txt` exports generated from the canonical MDX source.

## Scope and time boundary

- Covers foundational psycholinguistics, organizational listening and voice research, multimedia cognitive load, Media Synchronicity Theory, and AI-Mediated Communication evidence through December 28, 2026.

## Exclusions

- Excludes corporate persuasion tactics, personality typologies, and unverified productivity or career claims.

## Research map

1. **Foundations of shared understanding:** Grounding and common ground (Clark & Brennan 1991); speaker and email egocentrism (Keysar & Henly 2002; Kruger et al. 2005).
2. **AI-Mediated Communication:** Definition (Hancock, Naaman, & Levy 2020); writing speed and quality gains (Noy & Zhang 2023); reader cleanup burden / workslop survey (BetterUp & Stanford 2025); smart-reply suspicion penalty (Hohenstein et al. 2023); AI label effect on feeling heard (Yin, Jia, & Wakslak 2024); workplace competence evaluation penalty (Reif, Larrick, & Soll 2025).
3. **Medium selection:** Conveyance versus convergence and five media capabilities (Dennis, Fuller, & Valacich 2008).
4. **Listening, questioning, and disagreement:** Workplace listening and episodic listening theory (Kluger & Itzchakov 2022); follow-up questions (Huang et al. 2017) paired with dyadic Social Relations Model critique (Kluger & Malloy 2019); interpersonal receptiveness (Minson & Chen 2022; Yeomans et al. 2020).
5. **Writing and presentations:** Dual-channel cognitive load, coherence, and redundancy principles (Mayer 2024).
6. **Skeptical counterevidence and structural limits:** Implicit voice theories and hierarchy-driven silence (Detert & Edmondson 2011); cultural context and conflicting incentives.

## Deliverables

- Canonical site page `src/content/docs/human-capabilities/communication.mdx`
- Two bespoke editorial visuals in `public/figures/human-capabilities/communication/` with provenance in `SOURCES.md`
- Navigation and homepage updates in `astro.config.ts` and `src/content/docs/index.mdx`
- Verified research state in `docs/research/human-capabilities/communication/state/`

## Visual contract

- **Figure 1 (`figure-1`):** `LandscapeOverview` editorial overview (`overview-v1.jpg`) with collapsible text overview.
- **Figure 2 (`figure-2`):** Native `ModelFlow` diagram of the four-step grounding loop.
- **Figure 3 (`figure-3`):** `SourceFigure` systems diagram (`ai-communication-paradox.jpg`) contrasting unedited AI broadcast with intentional grounding.
- **Comparison table (`medium-comparison`):** Native `ComparisonTable` inside `FocusCanvas` comparing four communication media across conveyance and convergence.
- **Figure 4 (`figure-4`):** Native `TasteVisual` (`kind="writing"`) comparing defensive pushback against conversational receptiveness.
- **Figure 5 (`figure-5`):** Native `TasteVisual` (`kind="writing"`) comparing AI-padded update bloat against a decision-ready human update.

## User-supplied facts

- User requested expanding Latent Light's Human Capabilities section with a deep-research guide on Communication matching the depth, evidence standards, and visual style of High Agency and Taste.

## Assumptions and decisions

- Reused established native components (`LandscapeOverview`, `ModelFlow`, `SourceFigure`, `ComparisonTable`, `FocusCanvas`, `TasteVisual`) so Markdown exports remain complete without new custom plugins.
- Kept BetterUp/Stanford (2025) explicitly labeled as a non-peer-reviewed industry-university survey and paired Huang et al. (2017) with Kluger & Malloy (2019) to preserve methodological nuance.

## Budget and checkpoints

- Completed in one deep primary-source verification pass (NCBI E-utilities, Crossref, OpenAlex, and direct BetterUp inspection), one visual-generation and review pass, and one full site validation and export verification pass.

## Success criteria

- Every consequential claim traces to an inspected source in `sources.jsonl` and `claims.jsonl`.
- Counterevidence and structural limits appear alongside main arguments.
- `validate_research.py`, `npm run validate`, `git diff --check`, live local preview (`HTTP 200`), and Markdown export checks all pass.
