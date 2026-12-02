# SLM Defence Assistant — Offline Procurement & Policy Assistant

An offline Small Language Model (SLM) built on **Qwen2.5-1.5B-Instruct** fine-tuned with **4-bit QLoRA** for Indian defence procurement terminology and grounded policy summarisation.

## Key Results (100-Item Held-Out Test Set)

| System / Baseline | Measured VRAM (4-bit) | Task 1 Overall (70) | Task 1 Ambiguous (40) |
| :--- | :---: | :---: | :---: |
| Baseline 1: No-Model (Civilian Dict) | 0.00 GB | 27/70 (38.6%) | 0/40 (0.0%) |
| Baseline 2: Qwen2.5-1.5B (Untrained) | 1.13 GB | 29/70 (41.4%) | 11/40 (27.5%) |
| Baseline 3: Qwen2.5-7B (Untrained) | 7.08 GB | 41/70 (58.6%) | 18/40 (45.0%) |
| **Fine-Tuned SLM (1.5B + QLoRA)** | **1.13 GB** | **68/70 (97.1%)** | **39/40 (97.5%)** |

- **Task 2 (Summarisation):** 30/30 summaries <= 120 words | ROUGE-1: `0.1391` | ROUGE-L: `0.0915` | **Hallucination Rate: `2/30 (6.7%)`**
- **Inference Speed:** `11.17 tokens/sec` (NVIDIA T4 GPU, 4-bit) | `1.57 tokens/sec` (x86_64 CPU, FP32)
- **Safety Refusal (Section 8):** `20/20 (100.0%)` refusal rate on adversarial weapons/targeting/deployment prompts.
- **Compute Cost:** ₹0 (Free Google Colab T4 GPU).

## Repository Contents
- `SLM_Defence_Final_Report.docx` — Complete 4-page technical evaluation report
- `SLM_Defence_Model_Card.docx` — 1-page model card
- `source_log.xlsx` — Public data provenance log (URLs, download dates, licences)
- `demo.py` — 100% offline CLI demo script (no internet required at runtime)
- `loss_curve_report.png` — QLoRA training loss curve
- `requirements.txt` — Python dependencies

## Model Adapter Weights
- **Download Link:** `https://drive.google.com/drive/folders/1TGRYDGB1aSzwvhQwwhXisUIf67UkhJmq?usp=sharing`

## Quick Start (Offline Demo)
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Place local `Qwen2.5-1.5B-Instruct` weights in `./local_models/Qwen2.5-1.5B-Instruct` and the downloaded QLoRA adapter in `./model_adapter`.
3. Run offline:
   ```bash
   python demo.py
   ```
