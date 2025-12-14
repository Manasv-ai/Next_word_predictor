# Next Word Predictor using LSTM

This project is an **LSTM-based Next Word Prediction system** trained on literary text (*Hamlet* by William Shakespeare). Given an input sequence of words, the model predicts the most likely next word using a trained deep learning model.

The project demonstrates **NLP preprocessing, sequence modeling, and inference using a trained neural network**, making it a strong end-to-end example of applied Deep Learning.

---

## 🚀 Features

* Text preprocessing and tokenization
* Sequence generation for language modeling
* LSTM-based neural network for next-word prediction
* Pre-trained model included for direct inference
* Simple Python script for prediction
* Experimentation notebook for training & analysis

---

## 🧠 Model Architecture

* Embedding Layer
* LSTM Layer(s)
* Dense Output Layer with Softmax

The model is trained to predict the next word based on a fixed-length input sequence.

---

## 📁 Project Structure

```
Next_word_predictor/
│── .gitignore
│── experiment.ipynb        # Training & experimentation notebook
│── hamlet.txt              # Training text corpus
│── main.py                 # Prediction script
│── next_word_lstm.h5       # Trained LSTM model
│── tokenizer.pickle        # Saved tokenizer
│── requirement.txt         # Project dependencies
```

---

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/Manasv-ai/Next_word_predictor.git
cd Next_word_predictor
```

2. Create and activate a virtual environment (optional but recommended)

3. Install dependencies:

```bash
pip install -r requirement.txt
```

---

## ▶️ How to Run

Run the prediction script:

```bash
python main.py
```

Enter a sequence of words when prompted, and the model will predict the next word.

---

## 📊 Training Details

* Dataset: *Hamlet* by William Shakespeare
* Framework: TensorFlow / Keras
* Tokenization: Keras Tokenizer
* Loss Function: Categorical Crossentropy
* Optimizer: Adam

Training and experimentation details are available in `experiment.ipynb`.

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* NumPy
* Pickle
* Jupyter Notebook

---

## 📌 Use Cases

* Language modeling
* Text auto-completion
* NLP learning project
* Deep learning portfolio project

---

## 📄 License

This project is for **educational and learning purposes**.

---

## ✨ Author

**Manas Khatri**
BTech Mathematics & Computing
Aspiring Data Scientist / AI Engineer
