# Exercise 3 – Fine-Tuning Hugging Face Models

## Overview
This exercise introduced the **Hugging Face Transformers ecosystem** for real-world NLP tasks.  
We fine-tuned **BERT** for classification and used **T5** for text summarisation, while also learning how to monitor and share results with **TensorBoard**.

## Tasks & Key Concepts
1. **Fine-Tuning BERT for Classification**
    - Loaded a text classification dataset via the Hugging Face `datasets` library.
    - Tokenised input sequences using `AutoTokenizer`.
    - Fine-tuned a pretrained **BERT** model with the Hugging Face `Trainer` API.
    - Implemented a custom evaluation metric (`compute_metrics`) for F1 score.
    - Analysed training dynamics and validation results.

2. **Text Summarisation with T5**
    - Used the pretrained **T5** model for abstractive summarisation.
    - Preprocessed data into `input_ids` and `attention_masks`.
    - Generated summaries and evaluated output quality.
    - Compared abstractive summaries against expected outputs.

3. **Experiment Tracking with TensorBoard**
    - Logged training/validation loss and metrics to TensorBoard.
    - Enabled interactive inspection of results.
    - Prepared outputs for sharing and collaboration.

---
