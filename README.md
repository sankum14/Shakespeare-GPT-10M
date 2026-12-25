# Shakespeare-GPT-10M

A small (~10M parameter) character-level decoder-only Transformer (GPT) built from scratch in PyTorch and trained on the Tiny Shakespeare dataset in Google Colab.

## Overview
This project implements the core architecture behind GPT-style Large Language Models from the ground up—without relying on high-level libraries like Hugging Face `transformers`—to understand how self-attention, positional embeddings, backpropagation, and autoregressive text generation work under the hood.

## Model Architecture
* **Type:** Decoder-only Transformer (causal language model)
* **Tokenizer:** Character-level (`stoi` / `itos` vocabulary mapping)
* **Parameters:** ~10M
* **Context Length (`block_size`):** 256 characters
* **Embedding Dimension (`n_embd`):** 384
* **Attention Heads (`n_head`):** 6
* **Transformer Layers (`n_layer`):** 6
* **Dropout:** 0.2

## Training Details
* **Dataset:** [Tiny Shakespeare](https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt) (90% train / 10% validation split)
* **Optimizer:** AdamW (`lr = 3e-4`)
* **Batch Size:** 64
* **Iterations:** 5,000 steps
* **Hardware:** Google Colab T4 GPU (~10–15 minutes)

## Sample Output
```text
TRANIO:
To-morrow to vengeal Romeo, I'll no longer.

ROMEO:
Jute, a my son! to fewlove, there Grumio;
Which is in London and speak, if you fight,
For fellower toggo miscal my children,
I will port your majesty Friar Boha Jack?
I'll redice a present of from your sense?
Hast the na
