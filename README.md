# CS4083 · Natural Language Processing

Coursework for **CS4083 Natural Language Processing** at **Effat University**, College of Engineering, Department of Computer Science (Fall 2026, instructor Dr. Passent Elkafrawy).

The labs go from basic text processing in pandas and NLTK to word embeddings, text classification (English and Arabic), and knowledge graphs. Every lab is a Jupyter notebook that runs on Google Colab or a local Jupyter setup.

**Author:** Dana Al Mounayer

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-NLP-154F5B)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-DL-EE4C2C?logo=pytorch&logoColor=white)

## Repository structure

```
.
├── labs/          # Weekly lab notebooks, one folder per lab
├── assessments/   # Graded assignment and quiz
└── project/       # Course project
```

## Labs

| # | Lab | Topics | Tools |
|---|-----|--------|-------|
| 1 | [Data Analysis with pandas](labs/Lab1/Lab1-NLP.ipynb) | Loading, cleaning and grouping the Goodreads "best books" dataset | pandas, seaborn |
| 2 | [Text Pre-processing and Sentiment Analysis](labs/Lab2/Lab2-NLP.ipynb) | Cleaning, stop words, tokenization, stemming and lemmatization, POS tagging, Bag of Words, TF-IDF, Naive Bayes on tweets | NLTK, scikit-learn |
| 3 | [word2vec: Skip-gram and CBOW](labs/Lab3/Lab3-NLP.ipynb) | Softmax by hand, training skip-gram and CBOW on the Brown corpus, similarity and analogies | gensim, NLTK |
| 4 | [From Words to Numbers (workbook)](labs/Lab4/Lab4%20Words%20to%20Numbers.docx) | TF-IDF, n-grams and word2vec worked by hand | Pen and paper |
| 5 | [Text Classification I](labs/Lab5/Lab5-NLP.ipynb) | TF-IDF with Naive Bayes and Logistic Regression on IMDB reviews, comparing against GloVe features | scikit-learn, gensim |
| 6 | [Representing Meaning](labs/Lab6/Lab6-NLP.ipynb) | GloVe, evaluating word vectors (WordSim353, SimLex-999, analogies), fastText, WordNet, a first knowledge graph | gensim, NLTK, rdflib |
| 7 | [Text Classification II: Arabic Sarcasm](labs/Lab7/Lab7-NLP.ipynb) | Tuning, class imbalance and a first neural classifier on the ArSarcasm tweets dataset | scikit-learn, PyTorch |
| 8 | [From Text to Knowledge Graph](labs/Lab8/Lab8-NLP.ipynb) | Ontologies, RDF, SPARQL, reasoning, information extraction and knowledge-graph embeddings | rdflib, OWL-RL, spaCy, PyTorch |

## Assessments

| Item | Topics |
|------|--------|
| [Assignment 1: Exploring Word Vectors](assessments/Assignment1-NLP.ipynb) | Co-occurrence matrices, SVD, prediction-based word vectors, analogies and bias |
| [Quiz 1](assessments/Quiz1-NLP.ipynb) | Text pre-processing, Bag of Words and TF-IDF, vector semantics |

## Project

The course project is in the [`project/`](project/) folder.

## Running the notebooks

1. Open a notebook in [Google Colab](https://colab.research.google.com/) (File › Open notebook › GitHub) or clone the repo and run `jupyter lab`.
2. Run the setup cell at the top of each notebook. It installs the packages that lab needs.
3. Datasets are downloaded by the notebooks themselves (IMDB, GloVe, text8, ArSarcasm and others). The Lab 1 notebook and Quiz 1 expect their CSV files to be uploaded next to the notebook.
