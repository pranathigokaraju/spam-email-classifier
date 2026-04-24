\# 📧 Spam Email Classifier



A simple spam email classifier built with \*\*PyTorch\*\* using a feedforward neural network and the SMS Spam Collection dataset.



\---



\## 🚀 Features



\- Text preprocessing with Bag-of-Words

\- 3-layer feedforward neural network

\- Training with validation metrics

\- Evaluation: Accuracy, Precision, Recall, F1, Confusion Matrix

\- Google Colab notebook included



\---



\## 📁 Project Structure

spam-email-classifier/

├── README.md

├── requirements.txt

├── .gitignore

├── spam\_email\_classifier.ipynb   ← Run in Google Colab

├── data/

│   └── download\_data.py          ← Auto-downloads dataset

├── models/

│   └── spam\_classifier.py        ← Neural network model

└── utils/

├── preprocess.py             ← Tokenizer \& vocabulary

└── dataset.py                ← PyTorch Dataset class



\---



\## ⚙️ How to Run (Google Colab)



1\. Go to \[colab.research.google.com](https://colab.research.google.com)

2\. Click \*\*File → Upload notebook\*\*

3\. Upload `spam\_email\_classifier.ipynb`

4\. Click \*\*Runtime → Run all\*\*



> 💡 Tip: Enable GPU — go to \*\*Runtime → Change runtime type → T4 GPU\*\*



\---



\## 📦 Requirements

torch

numpy

pandas

scikit-learn

matplotlib

seaborn



Install locally with:

```bash

pip install -r requirements.txt

```



\---



\## 📊 Dataset



Uses the \[SMS Spam Collection](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection) dataset from UCI.  

Run `data/download\_data.py` to download it automatically.



\---



\## 🧠 Model Architecture



\- Input: Bag-of-Words vector

\- Hidden Layer 1: 128 neurons + ReLU

\- Hidden Layer 2: 64 neurons + ReLU

\- Output: 2 classes (spam / not spam)



\---



\## 📬 Contact



Feel free to open an issue or pull request!

