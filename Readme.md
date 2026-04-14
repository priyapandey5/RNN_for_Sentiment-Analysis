# 🧠 RNN for Sentiment Analysis (PyTorch)

## 📌 Project Overview

This project builds a **Sentiment Analysis model** using a **Recurrent Neural Network (RNN)** implemented in **PyTorch**.
The model analyzes text data (IMDB movie reviews) and classifies them into **positive** or **negative sentiments**.

---

## 🚀 Features

* Text preprocessing (lowercasing, URL removal, punctuation cleaning, HTML removal)
* Stopwords removal using NLTK
* Train-test split using Scikit-learn
* Deep learning model using PyTorch (RNN)
* Efficient data handling with DataLoader and TensorDataset

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* NLTK
* Scikit-learn
* PyTorch

---

## 📂 Project Structure

```
├── RNN_for_sentimentanalysis.ipynb   # Main notebook
├── README.md                         # Documentation
├── requirements.txt                  # Dependencies
├── dataset/                          # Dataset folder (not included)
```

---

## ⚠️ Dataset Information

The dataset (**IMDB Dataset.csv**) is not included in this repository due to its large size.

### 📥 How to Use Dataset

1. Download the IMDB dataset from an external source (e.g., Kaggle)
2. Create a folder named:

   ```
   dataset/
   ```
3. Place the dataset file inside it:

   ```
   dataset/IMDB Dataset.csv
   ```
4. Update the file path in the notebook if required

---

## ▶️ How to Run the Project

1. Clone the repository:

   ```bash
   git clone <your-repo-link>
   ```
2. Navigate to the project directory:

   ```bash
   cd <project-folder>
   ```
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
5. Open and run:

   ```
   RNN_for_sentimentanalysis.ipynb
   ```

---

## 📊 Model Workflow

* Load dataset
* Data cleaning and preprocessing
* Tokenization and text transformation
* Train-test split
* Convert data into tensors
* Build RNN model using PyTorch
* Train model using optimizer
* Evaluate model performance

---

## 📈 Future Improvements

* Upgrade to LSTM/GRU for better performance
* Hyperparameter tuning
* Add accuracy and loss visualizations
* Deploy as a web application (Streamlit)

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests.

---

## 👩‍💻 Author

**Priya Pandey**
MCA Student | Aspiring Data Scientist & Developer

---
