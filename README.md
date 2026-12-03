# Matthew Flake

**Engineer by day. ComfyUI and graphics in the evenings and at weekends.**

I work on technical projects for a living. Graphics are my passion and hobby, the thing I come back to in the evenings and at weekends. ComfyUI is where the two meet: I approach AI image creation the way an engineer would, step by step and node by node, testing what actually works.

I write for people who want to understand what they are clicking, not just copy someone else's settings. Every workflow in my books has been tested, and readers can download it, run it and make it their own. No "magic prompts", just ready-to-use files, a clear glossary and plain explanations of why each step works.

> *Matthew Flake* is the pen name I publish my ComfyUI books under. I keep personal details off public profiles, so everything here is about the work.

📍 Poland (CET)

---

### Portfolio 2026

[![Portfolio 2026: every image and page made in ComfyUI](https://github.com/matthew-flake/portfolio/raw/main/pages/01_cover.png)](https://github.com/matthew-flake/portfolio)

Eleven small projects: a stylised character with consistent scenes, a sketch-to-render single-family house, one product in three campaign looks, and a set of game art studies (vehicles and naval key art, vehicle skins and icon sets, casual mobile assets with a before-and-after makeover, an anime character with three skins, environments, expressions and fishing key art in two styles), plus a process page showing rejected first versions. Every image and every page of the layout was made in ComfyUI on an 8 GB GPU, and the workflow for each one is in the repo.
→ [**matthew-flake/portfolio**](https://github.com/matthew-flake/portfolio) · [PDF](https://github.com/matthew-flake/portfolio/raw/main/matthew-flake-portfolio-2026.pdf)

### What I work with

- **Workflows:** text-to-image, img2img, inpainting / outpainting, ControlNet, LoRA, consistent characters with reference latents, hi-res fix, 4× print upscaling, seamless textures, background removal
- **Workflows as code:** workflows generated from Python schemas, shipped in UI and API format, with checksums and versions
- **Automation:** batch runs through the ComfyUI `/prompt` API, CSV-driven series, release scripts
- **QA & licensing:** every workflow tested end to end, with a written report; model licences checked before commercial use

### Repositories

| Repository | What it shows |
|---|---|
| [portfolio](https://github.com/matthew-flake/portfolio) | 34 images and 15 layout pages, all made in ComfyUI, including game art studies and a process page, with one API workflow per image (Z-Image-Turbo, FLUX.2 [klein] 4B) |
| [from-noise-to-income](https://github.com/matthew-flake/from-noise-to-income) | 21 tested workflows for the book's 20 projects (Z-Image-Turbo, FLUX.2 [klein]), plus a batch script and a release script |
| [node-by-node](https://github.com/matthew-flake/node-by-node) | 11 teaching workflows, from the first image to a full pipeline (SDXL, inpainting, ControlNet, LoRA, hi-res fix) |

### Reproducibility

Each repository includes a test report (`TESTED.md`) and a list of the exact model files (`MODELS.md`). The book packs also include checksums (`SHA256SUMS.txt`). Every workflow is provided in API format, so any result can be rebuilt from its repository.

### Setup

Everything here, from the book examples and companion packs to the portfolio pieces, was made and tested on one local machine:

| Component | Spec |
|---|---|
| CPU | Intel Core i5-14400F |
| RAM | 32 GB |
| GPU | NVIDIA GeForce RTX 5060, 8 GB VRAM |
| OS | Windows 11, 64-bit |
| Software | ComfyUI 0.39, Python 3.12 |

All workflows are tuned to run on 8 GB VRAM, with no cloud GPU needed.

### Books

- **Node by Node. ComfyUI from Your First Image to Your Own Workflow** (2026). Polish edition: *Węzeł po węźle*
- **From Noise to Income: The ComfyUI Handbook** (2026)

### Tools

ComfyUI · ComfyUI API · Z-Image-Turbo · FLUX.2 [klein] · SDXL · ControlNet · LoRA · Python · Git
