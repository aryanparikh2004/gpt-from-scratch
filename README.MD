# GPT From Scratch

A minimal implementation of a Generatively Pretrained Transformer (GPT) using PyTorch.

This project explores the fundamentals of GPT architecture by implementing a Bigram Language Model and progressively building towards a Transformer-based language model.

The project was developed as a hands-on learning exercise following Andrej Karpathy's excellent educational tutorial.

## Project Structure

```text
gpt-from-scratch/
├── bigram.py
├── gpt.py
├── train.py
├── input.txt
├── requirements.txt
├── README.md
└── .gitignore
```

## Concepts Explored

- Character-level tokenization
- Bigram language models
- Token embeddings
- Positional embeddings
- Self-attention
- Multi-head attention
- Feedforward neural networks
- Transformer blocks
- Residual connections
- Layer normalization
- Autoregressive text generation

## Tech Stack

- Python
- PyTorch

## Getting Started

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/gpt-from-scratch.git
cd gpt-from-scratch
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python train.py
```

## Acknowledgements

This project was built while following Andrej Karpathy's tutorial:

**Let's build GPT: from scratch, in code, spelled out.**

- Tutorial: https://www.youtube.com/watch?v=kCc8FmEb1nY
- Original tutorial repository: https://github.com/karpathy/ng-video-lecture
- Author: [Andrej Karpathy](https://github.com/karpathy)

All credit for the original educational material and tutorial belongs to Andrej Karpathy.

## Purpose

The primary goal of this project was to develop a deeper understanding of Transformer architecture, attention mechanisms, and the fundamentals of GPT models through hands-on implementation.