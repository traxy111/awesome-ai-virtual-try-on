# Awesome AI Virtual Try-On (VTON) Tools & Models

A curated index of open-source virtual try-on diffusion models, academic VTON datasets, and hosted AI clothes-changer web tools — with neutral comparisons across pricing models and privacy practices.

<p align="center">
  <a href="https://privatetryon.com/ai-clothes-changer?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_vton&amp;utm_content=card_tryon"><img src="assets/cards/try-on.svg" width="32%" alt="AI Clothes Changer: No-subscription outfit styling preview"></a>
  <a href="https://privatetryon.com/guides/best-ai-virtual-try-on-tools-2026?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_vton&amp;utm_content=card_compare"><img src="assets/cards/comparisons.svg" width="32%" alt="2026 Tool Benchmarks: Pricing, privacy & BitStudio alternatives"></a>
  <a href="https://github.com/traxy111/awesome-ai-virtual-try-on/issues/new?template=tool-submission.md"><img src="assets/cards/contribute.svg" width="32%" alt="Submit Model / App: Open-source VTON weights or tools"></a>
</p>

> **Scope Note:** Image-based AI virtual try-on tools render **visual outfit styling previews** (how a garment color, drape, or style looks on a person photo). They do **not** measure body dimensions or guarantee physical garment sizing and fit.

---

## Contents

- [Open-Source Virtual Try-On Models](#open-source-virtual-try-on-models)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Hosted AI Virtual Try-On & Clothes Changer Tools](#hosted-ai-virtual-try-on--clothes-changer-tools)
- [Guides & Tool Comparisons](#guides--tool-comparisons)
- [Contributing](#contributing)

---

## Open-Source Virtual Try-On Models

- [IDM-VTON](https://github.com/yisol/IDM-VTON) — ECCV 2024 diffusion model improving garment fidelity in the wild via semantic/detail attention conditioning (`TryonNet` + `IP-Adapter`).
- [CatVTON](https://huggingface.co/zhengchong/CatVTON) — Concatenation-based lightweight VTON diffusion model (~899M parameters) eliminating extra ReferenceNet/ControlNet modules for fast 1024×768 inference.
- [OOTDiffusion](https://github.com/levihsu/OOTDiffusion) — Outfitting fusion latent diffusion pipeline supporting upper-body, lower-body, and full-dress controllable virtual try-on.
- [Leffa](https://github.com/franciszzj/Leffa) — Learning flow fields in attention (CVPR 2025) for controllable person-image generation and virtual try-on with reduced texture distortion.
- [FitDiT](https://github.com/BoyuanJiang/FitDiT) — DiT-based high-resolution virtual try-on model tailored for garment proportion and fine fabric details.
- [Kolors Virtual Try-On](https://huggingface.co/spaces/Kwai-Kolors/Kolors-Virtual-Try-On) — Kwai Kolors' hosted interactive Space demonstrating high-resolution multilingual garment-to-person synthesis.
- [HR-VITON](https://github.com/sangyun884/HR-VITON) — ECCV 2022 high-resolution warping and try-on baseline (`1024×768`) widely used for VITON-HD comparisons.
- [LaDI-VTON](https://github.com/miccunifi/LaDI-VTON) — Latent diffusion + textual inversion baseline for upper-body and full-outfit virtual try-on.

## Datasets & Benchmarks

- [VITON-HD](https://github.com/shadow2496/VITON-HD) — Standard 1024×768 paired/unpaired upper-body front-view virtual try-on benchmark dataset (~13.6k image pairs).
- [DressCode](https://github.com/aimagelab/dress-code) — Multi-category high-resolution fashion try-on dataset (~53k pairs) covering tops, bottoms, and dresses.
- [DeepFashion](https://mmlab.ie.cuhk.edu.hk/projects/DeepFashion.html) — Large-scale clothing attribute, landmark, and multi-pose retrieval dataset from CUHK MMLab.

---

## Hosted AI Virtual Try-On & Clothes Changer Tools

| Tool | Primary Focus | Entry / Free Preview | Pricing Structure | Privacy / Account Notes |
|---|---|---|---|---|
| [BitStudio](https://bitstudio.ai/) | Consumer AI clothes changer & fashion editorial shoots | Limited free credits on signup | Recurring credit subscriptions | Account required; cloud gallery workflows |
| [MagicHour](https://magichour.ai/) | General AI video, face & clothes swap web studio | Free trial credits on signup | Monthly/annual tiers | Account required; cloud workspace history |
| [FASHN AI](https://fashn.ai/) | High-throughput API & studio for fashion brands | Trial credits on signup | Pay-as-you-go API & Pro tiers | Designed for commercial catalog & API pipelines |
| [Kling AI](https://klingai.com/) | Multimodal video & virtual try-on suite | Daily login credits | Monthly subscription tiers | Account required; cloud asset storage |
| [Botika](https://www.botika.io/) | E-commerce AI fashion model swap for Shopify stores | Demo / trial | Monthly merchant plans | Built specifically for online apparel storefronts |
| [Private Try-On](https://privatetryon.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=table_pt) | Privacy-focused personal outfit previews | 1 no-signup watermarked preview + 1 verified-account try-on free | One-time packs (`$4.99` / `$9.99`) or optional Pro (`$24.99` / `$45.99` per month) | No card required to try; non-recurring packs available |

---

## Guides & Tool Comparisons

Independent benchmarks, safety notes, and retailer-specific styling workflows on [Private Try-On](https://privatetryon.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=footer_home):

**Comparisons & Alternatives**
- [Best AI Virtual Try-On Tools (2026)](https://privatetryon.com/guides/best-ai-virtual-try-on-tools-2026?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=guide_best) — Side-by-side feature, watermark, and pricing breakdown
- [Private Try-On vs. BitStudio](https://privatetryon.com/alternatives/bitstudio?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=alt_bitstudio) — One-time packs vs subscription credit workflows
- [Private Try-On vs. MagicHour](https://privatetryon.com/alternatives/magichour?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=alt_magichour) — Focused outfit styling vs general media suite

**Workflows & Trust Notes**
- [AI Clothes Changer Workspace](https://privatetryon.com/ai-clothes-changer?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=tool_changer) — Try tops, dresses, or outerwear visually from a photo
- [Try On SHEIN Clothes Before Buying](https://privatetryon.com/try-on/shein-clothes?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=tryon_shein) — Styling preview workflow using product photos
- [AI Model Photos for Shopify Stores](https://privatetryon.com/sellers/ai-model-photos-shopify?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=sellers_shopify) — Merchant product catalog workflow overview
- [Is Private Try-On Safe?](https://privatetryon.com/is-private-try-on-safe?utm_source=github&utm_medium=referral&utm_campaign=awesome_vton&utm_content=safety) — Data handling, consent boundaries, and deletion policy

---

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) or [open a submission issue](.github/ISSUE_TEMPLATE/tool-submission.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
