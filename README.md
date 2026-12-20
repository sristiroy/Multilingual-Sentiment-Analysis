# Multilingual Sentiment Analysis Using Machine Learning and Transformer Models

A multilingual sentiment analysis project focused on classifying text into **Positive, Negative, and Neutral** sentiments across three languages: English, Bengali, and Assamese.

## Project Overview

Sentiment analysis is a Natural Language Processing (NLP) task that identifies the emotional polarity expressed in textual data.

This project explores traditional machine learning techniques and transformer-based models for multilingual sentiment classification, with a focus on handling linguistic diversity and text preprocessing across different languages.

## Supported Languages

- English
- Bengali (বাংলা)
- Assamese (অসমীয়া)

## Objectives

- Perform sentiment classification on multilingual text.
- Explore text preprocessing techniques for different languages.
- Implement and study traditional machine learning algorithms.
- Explore multilingual transformer models.
- Compare approaches using appropriate classification metrics.

## Models and Techniques

### Traditional Machine Learning

The research explores the following algorithms:

- Logistic Regression
- Random Forest
- Naive Bayes
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

### Feature Extraction

- Bag of Words (BoW)
- Term Frequency–Inverse Document Frequency (TF-IDF)

### Transformer-Based Models

The research explores:

- mBERT
- IndicBERT
- MuRIL
- XLM-R
- DistilBERT

## Project Workflow

1. Dataset collection and preparation
2. Text preprocessing and cleaning
3. Feature extraction
4. Model development
5. Sentiment classification
6. Model evaluation and comparison

## Repository Structure

```text
Multilingual-Sentiment-Analysis/
│
├── Assamese dataset.csv
├── english dataset.csv
├── bengali dataset.xlsx.csv
│
├── English.ipynb
├── Bengali.ipynb
├── Assamese.ipynb
│
└── README.md
```

*Notebook and dataset filenames may differ from this suggested structure until the repository is finalized.*

## Evaluation Metrics

Models are evaluated using standard classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Results will be documented after verifying the corresponding experiment outputs for each language.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Hugging Face Transformers
- TensorFlow / PyTorch (where used in the respective experiments)
- Jupyter Notebook
- Google Colab

## Research Focus

The project investigates the application of machine learning and multilingual transformer architectures to sentiment classification across English and two Indian languages.

It provides an opportunity to study multilingual NLP, text classification, feature engineering, and transformer-based approaches.

## Current Project Scope

The repository focuses on three languages:

- English
- Bengali
- Assamese

Dataset verification, notebook organization, and experiment-result documentation are part of the ongoing repository preparation.

## Author

**Sristi Roy**

- GitHub: [@sristiroy](https://github.com/sristiroy)
- Project: [Multilingual Sentiment Analysis](https://github.com/sristiroy/Multilingual-Sentiment-Analysis)

---

*This project is developed as part of academic research and practical exploration of multilingual Natural Language Processing.*
