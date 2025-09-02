# Exercise 4 – Looking Inside Transformers

## Overview
This exercise was about **interpreting pretrained Transformer models** and understanding how different **decoding strategies** affect model output.  
It combined analysis of attention heads with hands-on experimentation in sequence generation.

## Tasks & Key Concepts
1. **Attention Visualisation**
    - Compared attention maps between random and pretrained BERT models.
    - Observed how tokens distribute attention differently depending on model quality.
    - Highlighted the role of the `[CLS]` token in BERT layers.

2. **Attention Head Analysis**
    - Computed entropy per head to measure focus vs. spread in attention.
    - Measured importance of individual heads by masking/pruning experiments.
    - Compared low-entropy vs. high-entropy heads:
        - High entropy → heads spread attention across many tokens.
        - Low entropy → heads focus strongly on single tokens or small sets.

3. **Decoding Strategies**
    - Implemented and compared decoding approaches:
        - **Greedy Search**
        - **Beam Search**
        - **Sampling** (random choice proportional to probability)
        - **Top-k Sampling**
    - Analysed how each decoding method influenced output fluency and diversity.
    - Bonus: experimented with **Contrastive Search** for improved balance.

---
