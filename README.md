# Text-Data-Annotation-Quality-Analysis_NLP


A Python-based project for quality analysis, preprocessing, and NLP classification of labeled SMS text data.
The project demonstrates a complete workflow from raw text data quality checks to preprocessing, TF-IDF feature extraction, machine learning classification, and structured reporting.

---

## Project Objective

The objective of this project is to prepare and analyze SMS text data for machine learning by:

- Inspecting dataset structure and quality
- Identifying missing and duplicate records
- Checking label distribution and text consistency
- Cleaning and preprocessing text
- Reviewing data after preprocessing
- Converting text into numerical features using TF-IDF
- Building a classification model
- Evaluating model performance
- Generating structured data-quality and model-performance reports

---

## Dataset

The project uses the **SMS Spam Collection dataset**.

The dataset contains SMS messages classified into two categories:

- `ham` — legitimate message
- `spam` — spam message

### Dataset format

The source data is tab-separated and contains two fields:

```text
label    message


Project Structure:-

SMS_Text_Data_Quality_Analysis/
│
├── data/
│   └── data.csv
│
├── outputs/
│   ├── data_quality_report.csv
│   ├── model_performance.csv
│   ├── top_spam_features.csv
│   └── top_ham_features.csv
│
├── text_data_quality_analysis.ipynb
├── README.md
└── requirements.txt


