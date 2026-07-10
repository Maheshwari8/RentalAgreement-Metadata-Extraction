# 📄 Rental Agreement Metadata Extraction

An AI-powered system that automatically extracts important metadata from rental agreement documents using OCR and Hugging Face Transformers.

---

## 🚀 Project Overview

This project extracts key information from rental agreement documents such as:

- Agreement Value
- Agreement Start Date
- Agreement End Date
- Renewal Notice (Days)
- Party One
- Party Two

The system processes rental agreement images and documents, extracts text using OCR, and predicts metadata using Transformer-based models.

---

## ✨ Features

- 📄 Reads rental agreement documents
- 🔍 Extracts text using OCR
- 🤖 Uses Hugging Face Transformers for metadata extraction
- 📊 Stores extracted metadata in CSV format
- 📈 Evaluates prediction performance

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Pillow (PIL)
- Hugging Face Transformers
- PyTorch
- OCR (Image/Text Processing)

---

## 📂 Project Structure

```
RentalAgreement-Metadata-Extraction/
│
├── RentalAgreement_Metadata_Extraction.ipynb
├── prepared_training_data.csv
├── predictions.csv
├── test_predictions.csv
├── README.md
└── sample_documents/
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/RentalAgreement-Metadata-Extraction.git
```

Install the required packages

```bash
pip install pandas numpy pillow transformers torch
```

---

## ▶️ Run the Project

Open the Jupyter Notebook

```bash
jupyter notebook
```

Run

```
RentalAgreement_Metadata_Extraction.ipynb
```

---

## 📊 Output

The project generates:

- Extracted metadata
- Prediction CSV file
- Test prediction CSV file
- Performance evaluation

Example Output

| Filename | Agreement Value | Start Date | End Date |
|----------|-----------------|------------|----------|
| Rental-1 | 12000 | 01.04.2008 | 31.03.2009 |

---

## 📌 Future Improvements

- Support PDF documents
- Improve extraction accuracy
- Build a Streamlit web application
- Deploy on the cloud

---

## 👩‍💻 Author

**Maheshwari M**

Artificial Intelligence & Machine Learning Engineer

GitHub: https://github.com/Maheshwari8

---

## ⭐ If you found this project useful, please give it a star!
