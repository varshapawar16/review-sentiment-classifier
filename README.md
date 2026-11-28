# Review Sentiment Classifier

A Python-based Machine Learning project that analyses product reviews and classifies them as **Positive** or **Negative** using NLP techniques and Scikit-learn.

## Project Workflow
- **Data Cleaning:** Lowercasing, punctuation stripping, and whitespace removal.
- **Vectorization:** Transforms review text into numerical matrices using TF-IDF.
- **Model:** Trains a Multinomial Naive Bayes (`MultinomialNB`) classifier on a train/test split.
- **Metrics:** Evaluates predictions using Accuracy, F1-score, and a Confusion Matrix.
- **Live Testing:** Classifies new, unseen customer reviews.

## Tools & Libraries
- Python
- VS Code
- Pandas & NumPy
- Scikit-learn

## Setup & Usage
1. Clone the repository:
   ```bash
   git clone [https://github.com/varshapawar16/review-sentiment-classifier.git](https://github.com/varshapawar16/review-sentiment-classifier.git)
   cd review-sentiment-classifier
   ```
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the classifier:
   ```bash
   python review_classifier.py
   ```
