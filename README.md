# Knowledge Aware Evaluation of LLM Summaries for Legal Documents

UG research paper implementation focused on legal document summarization and intent-aware evaluation.

## Team
- Aditi Singh (https://github.com/Aditi-Singh-15)
- Vasundhra Singh
- Vaishnavai

## Project Overview
This repository contains:
- Legal document datasets (Indian and Australian).
- Multiple summarization approaches (extractive and abstractive).
- Intent-focused evaluation inputs for analyzing summary quality.
- A demo app for running the pipeline end-to-end.

### What This Project Solves
Standard overlap metrics (ROUGE, BLEU) do not always reflect whether a legal summary preserves the case intent. This project adds intent-aware evaluation so summaries are judged on whether they capture case-defining phrases (e.g., murder, robbery, land dispute, corruption) in addition to lexical similarity.

### Key Idea: Intent-Aware Evaluation
Summaries are evaluated against intent phrases tied to the case category. The evaluation checks whether model outputs contain phrases that reflect the legal intent of the document, not just surface word overlap.

## Repository Structure

```bash
├── JointBert_input_dataset_indian/   # JointBERT formatted dataset
├── dataset/                          # Raw texts, labels, and intent phrases
├── demo_app_code/                    # Streamlit demo app
├── summarization_models/             # Summarization model notebooks/code
├── GUIDE.md
└── README.md
```

## Dataset Summary
- Indian dataset: 93 Supreme Court judgments with manually annotated intent phrases and category labels.
- Australian dataset: auto-extracted intent phrases using the Indian-trained intent extractor, used for transfer learning checks.

## Summarization Models Included
- BERT-based extractive summarizer.
- Graphical Model (CRF + scoring mixture).
- LetSum (legal-domain rule-based extractive).
- CaseSummarizer (external notebook integration).
- Legal-LED (transformer abstractive, GPU required).
- Abstractive LSTM (seq2seq with attention).

## Evaluation Metrics
- ROUGE and BERTScore for overlap/semantic similarity.
- Intent-aware metric based on predicted phrases vs. gold phrases for each case.

## Demo App
The Streamlit app in demo_app_code lets you paste a case, choose a summarizer, and view intent-aware evaluation results.

## Quick Start (Local)
```bash
cd demo_app_code
pip install -r requirements.txt
streamlit run app.py
```

## Running Notebooks (Colab)
Use the notebooks under summarization_models. legal-led.ipynb needs a GPU runtime.


