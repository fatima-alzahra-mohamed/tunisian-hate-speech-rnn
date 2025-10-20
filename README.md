# HateTune: Hate Speech Detection in Tunisian Dialect Using RNN-Based Deep Learning Models

## 📌 Overview

This repository presents a complete deep learning pipeline for **hate speech detection in the Tunisian Arabic dialect**, an under-resourced language variant with limited NLP tools and datasets.

To address this gap, **we collected, annotated, and published HateTune — the largest publicly available Tunisian dialect hate speech dataset to date — and published a peer-reviewed research paper based on it.**

Using this dataset, we implement and compare multiple **Recurrent Neural Network (RNN)** architectures for text classification, evaluating their ability to detect hate speech in social media content.

---

## 🧠 Key Features

✅ Largest Tunisian hate speech dataset (HateTune)  
✅ Dataset and research paper published by the dataset authors  
✅ End-to-end preprocessing and modeling pipeline  
✅ Arabic-specific text cleaning using Unicode ranges  
✅ Tokenization and padding with Keras  
✅ Embedding layer construction  
✅ Multiple RNN-based models implemented and compared:
- SimpleRNN (baseline)
- LSTM
- GRU
- Bidirectional LSTM (BiLSTM)

✅ Evaluation using Accuracy and AUC  
✅ Final comparison and conclusion included

---

## 📊 Dataset: HateTune (Created and Published by Us)

**Name:** HateTune – Hate Speech Detection Dataset in Tunisian Dialect  
**Authors:** *Our research team*  
**Size:** Largest available dataset for this dialect  
**Labels:** Hate speech vs. non-hate speech  
**Format:** CSV

📎 **Dataset on Kaggle:**  
https://www.kaggle.com/datasets/ikrammtimet/hate-speech-detection-dataset-in-tunisian-dialect

📎 **Research Paper (Springer):**  
https://link.springer.com/chapter/10.1007/978-3-031-79164-2_6

---

## 🧪 Models Implemented

| Model         | Purpose                         |
|---------------|----------------------------------|
| SimpleRNN     | Baseline recurrent model         |
| LSTM          | Captures long-term dependencies  |
| GRU           | Efficient LSTM alternative       |
| BiLSTM        | Best context-aware performance   |

---

## ✅ Results Summary (Best Model)

- **Best Model:** Bidirectional LSTM (BiLSTM)  
- **Validation Accuracy:** ~81%  
- **Validation AUC:** ~0.90+  
- **Conclusion:** BiLSTM outperforms other RNN variants by capturing context from both directions and achieving the highest discriminative power.

A detailed comparison and conclusion are available inside the notebook.

---

## 🚀 How to Run the Notebook

### ✅ Option 1 (Recommended): Run directly on Kaggle

1. Download or copy the `.ipynb` notebook from this repository.
2. Go to **Kaggle → Notebooks → New Notebook**
3. Upload the notebook.
4. In **“Add Data”**, search for:  
   **"Hate Speech Detection Dataset in Tunisian Dialect"** (HateTune dataset)
5. Attach the dataset.
6. Run all cells.

✅ No manual installation required — Kaggle already includes TensorFlow, Keras, and GPU support.

---

### ✅ Option 2: Run locally (for advanced users)

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/tunisian-hatespeech-rnn.git
   cd tunisian-hatespeech-rnn
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset from Kaggle and place it in a data/ folder.

4. Open the notebook using Jupyter or VS Code.

5. Run all cells.

---
## 🎯 Future Improvements (Planned)

- Implement Transformer / Attention-based models
- Use pre-trained embeddings (FastText, AraVec, Word2Vec)
- Experiment with threshold tuning and F1-score optimization
- Refactor code into modular Python scripts (src folder)
- Add model saving/loading + inference script
- Create a web demo or API for real-time hate speech detection

---

## 📢 Citation

If you use the HateTune dataset or this code, please cite our research paper:

> **"Hate Speech Detection in Tunisian Dialect Using Deep Learning Models"**  
> *Authors: [Your Name] et al.*  
> In: Springer (2024)  
> DOI/Link: https://link.springer.com/chapter/10.1007/978-3-031-79164-2_6

---

## 🤝 Acknowledgements

This dataset and research were created by **our team** to support the Arabic NLP community, especially for **low-resource dialects such as Tunisian Arabic**.

We hope this repository serves as a **benchmark and practical guide** for future research in hate speech detection and deep learning for dialectal Arabic.

---

## ⭐ Support

If you find this repository useful:

✅ Star this GitHub repo  
✅ Cite our paper  
✅ Share with other NLP researchers

---

**Feel free to contact me if you want the notebook refactored into production-ready code or extended with advanced models.**


