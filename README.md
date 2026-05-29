# Kindle Sentiment Analysis using NLP

## Overview

This project performs **Sentiment Analysis** on Kindle reviews using **Natural Language Processing (NLP)** techniques.
The goal is to classify customer reviews into sentiment categories based on textual data.

The project includes:

* Text preprocessing
* Data cleaning
* Feature extraction using:

  * Bag of Words (BOW)
  * TF-IDF
* Model training and evaluation

Future improvements will include implementing **Word2Vec embeddings** to improve semantic understanding and achieve better model accuracy.

---

# Dataset

The dataset contains Kindle product reviews with:

* Review text
* Sentiment labels

The dataset is cleaned and processed before training the models.

---

# NLP Preprocessing Steps

The following preprocessing steps were performed:

* Lowercasing text
* Removing URLs
* Removing HTML tags
* Removing special characters
* Removing stopwords
* Removing extra whitespaces

Libraries used:

* `re`
* `BeautifulSoup`
* `nltk`

---

# Feature Extraction Techniques

## 1. Bag of Words (BOW)

Bag of Words converts text into numerical vectors based on word frequency.

### Advantages

* Simple and fast
* Easy to implement

### Limitations

* Does not capture semantic meaning
* Ignores word context

---

## 2. TF-IDF (Term Frequency - Inverse Document Frequency)

TF-IDF assigns importance scores to words based on how frequently they appear in a document compared to the entire corpus.

### Advantages

* Reduces importance of common words
* Better than simple frequency counting

### Limitations

* Still ignores contextual meaning

---

# Models Used

Machine Learning models were trained using:

* Bag of Words features
* TF-IDF features

The performance of different models was compared using evaluation metrics.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* NLTK
* BeautifulSoup
* Matplotlib
* Seaborn

---

# Project Structure

```bash
├── datasets/
├── notebooks/
├── .gitignore
├── README.md
└── requirements.txt
```

---

# Future Improvements

The current implementation uses traditional vectorization techniques:

* Bag of Words
* TF-IDF

Future improvements:

* Word2Vec embeddings
* GloVe embeddings
* Deep Learning models (LSTM/GRU)
* Transformer-based models (BERT)

Using Word2Vec will help:

* Capture semantic meaning
* Understand word relationships
* Improve overall model accuracy

---

# How to Run

## Clone Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Notebook

```bash
jupyter notebook
```

---

# Results

* Successfully cleaned and preprocessed textual review data
* Implemented BOW and TF-IDF vectorization
* Trained sentiment classification models
* Compared model performance

---

# Conclusion

This project demonstrates the fundamentals of NLP-based sentiment analysis using traditional feature extraction techniques.

While BOW and TF-IDF provide good baseline performance, future implementation of Word2Vec and deep learning approaches can significantly improve contextual understanding and prediction accuracy.

---
