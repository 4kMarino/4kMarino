<p align="center">
  <img src="lockstep-logo.png" alt="Lockstep MLX" width="150" />
</p>

<h1 align="center">Marino4k · Lockstep MLX</h1>

<p align="center">
  <em>Apple Silicon MLX builds tuned and calibrated for daily-driver reliability, trimmed thinking bloat, and intact native speculative decoding in oMLX.</em>
</p>

<p align="center">
  <a href="https://huggingface.co/Marino4k"><img src="https://img.shields.io/badge/Hugging_Face-Marino4k-8B5CF6?style=flat-square" alt="Hugging Face" /></a>
  <a href="https://www.reddit.com/user/Marino4K"><img src="https://img.shields.io/badge/Reddit-u%2FMarino4K-334155?style=flat-square" alt="Reddit" /></a>
  <img src="https://img.shields.io/badge/Platform-Apple_Silicon_MLX-6366F1?style=flat-square" alt="Apple Silicon MLX" />
</p>

---

### Lockstep Releases

| Model | Quant | Speculative Decoding | What Lockstep Fixes |
| :--- | :--- | :--- | :--- |
| [**Qwen4-35B-A3B-Uncensored-Lockstep**](https://huggingface.co/Marino4k/Qwen4-35B-A3B-Uncensored-Lockstep-MLX-8bit) | 8-bit MLX | Bundled Lightning MTP (`175+ tok/s`) | Surgical top-layer LoRA (layers 32–39) for verbatim fidelity and ~35% fewer thinking tokens |
| [**Muse-Glimmer-1.5-30B-Uncensored-Lockstep**](https://huggingface.co/Marino4k/Muse-Glimmer-1.5-30B-Uncensored-Lockstep-MLX-6bit) | 6-bit MLX | Untouched weights for DFlash-2 (`60–88 tok/s`) | Calibrated `8/16/24/48` effort mapping eliminates blank-output freezes and trims ~33% thinking tokens |

### What "Lockstep" Means

1. **Behavior & Reliability** — Fixes everyday local-LLM failure modes (runaway scratchpad freezes, silent string rewrites, wasted thinking tokens) backed by transparent evals.
2. **Weights & Speculative Decoding** — Keeps draft acceptance and decode speed intact, only fusing surgical LoRAs when evals prove weight edits actually beat untouched calibration.
