# Phishing-Email-Detection-AI-for-Cybersecurity
#  Phishing Email Detection: AI for Cybersecurity

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/NLP-Enron_Dataset-blue?style=for-the-badge" alt="NLP">
  <img src="https://img.shields.io/badge/Cybersecurity-AI_Detection-red?style=for-the-badge" alt="Cybersecurity">
</p>

##  Project Overview
This project focuses on the application of machine learning to identify phishing emails—a critical task in modern cybersecurity. By analyzing textual patterns and structural metadata, the system distinguishes between legitimate communication and malicious attempts.

As an **AI Specialist**, I implemented this pipeline to demonstrate how automated detection can proactively defend against social engineering threats.

---

##  Dataset & Preprocessing
The core analysis is based on the **Enron Email Dataset**, which provides a realistic foundation for training detection models.
* **Text Normalization:** Implemented a robust cleaning pipeline to remove email addresses, URLs, and non-alphabetic characters.
* **NLP Techniques:** Leveraged **NLTK** for tokenization, stopword removal, and lemmatization.
* **Vectorization:** Applied **TF-IDF (Term Frequency-Inverse Document Frequency)**, generating up to 100,000 features using unigrams and bigrams.

---

##  Feature Engineering
Beyond basic text analysis, the project engineers specified "Phishing Indicators" to boost detection accuracy:
* **Urgency Signals:** Flagging terms like `urgent`, `immediately`, and `asap`.
* **Call-to-Action Triggers:** Identifying common phishing verbs such as `click`, `link`, and `verify`.
* **Financial Keywords:** Monitoring for sensitive terms like `money`, `bank`, and `account`.
* **Structural Metrics:** Analyzing text length, word count, and average word length.

---

## 🤖 Models & Benchmarking
Three machine learning classifiers were evaluated for their robustness in a security context:
1. **Support Vector Machine (SVM):** Utilized a linear kernel for optimal high-dimensional text classification.
2. **Random Forest Classifier:** Employed to analyze **Feature Importance** and identify the most critical indicators of malicious intent.
3. **Multinomial Naive Bayes:** Used as a highly efficient probabilistic baseline for email filtering.

### 📈 Results & Performance
The benchmarking results indicate strong performance across all models, achieving an **accuracy score exceeding 90%**.
* **Precision & Recall:** The **Random Forest** model provided the most balanced F1-score, minimizing false positives.
* **Key Finding:** Automated feature analysis proved that call-to-action hooks are the most significant predictors of phishing.

---

##  Visual Analytics
The repository includes a suite of visualizations to interpret model decisions:
* **Word Clouds:** Comparative view of linguistic patterns in legitimate vs. phishing emails.
* **Confusion Matrices:** Detailed breakdown of detection accuracy and error rates for each algorithm.
* **Feature Importance Plot:** Visualizing the top 20 features that drive the classification process.
* **Correlation Analysis:** Heatmaps showing the relationship between engineered text metrics.

---

##  How to Run
1. **Clone the repository:** `git clone https://github.com/Anwar-232/Phishing-Detection-ML`
2. **Install requirements:** `pip install nltk scikit-learn pandas seaborn matplotlib wordcloud.`
3. **Download NLTK resources:** Ensure `stopwords` and `wordnet` are downloaded via NLTK.
4. **Execution:** Open the `.ipynb` file to view the full data exploration and training pipeline.
