# PROJECT_OVERVIEW
The project utilizes machine learning to classify news articles as real or fake. It is built using Python and supports models like Logistic Regression and Random Forest.The model aims to automatically classify whether a given news article is real or fake based on its textual content.

# PURPOSE OF THE PROJECT
The general purpose of this project is to design a system that can effectively identify misleading or constructed news content. With the age of rapidly disseminating false information, the application would play a pivotal role in developing digital literacy and verifying online information.

# FUNCTIONALITY OF PROJECT
Loading and loading the news article dataset.

Pre-processing and cleaning data for training.

Feature extraction from text through TF-IDF vectorization.

Training Logistic Regression and Random Forest on labeled news data.

Testing models through accuracy score, precision, recall, F1-score, and confusion matrix.

# SETUP

Make sure Python is installed, along with the following libraries:

pandas
numpy
matplotlib
seaborn
sklearn
string

# STEPS TO RUN:

Place Fake.csv and True.csv in your project directory.
Open Fake_.News_.Detection.ipynb in Jupyter Notebook.
Run all cells in order.
If running for the first time, download NLTK resources:

import nltk
nltk.download('stopwords')
nltk.download('wordnet')


# REPRODUCE THE RESULTS:
Execute the Python script or run the Jupyter Notebook.
Ensure all preprocessing steps are executed (cleaning, stopword removal, lemmatization).
Apply TF-IDF vectorization to convert text into features.
Train both models and evaluate using the provided metrics.
Review graphs and confusion matrices to compare performance.
With the provided data and code, Random Forest is expected to slightly outperform Logistic Regression in accuracy and robustness.