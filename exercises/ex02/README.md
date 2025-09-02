# Exercise 2 – Transformers from Scratch

## Overview
This exercise focused on **implementing the original Transformer architecture** introduced in *[Vaswani et al. (2017): Attention is All You Need](https://arxiv.org/abs/1706.03762)*.  
The goal was to understand the Transformer’s building blocks by coding them step by step in PyTorch, without relying on high-level libraries.

## Tasks & Key Concepts
1. **Scaled Dot-Product Attention & Multi-Head Attention**
    - Implemented the attention mechanism from scratch.
    - Combined multiple attention heads to improve representational capacity.
    - Verified correctness with toy inputs and outputs.

2. **Transformer Block**
    - Constructed blocks using:
        - Multi-Head Attention
        - Position-wise Feedforward Networks
        - Residual connections & Layer Normalisation

3. **Encoder**
    - Stacked multiple Transformer blocks to form the Encoder.
    - Added positional encodings to capture sequence order.

4. **Decoder Blocks**
    - Implemented masked self-attention to prevent peeking at future tokens.
    - Added cross-attention to connect encoder outputs with decoder states.
    - Included residual connections and normalisation.

5. **Full Transformer**
    - Assembled the full Encoder-Decoder Transformer.
    - Discussed how the architecture supports machine translation and other seq2seq tasks.

---
