# IMDb Sentiment Analyzer

## Overview

This project implements an intelligent solution for sentiment analysis of IMDb movie reviews using Natural Language Processing (NLP) techniques. The solution compares two different approaches:
1. **Deep Learning approach** using LSTM (Long Short-Term Memory) neural networks
2. **Machine Learning approach** using LinearSVC (Support Vector Machine) with TF-IDF vectorization

The goal is to classify movie reviews as either positive or negative sentiments.

## Project Structure

```
.
├── IMDB Dataset.csv              # Dataset containing 50,000 movie reviews (25k positive, 25k negative)
├── NLP_rapport.pdf              # Detailed project report in French
├── NLP_rapport(format Latex).zip # LaTeX source files for the report
├── pr_NLP.ipynb                 # Jupyter notebook with complete implementation
├── sentiment_analysis.pkl       # Pickled trained model (SVM pipeline)
�└── README.md                    # This file
```

## Dataset

The project uses the IMDb Movie Reviews dataset which contains:
- 50,000 movie reviews total
- 25,000 positive reviews
- 25,000 negative reviews
- The dataset is loaded and preprocessed using Pandas

## Methodology

### 1. Text Preprocessing
The raw text data undergoes several cleaning steps:
- HTML tag removal (e.g., `<br>` tags)
- URL removal
- Abbreviation expansion (e.g., "lol" → "laugh out loud")
- Normalization (lowercase conversion, punctuation removal)

### 2. Text Representation
Two different vectorization approaches are used:
- **TF-IDF** (Term Frequency-Inverse Document Frequency) for the SVM model
- **Word Embeddings** with Keras Tokenizer for the LSTM model

### 3. Model Architectures

#### Deep Learning Model (LSTM)
- Embedding layer: Vocabulary size 5000, embedding dimension 32
- LSTM layer: 128 units with dropout (0.2) for regularization
- Output layer: Single neuron with sigmoid activation for binary classification
- Optimizer: Adam
- Loss function: Binary cross-entropy
- Metrics: Accuracy

#### Machine Learning Model (LinearSVC)
- Pipeline: TF-IDF Vectorizer → LinearSVC classifier
- Uses 5-fold cross-validation for robustness testing

## Implementation Details

### Environment
- Python 3.x
- Jupyter Notebook
- TensorFlow/Keras for deep learning
- Scikit-learn for machine learning
- Pandas/NumPy for data manipulation

### Training
- LSTM model trained for 5 epochs
- SVM model validated with 5-fold cross-validation
- Dataset split: Training/Validation/Test sets

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Results

The project evaluates both models and compares their performance. Detailed results including accuracy scores, loss curves, and confusion matrices are available in the Jupyter notebook and the project report.

## Usage

1. **To run the notebook:**
   ```bash
   jupyter notebook pr_NLP.ipynb
   ```

2. **To use the trained model:**
   ```python
   import pickle
   import pandas as pd
   
   # Load the model
   model = pickle.load(open('sentiment_analysis.pkl', 'rb'))
   
   # Make predictions
   predictions = model.predict(["This movie was fantastic!", "This movie was terrible."])
   ```

## Files Description

- **IMDB Dataset.csv**: The raw dataset used for training and testing
- **pr_NLP.ipynb**: Complete implementation including data preprocessing, model building, training, and evaluation
- **sentiment_analysis.pkl**: Pre-trained SVM model pipeline ready for deployment
- **NLP_rapport.pdf**: Comprehensive report detailing the methodology, results, and conclusions (in French)
- **NLP_rapport(format Latex).zip**: LaTeX source files for generating the PDF report

## References

1. Kaggle Datasets: https://www.kaggle.com
2. Scikit-learn Documentation: https://scikit-learn.org
3. Keras Documentation: https://keras.io
4. Project Jupyter: https://jupyter.org

## Author

**Nacer Eddine Majid**

## Supervisor

**Pr. KICH ISMAIL**

## Academic Year

2025-2026

## Institution

Faculté Polydisciplinaire de Béni Mellal
Module NLP - Mini-Projet