# CS4083 · Natural Language Processing

Coursework for **CS4083 Natural Language Processing** at **Effat University**, College of Engineering, Department of Computer Science (Fall 2026, instructor Dr. Passent Elkafrawy).

The course covers text processing, word embeddings, text classification (English and Arabic) and knowledge graphs through eight labs, a graded assignment and quiz, and a team project, BADIRA Voice, which extracts preeclampsia risk factors from clinical speech and notes. The notebooks run on Google Colab or a local Jupyter setup.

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
└── project/       # Course project: BADIRA Voice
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

## Project: BADIRA Voice

**Extracting preeclampsia risk factors from clinical speech and notes.** Team project with Jwdee Alamam.

BADIRA Voice is the NLP layer of [BADIRA](https://github.com/DanaMounayer/badira-senior-project), a mobile-first companion for early awareness of preeclampsia risk. It turns what a clinician or a pregnant woman says into four structured outputs: a **Woman Profile** of risk factors, a **Missing Information** list, a **Timeline** and a **Clinical Summary**. It handles negation, uncertainty, family history, timing and spoken numbers ("one hundred forty two over ninety four" becomes 142/94).

- **Phase 1, literature review:** 15 peer-reviewed studies (2019 to 2025) on clinical speech recognition, information extraction, negation detection, temporal reasoning, clinical summarization, Arabic clinical NLP and data completeness.
- **Phase 2, implementation:** built and evaluated on the public MTSamples medical transcription dataset (2,357 notes across 40 specialties).
  - **Strategy A:** a rule-based pipeline with word lists, NegEx/ConText-style negation, uncertainty, family-history, time and number rules.
  - **Strategy B:** logistic-regression classifiers for status (present, absent, uncertain) and person (patient or relative), trained on weak labels from Strategy A. Bag-of-words, TF-IDF, Word2Vec, GloVe and LDA topic features are compared with 5-fold cross-validation.
  - **Evaluation:** ablations of the negation and family rules, Missing Information and Clinical Summary checks, and validation against human labels with error analysis.
- **Prototype:** a browser-only web app with speech input, Doctor and Patient modes, and no server. Live at [badiravoice.netlify.app](https://badiravoice.netlify.app).

| File | Description |
|------|-------------|
| [BADIRA Voice Paper](project/BADIRA%20Voice%20Paper.pdf) | Full project paper (Phases 1 and 2) |
| [Literature Review](project/LR-NLP-Badira.pdf) | Phase 1 literature review |
| [Phase 2, Part 1: Data Preparation](project/Project%20Phase2%20pt1%20%28data%20preparation%29.ipynb) | Cleaning MTSamples, finding pregnancy notes, sectioning, abbreviation and number handling, annotation guideline, train/test split |
| [Phase 2, Part 2: Strategies and Experiments](project/Project%20Phase2%20pt2%20%28strategies,experiments%29.ipynb) | Strategy A rules, Strategy B classifiers, feature comparison, ablation, Missing Information and Clinical Summary |
| [Phase 2, Part 3: Evaluation](project/Project%20Phase2%20pt3%20%28evaluation%29.ipynb) | Validation against human labels, number accuracy, error analysis |
| [Prototype Report](project/BADIRA%20Voice%20Prototype.pdf) | Prototype overview, usage guide and screenshots |
| [Demo Video](project/BADIRA%20Voice%20Video.mp4) | Walkthrough of the prototype |
| [MTSamples dataset](project/mtsamples.csv.zip) | Medical transcription samples used in Phase 2 |

## Running the notebooks

1. Open a notebook in [Google Colab](https://colab.research.google.com/) (File › Open notebook › GitHub) or clone the repo and run `jupyter lab`.
2. Run the setup cell at the top of each notebook. It installs the packages that lab needs.
3. Datasets are downloaded by the notebooks themselves (IMDB, GloVe, text8, ArSarcasm and others). The Lab 1 notebook and Quiz 1 expect their CSV files to be uploaded next to the notebook, and the first project notebook asks for `mtsamples.csv` (unzip the copy in `project/`, or let it download a public copy).
