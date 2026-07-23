# 🎵 Music Generation using RNN

A character-level recurrent neural network (LSTM) that learns musical structure from symbolic music and generates new sequences one character at a time.

## 🎯 Overview

The model is trained on a corpus of symbolic music (`data/input.txt`) at the character level. After learning the patterns and grammar of the notation, it can sample entirely new musical sequences. It's a classic demonstration of sequence modelling with recurrent networks applied to a creative domain.

## 🧠 Model

- **Embedding** layer over the character vocabulary
- **3 stacked LSTM** layers (512 units) with dropout
- **TimeDistributed Dense** output with softmax over the vocabulary

Built with **Keras / TensorFlow**.

## 📁 Structure

```
Music-Generation-Using-RNN/
├── model.py            # Network architecture + weight save/load
├── train.py            # Training loop with logging
├── sample.py           # Generate new music from a trained model
├── Visualization.ipynb # Training curves & analysis
├── data/               # Training corpus + char-to-index mapping
└── logs/               # Training logs
```

> Trained model weights (`*.h5`) are excluded from the repo to keep it lightweight — retrain with `train.py` to regenerate them.

## 🚀 Getting started

```bash
pip install tensorflow keras numpy

# Train
python train.py

# Generate music from a trained checkpoint
python sample.py
```

## 📫 Contact

**Vyom Chaplot** — vyomchaplot11@gmail.com · [LinkedIn](https://www.linkedin.com/in/vyomchaplot)
