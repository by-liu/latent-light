# Figure provenance: Decision Models

All three diagrams in this folder are original AI-generated architectural and conceptual illustrations created for Latent Light on December 24, 2026 from cited primary papers and public technical specifications:

- `llm-vs-decision-model.png`: Comparison of autoregressive LLM/VLM decoding versus single-pass System-One decision readout.
- `architecture-patterns.png`: Taxonomy of three single-pass decision model architectures (block-bidirectional shared-prefix backbones, final-token logit readout with LoRA, and compact frozen-reader heads / edge LFMs).
- `training-calibration.png`: Conceptual reliability calibration curve (proper scoring rules vs. RLHF overconfidence) paired with a confidence-gated hybrid System-1/System-2/human routing stack.
- `hybrid-cascades-open-world.png`: Architectural synthesis of open-world hybrid cascades pairing shared-prefix visual gating (`Visual Jev`, `JEV-as-a-Judge`) and closed-loop System 1.5 execution (`JeVLM`) with stability and security caveats (`JevBreak`).
- `video-ad-recognition-case-study.svg`: Original Latent Light SVG diagram (December 30, 2026) illustrating a single-VLM applied architecture for open-world video ad recognition combining a 1,001-way fast decision head, cached-KV generative fallback, and calibrated `Noul` self-verification.

## Original arXiv paper figures (bounded scholarly reference)

Copyright for the figures below remains with their respective paper authors; each is included unmodified from arXiv HTML for scholarly commentary and technical explanation:

- `jevlm-framework.png` & `jevlm-pilot.png`: Shihua Zhang, Haiquan Lu, and Xinchao Wang, *JeVLM: System 1.5 Made Easy for VLMs* (`https://arxiv.org/html/2612.04177v1/framework.png`, `https://arxiv.org/html/2612.04177v1/pilot_mode.png`).
- `jev-mem-arch.png`: Jiang et al., *Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents* (`https://arxiv.org/html/2609.23986v1/overall_structure.png`).
- `jevbreak-thresholds.png`: Birur, Kumar, Agarwal, and Harshangi, *JevBreak: Your Model, Their Decision* (`https://arxiv.org/html/2611.03759v1/figures/fig6_thresholds.png`).
