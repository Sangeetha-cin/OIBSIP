# Email Spam Detection with Machine Learning

## Description
Oasis Infobyte Internship (OIBSIP) — Data Science track NLP project that builds a binary classifier to distinguish spam emails/messages from legitimate (ham) messages.

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn (TF-IDF Vectorizer, Multinomial Naive Bayes, Logistic Regression / SVM)
- NLTK / re
- Matplotlib, Seaborn
- Jupyter Notebook

## Objectives & Workflow
- Load the dataset and inspect class distribution (spam vs. ham counts and percentages).
- Preprocess text (lowercasing, punctuation removal, stopword removal, optional stemming/lemmatization).
- Extract features using TF-IDF Vectorizer and document what TF-IDF measures.
- Split data into train and test sets.
- Train at least two classifiers: Multinomial Naive Bayes and an alternative model (e.g., Logistic Regression or SVM).
- Evaluate models using accuracy, precision, recall, F1-score, and confusion matrices.
- Discuss why recall is especially important for spam detection.
- (Optional) Add WordCloud visualizations for spam and ham terms.

## Files in This Folder
- `Email_Spam_Detection.ipynb` (Jupyter Notebook with code, outputs, and markdown explanations)
- `README.md`
- `screenshots/` (optional charts, confusion matrices, and word clouds)
