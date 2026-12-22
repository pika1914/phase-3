# Phase 3: Fine-Tuning Qwen3-1.7B for PC Hardware QA

**Team:** Elyas Hindi (182439) & Omar Abu Khadair (162858)
**Institution:** Jordan University of Science and Technology
**Date:** December 2026

## Overview
Fine-tuned Qwen3-1.7B on PC hardware QA using LoRA and QLoRA, then deployed
locally as a merged GGUF model on an NVIDIA RTX 3060 (12 GB).
## 🎥 Project Video
[Watch the demo video](https://youtu.be/2KCpt9uXk2M)
## Results (Scoreboard)

| Mode | QA Accuracy % | Refusal % | Peak GPU Memory | Training Time | Artifact Size |
|------|---------------|-----------|-----------------|---------------|---------------|
| Zero-shot | 55.56 | 33.33 | — | — | 3.20 GB |
| 3-shot | 55.56 | 33.33 | — | — | 3.20 GB |
| LoRA | 51.85 | 0.00 | 4.77 GB | 197.0 s | 77.46 MB |
| QLoRA | **70.37** | 0.00 | **2.63 GB** | 374.8 s | 77.46 MB |
| Merged (GGUF, F16) | **70.37** | 0.00 | — | — | 3.22 GB |

- **Inference speed:** 17.4 tokens/sec on RTX 3060
- **Best method:** QLoRA (highest accuracy, lowest memory)
- **Critical issue:** Refusal dropped from 33.33% to 0% after fine-tuning

## Files
- `notebook_phase3.ipynb` — full training and evaluation notebook
- `Phase3_Report.pdf` — final report
- `results/phase3/` — CSV files (scoreboard, per-model scores)

## Model Adapters
Hosted on Hugging Face (private organization):
- LoRA adapter: `elyas-omar/phase3-lora`
- QLoRA adapter: `elyas-omar/phase3-qlora`
- GGUF file: `elyas-omar/phase3-gguf` (F16)

## Notes
- Unsloth (Part B) skipped due to installation failure that broke CUDA.
- Q4_K_M quantization not produced (missing C++ compiler); F16 used instead.
- No model weights or GGUF files are committed to this repository.
