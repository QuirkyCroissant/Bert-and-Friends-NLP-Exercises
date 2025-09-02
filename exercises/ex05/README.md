# Exercise 5 – Prompting & Few-Shot Learning

## Overview
This exercise introduced **prompt-based learning with large language models (LLMs)**, focusing on zero-shot and few-shot classification tasks.  
The experiments were conducted with **LLaMA-2** and highlighted how system prompts, input/output structuring, and example demonstrations influence model performance.

## Tasks & Key Concepts
1. **Prompting Basics**
    - Explored how modifying the **system prompt** changes the style and perspective of generated outputs.
    - Observed that factual content remains consistent, but presentation varies (e.g., historical descriptions framed differently).

2. **Zero-Shot Inference**
    - Applied LLaMA-2 to classification without providing examples.
    - Results showed ~55% accuracy in emotion classification tasks, with frequent deviations from the intended output format.

3. **Structured Zero-Shot Classification**
    - Introduced structured input/output formats for prompts.
    - Improved consistency and accuracy (~60%), reducing random deviations.

4. **Few-Shot Learning**
    - Added small sets of labelled examples directly into the prompt.
    - Analysed improvements in classification accuracy and model robustness.
    - Identified failure cases where the LLM drifted away from instructions despite examples.

5. **Error Analysis**
    - Examined failed and wrongly classified samples.
    - Compared zero-shot vs. few-shot predictions to highlight strengths and weaknesses.
    - Concluded that few-shot prompting improves stability but does not eliminate systematic model errors.

---
