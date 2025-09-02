# Exercise 1 – Foundations & RNN Training

## Overview
This exercise focused on **building, tuning, and evaluating a standard RNN model** for natural language processing tasks.  
It was the first step in our NLP journey, introducing dataset preparation, batching strategies, and model training loops in PyTorch.

## Tasks & Key Concepts
1. **Dataset Preparation**
    - Downloaded and preprocessed an NLP dataset (e.g., sentiment classification).
    - Applied tokenisation, padding, and batching.
    - Implemented a `GroupedSampler` to group sequences of similar length, reducing padding inefficiency.

2. **Model Building**
    - Constructed an RNN in PyTorch with:
        - Embedding layer
        - Hidden recurrent layers
        - Output layer for classification
    - Experimented with hidden size, embedding dimensions, and dropout.

3. **Training Loop**
    - Implemented forward pass, loss computation, and backpropagation.
    - Applied gradient clipping to prevent exploding gradients.
    - Used validation sets to monitor training and detect overfitting.

4. **Hyperparameter Tuning & Evaluation**
    - Compared multiple configurations:
        - Small hidden size → underfitting
        - Larger hidden size with dropout → better performance
    - Analysed accuracy and loss curves from training.
    - Included plots showing underfitting, overfitting, and well-regularised training.

---
