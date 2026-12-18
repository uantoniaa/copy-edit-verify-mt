# Copy, Edit, Verify

**Exploiting language kinship for CPU-fast Romanian-Aromanian machine translation**

Maria-Antonia Ungureanu, Stefan-Eduard Rotaru
Machine Translation Project, 1st Semester of 2026/2027

## Overview

Romanian and Aromanian are sister languages: much of each translation is a copy or a small, regular edit of the source. We build translation models that run on a CPU-only Colab notebook and aim to beat a fine-tuned NLLB-600M baseline on both chrF++ and inference speed.

We compare five systems:

- **A. Compressed NLLB:** vocabulary trimming, decoder-layer removal and MBR fine-tuning
- **B. Tiny model with inherited weights:** a 15-60M model trained on MBR-selected NLLB outputs and initialised from NLLB's weights
- **C. Edit-based translator:** predicts copy/replace/insert operations in one forward pass
- **D. Copy-speculative decoding:** drafts tokens from the source sentence and verifies them in parallel
- **E. Research track:** Olmicro intermediate checkpoints and Platonic representation alignment

A confidence-based cascade combines the best systems.

## Project plan

[report/Ungureanu_Rotaru_MT_Project_Plan.pdf](report/Ungureanu_Rotaru_MT_Project_Plan.pdf)

## Data

[aronlp/aromanian-romanian-MT-corpus-limited](https://huggingface.co/datasets/aronlp/aromanian-romanian-MT-corpus-limited) (CC BY-NC 4.0)

## Status

Work in progress. Code, models and the CPU inference notebook will be added here.