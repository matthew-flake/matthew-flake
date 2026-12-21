# Matthew Flake

**Engineer by day. ComfyUI and graphics in the evenings and at weekends.**

I work on technical projects for a living. Graphics are my passion and hobby, the thing I come back to in the evenings and at weekends. ComfyUI is where the two meet: I approach AI image creation the way an engineer would, step by step and node by node, testing what actually works.

I write for people who want to understand what they are clicking, not just copy someone else's settings. Every workflow in my books has been tested, and readers can download it, run it and make it their own. No "magic prompts", just ready-to-use files, a clear glossary and plain explanations of why each step works.

> *Matthew Flake* is the pen name I publish my ComfyUI books under. I keep personal details off public profiles, so everything here is about the work.

📍 Poland (CET)

---

### Portfolio 2026

[![Portfolio 2026: every image and page made in ComfyUI](https://github.com/matthew-flake/portfolio/raw/main/pages/01_cover.png)](https://github.com/matthew-flake/portfolio)

Twenty-eight projects in five parts, one recurring cast of original characters, products and places:

- **Part 1 · stills (01–12):** a stylised character with consistent scenes, a sketch-to-render house, one product in three campaign looks, game art studies (vehicles, skins, icons, casual mobile, an anime character with three skins) and a process page with rejected first versions. Made on an 8 GB GPU with core nodes, page layouts included; the workflow for each image is in the repo.
- **Part 2 · motion and sound (13–19):** the same cast in Wan 2.2 image-to-video and Animate, a talking NPC (Qwen3-TTS voice design + InfiniteTalk lip sync), a product film with sound (LTX-2), a game theme (ACE-Step), reference edits and eight image models on one brief with measured times.
- **Part 3 · new models (20–24):** 3D assets from one image (TRELLIS.2, Pixal3D), character sheets and a team shot with the new edit models (FLUX.2 / FLUX 3 [klein], Qwen-Image 2.1), a house relit through the seasons, product shots and MiniMax H3 video.
- **Part 4 · 15-second ads (25):** four complete ads (Lumen, Smocza Iskra, Ermine Tea, Forest Pals / Leśne Ludki in EN and PL): a designed voice-over or a sung jingle (Qwen3-TTS, ACE-Step), music, keyframes (FLUX.2 [klein]) and shots with sound (LTX-2), cut together with my own script. The brands are fictional and every end card says "AI-generated".
- **Part 5 · fashion and product (26–28):** a packshot put on a synthetic model (FLUX.2 [klein] 4B with two references), one handbag in four colourways, lifestyle scenes, and a measured quality check: face SSIM, garment colour difference, silhouette IoU and clasp colour, with the rejected versions shown next to the kept ones. Made on the same 8 GB GPU; two ready-to-use workflows and the measuring script are in the repo.

Parts 2 and 3 ran on a rented A40 through my API test runner. The test report lists what failed and what drifted, not only what worked.
→ [**matthew-flake/portfolio**](https://github.com/matthew-flake/portfolio) · [PDF](https://github.com/matthew-flake/portfolio/raw/main/matthew-flake-portfolio-2026.pdf)

### What I work with

- **Workflows:** text-to-image, img2img, inpainting / outpainting, ControlNet, LoRA, hi-res fix, 4× print upscaling, seamless textures, background removal
- **Consistent characters:** reference latents and multi-reference edit models (FLUX.2 / FLUX 3 [klein], Qwen-Image 2.1) for turnarounds, character sheets, skins and outfit changes
- **Video, voice and 3D:** Wan 2.2 (I2V, Animate), InfiniteTalk, LTX-2, MiniMax H3, Qwen3-TTS, ACE-Step, TRELLIS.2, Pixal3D
- **Workflows as code:** workflows generated from Python schemas, shipped in UI and API format, with checksums and versions
- **Automation:** a test runner that converts UI workflows to API format, checks for missing nodes, queues jobs through `/prompt` grouped by model and logs status and time per job (196 cloud jobs in two runs); CSV-driven series; release scripts
- **QA & licensing:** "the job finished" is not "the result is right", so every output is checked by eye or by length after the run (in the first cloud run, 10 jobs the runner marked OK were blank canvases or cut-short audio), and in product work also measured (face SSIM, colour difference, silhouette IoU); a written test report per repo; model licences checked before commercial use

### Repositories

| Repository | What it shows |
|---|---|
| [portfolio](https://github.com/matthew-flake/portfolio) | 28 projects in five parts: 82 stills and 30 layout pages, video and voice clips, music, two GLB models and four 15-second ads, made in ComfyUI; one API workflow per Part 1 image, a test report covering 196 cloud jobs, and an AI-generated label in the metadata of every image, clip and recording |
| [from-noise-to-income](https://github.com/matthew-flake/from-noise-to-income) | 21 tested workflows for the book's 20 projects (Z-Image-Turbo, FLUX.2 [klein]), plus a batch script and a release script |
| [node-by-node](https://github.com/matthew-flake/node-by-node) | 11 teaching workflows, from the first image to a full pipeline (SDXL, inpainting, ControlNet, LoRA, hi-res fix) |

### Reproducibility

Each repository includes a test report (`TESTED.md`) and a list of the exact model files (`MODELS.md`). The book packs also include checksums (`SHA256SUMS.txt`). The book workflows and the Part 1 portfolio workflows are provided in API format, and every Part 2 and Part 3 PNG carries the API prompt it was made with, so results can be rebuilt from the repositories. The Part 4 ad workflows are not published yet.

### Setup

The books, their companion packs and Parts 1 and 5 of the portfolio were made and tested on one local machine:

| Component | Spec |
|---|---|
| CPU | Intel Core i5-14400F |
| RAM | 32 GB |
| GPU | NVIDIA GeForce RTX 5060, 8 GB VRAM |
| OS | Windows 11, 64-bit |
| Software | ComfyUI 0.39, Python 3.12 |

All book workflows are tuned to run on 8 GB VRAM, with no cloud GPU needed. Parts 2 and 3 of the portfolio (video, voice, 3D and the newest edit models) ran on a rented NVIDIA A40 (48 GB) on RunPod. How each part was made, with software, method and measured times: [portfolio → How each part was made](https://github.com/matthew-flake/portfolio#how-each-part-was-made).

### Books

- **Node by Node. ComfyUI from Your First Image to Your Own Workflow** (2026). Polish edition: *Węzeł po węźle*
- **From Noise to Income: The ComfyUI Handbook** (2026)

### Tools

ComfyUI · ComfyUI API · Z-Image-Turbo · FLUX.2 / FLUX 3 [klein] · Qwen-Image · Krea 2 · SDXL · ControlNet · LoRA · Wan 2.2 · InfiniteTalk · LTX-2 · MiniMax H3 · SCAIL 2 · Qwen3-TTS · ACE-Step · TRELLIS.2 · Pixal3D · ffmpeg · RunPod · Python · Git
