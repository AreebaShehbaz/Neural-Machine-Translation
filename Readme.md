

---

# 🧠 Neural Machine Translation (English → French)

This project implements a **sequence-to-sequence (Seq2Seq)** model using **Keras LSTM** networks to translate sentences from **English to French**.
It demonstrates how deep learning models can learn complex language mappings using character-level neural translation.

---

## 📚 Table of Contents

* [Overview](#overview)
* [Project Files](#project-files)
* [How It Works](#how-it-works)
* [Dataset](#dataset)
* [Model Architecture](#model-architecture)
* [Installation](#installation)
* [Training the Model](#training-the-model)
* [Making Predictions](#making-predictions)
* [Results](#results)
* [Author](#author)

---

## 🧾 Overview

This project trains an **LSTM encoder-decoder model** to translate English sentences into French.
It uses a **character-level** translation approach — meaning every character (not word) is treated as a token.

The model:

* Encodes English sentences into vector representations.
* Decodes those vectors into corresponding French sentences.

---

## 📁 Project Files

| File            | Description                                                                          |
| --------------- | ------------------------------------------------------------------------------------ |
| `train.py`      | Builds and trains the Seq2Seq model using Keras and saves it as `s2s.h5`.            |
| `predict_py.py` | Loads the trained model and performs inference (translation) on new English inputs.  |
| `fra.txt`       | English-French sentence pairs dataset (from [Tatoeba Project](https://tatoeba.org)). |
| `s2s.h5`        | Trained Keras model file generated after training.                                   |

---

## ⚙️ How It Works

### Step 1: Data Preprocessing

* Sentences are read from `fra.txt` in the format:

  ```
  english_sentence    french_sentence    attribution
  ```
* Each character is converted into a one-hot vector.
* Special tokens `\t` (start) and `\n` (end) are added to French sentences.

### Step 2: Model Training (`train.py`)

* The model is trained using **Encoder–Decoder LSTM architecture**.
* The **encoder** reads the input sentence and compresses it into a hidden state.
* The **decoder** uses that hidden state to generate the translated sentence.

### Step 3: Inference (`predict_py.py`)

* The trained model (`s2s.h5`) is loaded.
* A given English sentence is tokenized and fed into the encoder.
* The decoder generates one French character at a time until the end token `\n` is produced.

---

## 🧠 Model Architecture

**Encoder–Decoder Seq2Seq Network**

```
Input (English) → Encoder (LSTM) → Hidden State → Decoder (LSTM + Dense Softmax) → Output (French)
```

**Key Parameters:**

* `latent_dim = 256`
* `batch_size = 64`
* `epochs = 100`
* `num_samples = 10000`

---

## 🧩 Dataset

Uses the **English-French sentence pairs** dataset `fra.txt` from the **[ManyThings](https://www.manythings.org/anki/)** project.
Each line contains:

```
english_sentence <tab> french_sentence <tab> attribution
```

---

## 🛠️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AreebaShehbaz/Neural-Machine-Translation.git
   cd Neural-Machine-Translation
   ```

2. Install required dependencies:

   ```bash
   pip install tensorflow keras numpy
   ```

3. Download or include `fra.txt` dataset inside the project folder.

---

## 🚀 Training the Model

Run the training script to build and train the model:

```bash
python train.py
```

After training, a file named `s2s.h5` will be saved in your project directory.

---

## 🔮 Making Predictions

Once the model is trained, test it by running:

```bash
python predict_py.py
```

Example output:

```
Input:  How are you?
Translated:  Comment ça va ?
```

---

## 📊 Results

* Achieves character-level translation on the English-French dataset.
* Demonstrates Seq2Seq learning using LSTM.
* Can be extended for word-level or multi-language translation.

---


---

## 👩‍💻 Author

**Areeba Shehbaz**
Department of Computer Science
University of Engineering and Technology, Lahore
📅 *2025*

---
