Transformer Model for English → Korean Translation
This repository contains a Jupyter Notebook that implements a Transformer architecture for neural machine translation between English and Korean. The workflow includes text preprocessing, subword tokenization, model building with TensorFlow, and performance evaluation on test sentences.

Features
Data loading and cleaning for bilingual English–Korean text

Subword tokenization with padding and masking

Transformer encoder–decoder implementation in TensorFlow

Training loop with learning rate scheduling and attention mechanisms

Translation examples and BLEU score evaluation

Installation
Required Python packages include:

TensorFlow

NumPy

Pandas

Matplotlib

SentencePiece (or another subword tokenizer)

Usage
Open the notebook file: Transformer_model_for_ENG-KR_Translation.ipynb

Run the preprocessing cells to prepare the bilingual dataset

Train the Transformer model using the training section

Evaluate translations using provided test sentences or your own input

Dataset
You can adapt the notebook to various English–Korean parallel corpora. Public datasets such as AI Hub Korean Parallel Corpus or OPUS are supported with minor format adjustments.

Output
The notebook produces:

Training and validation loss plots

BLEU scores for translation quality

Example translations with attention visualizations
