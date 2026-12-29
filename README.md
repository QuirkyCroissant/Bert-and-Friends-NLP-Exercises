<img src="https://sesameworkshop.org/wp-content/uploads/2023/03/bt-p036-sst.png" alt="Waving Bert" width="180" align="right"/>

# Bert-and-Friends-NLP-Exercises

This repository contains a collection of exercise sheets from a **Natural Language Processing** course at the University of Vienna, completed as a **group project of three during the winter semester 2024/25**. 

The exercises were formerly carried out in **Google Colab** using mostly **PyTorch**. The notebooks explore both **building NLP models from scratch** and using pretrained transformers(made available through the **Hugging Face API**) like BERT, T5, and LAMA. The work covers everything from tokenisation and training loops, through transformer internals, to modern prompting techniques.

<br clear="right"/>

---

## Contributors

<a href="https://github.com/pst0808">
  <img src="https://github.com/pst0808.png" width="60px" alt="@pst0808"/>
</a>
<a href="https://github.com/tichyd01">
  <img src="https://github.com/tichyd01.png" width="60px" alt="@tichyd01"/>
</a>
<a href="https://github.com/YourGitHubUsername">
  <img src="https://github.com/QuirkyCroissant.png" width="60px" alt="@QuirkyCroissant"/>
</a>

## Contents

- **[Exercise 1](exercises/ex01/)** – *Foundations & Training Loops*  
  - Data preparation & preprocessing  
  - Building a simple PyTorch model  
  - Implementing a training loop (forward pass, loss, backprop)  
  - Hyperparameter optimisation  

- **[Exercise 2](exercises/ex02/)** – *Transformers from Scratch*  
  - Scaled Dot-Product Attention & Multi-Head Attention  
  - Transformer Blocks (with residuals & normalisation)  
  - Encoder & Decoder  
  - Assembling a full Transformer model  

- **[Exercise 3](exercises/ex03/)** – *Fine-Tuning Hugging Face Models*  
  - Sequence classification with **BERT**  
  - Text summarisation with **T5**  
  - Training & evaluation logging via TensorBoard  

- **[Exercise 4](exercises/ex04/)** – *Looking Inside Transformers*  
  - Visualising & analysing attention maps  
  - Evaluating roles of individual attention heads (entropy, importance, pruning)  
  - Comparing decoding strategies: greedy search, beam search, sampling, top-k sampling  
  - Bonus: experimenting with contrastive search  

- **[Exercise 5](exercises/ex05/)** – *Prompting & Few-Shot Learning*  
  - Prompt engineering (system prompt variations)  
  - Zero-shot classification & batch classification  
  - Few-shot learning with in-context examples  
  - Analysing accuracy, failed samples & misclassifications


test


