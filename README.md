# 🧠 Mental Health Monitoring through Social Media Text Sentiment Analysis

A deep learning-based NLP system that analyzes social media text to detect mental health conditions such as depression, anxiety, and stress, achieving up to 94% accuracy using CNN.

---

## 📌 Overview
This project focuses on analyzing social media text using Natural Language Processing (NLP), Machine Learning (ML), and Deep Learning (DL) techniques to identify emotional patterns and detect potential mental health conditions at an early stage.

---

## 🎯 Objectives
- Detect mental health conditions from social media text  
- Perform multi-class classification of mental health states  
- Improve accuracy using ML and deep learning models  

---

## 📊 Dataset
- Source: Kaggle  
- Size: **53,042 text entries**  
- Classes:
  - Anxiety  
  - Normal  
  - Depression  
  - Suicidal  
  - Stress  
  - Bipolar  
  - Personality Disorder  

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Text cleaning  
- Lowercasing  
- Stopword removal  
- Lemmatization  
- Negation handling  

### 🔹 Feature Extraction
- TF-IDF Vectorization  
- Word2Vec Embeddings (pre-trained, Google News dataset)  

### 🔹 Models Implemented
- Logistic Regression  
- Naïve Bayes  
- LSTM  
- CNN (Best Performing Model)  

### 🔹 Techniques Used
- SMOTE (handling class imbalance)  
- Negation-aware preprocessing  
- Deep learning architectures  

---

## 🧠 Model Architecture (CNN)
- Embedding Layer (Word2Vec)  
- Conv1D + ReLU  
- Batch Normalization  
- Global Max Pooling  
- Dense Layer + Softmax  

---

## 📈 Results
- LSTM Accuracy: **79.22%**  
- CNN Accuracy: **94% (Best Performance)**  

CNN outperformed other models due to better feature extraction and contextual understanding.

---

## 🚧 Challenges
- Handling sarcasm and informal language  
- Ambiguity in emotional expressions  
- Overlapping mental health categories
- Multi-class classification complexity (distinguishing between multiple mental health conditions) 

---

## 🔮 Future Work
- Real-time monitoring system  
- Better sarcasm and context detection  
- Improved model interpretability  
- Handling multiple emotions within a single sentence

---

## ▶️ How to Run
Open the notebook in Google Colab and run all cells sequentially.

---

## 📜 License
This project is licensed under the MIT License.
