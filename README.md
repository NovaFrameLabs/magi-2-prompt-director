# MAGI-2 Prompt Director 🎬

[![Hugging Face Space](https://img.shields.io/badge/🤗%20Hugging%20Face-Live%20Demo-ffd21e?style=flat-square)](https://huggingface.co/spaces/NovaFrameLabs/magi-2-prompt-director)
[![Magi2Online Studio](https://img.shields.io/badge/Magi2Online-Run%201080p%20MAGI--2-e2b86b?style=flat-square)](https://magi2online.com/?utm_source=github_repo)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

A free, zero-dependency, single-file **6-part cinema, native lip-sync, and Foley prompt builder** engineered specifically for **Sand AI's MAGI-2 (480B)** audio-video foundation model.

> **Live Web Tool (No Sign-Up):** [Magi2Online MAGI-2 Prompt Generator](https://magi2online.com/magi-2-prompt-generator?utm_source=github_repo) · **Hugging Face Space:** [NovaFrameLabs/magi-2-prompt-director](https://huggingface.co/spaces/NovaFrameLabs/magi-2-prompt-director)

---

## Why a 6-Part Prompt Structure for MAGI-2?

Sand AI's MAGI-2 renders **1080p 25fps video + synchronized 48kHz audio** (spoken dialogue, lip-sync, Foley, and room acoustics) in a single pass. Generic image-model prompts waste credits because they omit spoken-line timing and sound layers.

This builder structures every prompt into 6 deterministic layers:

1. **Subject & Framing** — Shot scale, subject identity, wardrobe, and composition.
2. **Camera Lens & Motion** — Focal length (`35mm anamorphic`, `85mm macro`), movement (`slow dolly-in`, `handheld`), and depth of field.
3. **Lighting & Atmosphere** — Key light temperature, rim lighting, steam/rain/particles.
4. **Quoted Spoken Dialogue** — Exact spoken lines wrapped in double quotes (`"..."`), budgeted at **~10–14 words per 5 seconds** for crisp native lip-sync.
5. **Tactile Foley Cue** — Specific physical sound sources (`espresso extraction hiss`, `light glass bottle tap`, `footsteps on wet stone`).
6. **Room Tone / Ambience** — Acoustic environment (`quiet studio room acoustics`, `close-mic indoor lavalier`, `no background music`).

### Supported MAGI-2 Workflows

- **Text-to-Video (4s–30s)** — Single-pass cinematic and multi-beat storytelling.
- **Image-to-Video** — Start frame + optional end frame continuity.
- **Omni-Reference (`@Image1` / `@Image2`)** — Automatic syntax prefixing to lock character face, wardrobe, and product identity.

---

## Quick Start (Zero Build, Zero Dependencies)

Open [`index.html`](index.html) directly in any modern browser, or host it anywhere static:

```bash
git clone https://github.com/NovaFrameLabs/magi-2-prompt-director.git
cd magi-2-prompt-director
open index.html
```

Or try the hosted version immediately:
- **Hugging Face Space:** https://huggingface.co/spaces/NovaFrameLabs/magi-2-prompt-director
- **Full AI Director + 10 Copy-Ready Recipes (Free, No Sign-Up):** https://magi2online.com/magi-2-prompt-generator?utm_source=github_repo

---

## Need to Render 1080p MAGI-2 Video Online Without a 480B GPU Cluster?

If you want to test your prompts on real **Sand AI MAGI-2 (480B)** inference without monthly subscriptions or credit resets:

- **[Magi2Online](https://magi2online.com/?utm_source=github_repo)** — Independent pay-as-you-go MAGI-2 web studio (one-time credit packs from **$4.90**, valid 365 days, $0 audio surcharge, automatic instant credit refund on failed renders, plus 1 free daily AI Start Frame preview).
- **Guides & Comparisons:**
  - [How to Use MAGI-2 Online (No Waitlist or Subscription)](https://magi2online.com/how-to-use-magi-2?utm_source=github_repo)
  - [MAGI-2 Native Lip-Sync & Foley Audio Guide](https://magi2online.com/magi-2-lip-sync-audio?utm_source=github_repo)
  - [MAGI-2 vs Kling 4.0 vs Veo 3.1 vs Sora 2 vs Seedance 2.5](https://magi2online.com/compare/magi-2-vs-kling-veo-sora?utm_source=github_repo)

---

## Disclaimer & License

- Operated independently by **NovaFrame Labs** ([Magi2Online](https://magi2online.com/?utm_source=github_repo)). Not affiliated with or endorsed by Sand AI.
- Released under the [MIT License](LICENSE).
