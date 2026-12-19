# Phishing Email Detection Using Machine Learning

**Python | Scikit-learn | TF-IDF | Logistic Regression | Google Colab**

## Project Overview

This project compares a machine learning model with a basic keyword detector to see which method works better at identifying phishing emails.

I used a labeled email dataset from Hugging Face, cleaned the data, and tested both methods on the same emails.

## How It Works

- Started with 18,650 labeled emails and cleaned the dataset to 17,513 emails.
- Used TF-IDF to turn email text into numerical features.
- Trained a logistic regression model to classify emails as phishing or safe.
- Created a keyword detector using ten suspicious phrases.
- Compared both methods using accuracy, precision, recall, and F1-score.

## Results

| Method | Accuracy |
|---|---:|
| Logistic Regression | 97.57% |
| Keyword Detector | 67.74% |

## Results Visualization

![Accuracy Comparison](accuracy_comparison.png)

The machine learning model performed better at identifying phishing-labeled emails, but it still made mistakes. This was a class experiment using email text, not a finished real-world phishing detection tool.

## Technologies

- Python
- Pandas
- Scikit-learn
- Hugging Face Datasets
- Matplotlib
- Google Colab

## Project Notebook

See `CIS400_Phishing_Email_Detection.ipynb` for the code, model training, and evaluation results.
