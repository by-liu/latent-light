# Communication visual sources and provenance

All raster assets in this directory are original AI-generated editorial
illustrations synthesized for Latent Light on 2026-12-28. They are not
reproduced third-party figures and do not depict measured experimental curves.

## `overview-v1.jpg`

- **Page anchor:** `figure-1` in `src/content/docs/human-capabilities/communication.mdx`
- **Provenance:** Latent Light synthesis (image-model editorial illustration)
- **Model / tool:** Nano Banana (`image-generator`)
- **Date created:** 2026-12-28
- **Prompt summary:** 16:9 warm cream editorial infographic poster titled "Communication: Building shared understanding in the AI era", depicting two collaborators across a studio table whose draft fragments and speech bubbles pass through a prism into a shared diagram, paired with four concise callout cards ("WHAT IT IS", "WHY AI CHANGES THE STAKES", "HOW TO BUILD IT", "KEEP PERSPECTIVE") and a bottom "Frame -> Share -> Check -> Align" loop.
- **Review:** Visually inspected at high resolution; zero typos, balanced margins, legible contrast, complete text equivalent provided in the page alt text and `<details>` overview block.

## `live-voice-dynamics.jpg`

- **Page anchor:** `figure-3` in `src/content/docs/human-capabilities/communication.mdx`
- **Provenance:** Latent Light synthesis (image-model conceptual diagram informed by Stivers et al. 2009, Levinson & Torreira 2015, Schroeder & Epley 2015, Kumar & Epley 2021, and Clark & Brennan 1991)
- **Model / tool:** Nano Banana (`image-generator`)
- **Date created:** 2026-12-28
- **Prompt summary:** 16:9 minimalist editorial diagram titled "Why Live Voice Works Differently From Writing" with two horizontal bands: a real-time turn-taking overlap timeline (Speaker A speaking, Listener B predicting turn end and planning reply over >600 ms in parallel, ~200 ms gap, Listener B replies) above two balanced cards ("What Live Voice Adds" and "What Live Voice Demands").
- **Review:** Visually inspected at high resolution; zero typos, crisp visual alignment, complete alt text and adjacent prose explain every node and empirical source.

## `ai-communication-paradox.jpg`

- **Page anchor:** `figure-7` in `src/content/docs/human-capabilities/communication.mdx`
- **Provenance:** Latent Light synthesis (image-model systems diagram informed by Noy & Zhang 2023, BetterUp/Stanford 2025, Hohenstein et al. 2023, Yin et al. 2024, and Reif et al. 2025)
- **Model / tool:** Nano Banana (`image-generator`)
- **Date created:** 2026-12-28
- **Prompt summary:** 16:9 minimalist editorial systems diagram titled "The AI Communication Paradox: Cheap Polish, Fixed Attention", branching from "1. Generation Cost Collapses" into a coral top path ("Unedited Broadcast" -> "2. Fixed Reader Attention" -> "3. Trust & Evaluation Penalty") and a teal bottom path ("Intentional Grounding" -> "2. Human Editing & Compression" -> "3. Shared Understanding").
- **Review:** Visually inspected at high resolution; zero typos, clean visual hierarchy, accessible alt text and adjacent prose explain every node and empirical source.

## Video overview & poster (`public/media/communication/the-ai-communication-paradox-poster.webp`)

- **YouTube ID:** `WUcFxrM2a_I` (uploaded to pinned `AInvest` channel `UCKNfvBCp4bGDwnSR6FkHZyA` on 2026-12-28 with English SRT captions; published `public`)
- **Video source:** Generated with Google NotebookLM from `output/communication-in-the-ai-era.pdf` (8:52, 1280×720). Original `.mp4` and `.srt` files remain outside Git in `output/`.
- **Poster & YouTube thumbnail:** Generated with Nano Banana (`image-generator`), scaled to 1280×720 WebP (`31 KB`) for `public/media/communication/the-ai-communication-paradox-poster.webp`.
- **Transcript:** Automatically transcribed with `faster-whisper` (`base.en`) and normalized for proper names and paragraph breaks.
