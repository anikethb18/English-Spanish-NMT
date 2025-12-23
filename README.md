# English–Spanish Neural Machine Translation (NMT)

## Overview
This project implements an **English-to-Spanish Neural Machine Translation (NMT)** system using multiple **Sequence-to-Sequence (Seq2Seq)** deep learning architectures. The goal is to compare different recurrent neural network models and analyze their performance in translating English sentences into Spanish.

The project evaluates:
- A **BiLSTM Encoder–Decoder** without attention  
- An **LSTM Encoder–Decoder with Attention**
- A **GRU-based Encoder–Decoder**

Pre-trained **FastText embeddings** are used to enhance semantic understanding, and model performance is evaluated using **BLEU, ROUGE, and BERTScore** metrics.

---

## Dataset
- **Source:** Tatoeba Project – English–Spanish parallel corpus  
- **Size Used:** 100,000 sentence pairs (sampled from ~300,000)
- **Format:** Cleaned CSV with aligned English–Spanish sentence pairs
- **Reason for Selection:** High-quality human-curated translations covering diverse sentence structures

---

## Methodology
### Models Implemented
- **BiLSTM Encoder–Decoder (No Attention)**  
- **LSTM Encoder–Decoder with Additive (Bahdanau) Attention**
- **GRU Encoder–Decoder**

### Key Features
- Pre-trained **FastText (300d) embeddings**
- Fixed sequence length padding
- Greedy decoding during inference
- Early stopping and learning rate scheduling
- Mixed precision training (where applicable)

---

## Evaluation Metrics
- **BLEU (1–4):** Measures n-gram overlap
- **ROUGE (1, 2, L):** Measures sequence similarity
- **BERTScore:** Measures semantic similarity using contextual embeddings

These metrics together provide a comprehensive evaluation of translation quality beyond word-level matching.

---

## Results Summary
- **BiLSTM (No Attention):** Strong semantic retention but weaker grammatical accuracy
- **LSTM with Attention:** Best grammatical structure and contextual understanding
- **GRU Model:** Achieved higher BLEU but lower semantic consistency

Overall, attention-based models demonstrated superior understanding of linguistic structure despite lower BLEU scores.

---

## Technologies Used
- Python
- TensorFlow / Keras
- PyTorch
- FastText Embeddings
- NLP Evaluation Libraries (BLEU, ROUGE, BERTScore)

---

## Future Work
- Integrate models into a unified end-to-end pipeline
- Expand dataset using Europarl and OpenSubtitles
- Experiment with transformer-based models (mBERT, XLM-R)
- Implement beam search decoding
- Extend to Spanish-to-English translation

---


## Acknowledgements
- Tatoeba Project for the bilingual dataset
- FastText for pre-trained word embeddings
- TensorFlow and PyTorch open-source communities
