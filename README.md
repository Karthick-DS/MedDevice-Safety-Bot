# 🛡️ Medical Device Safety Intelligence Pipeline
**Automated Extraction and Risk Analysis of Medical Device Failures**

## 📖 Project Overview
This project establishes an end-to-end data engineering pipeline that monitors real-world medical device performance. By integrating live federal data (FDA) with cloud-native storage and Large Language Models (LLMs), the system automates the transition from raw technical failure logs to clinical risk assessments.

## 🛠️ Technical Architecture


* **Data Ingestion:** Automated extraction of JSON records from the **OpenFDA Medical Device Recall API**.
* **Data Validation:** Python-based cleaning layer to resolve schema inconsistencies and handle "junk" metadata (e.g., invalid ISO-8601 timestamps).
* **Cloud Warehousing:** Persistence of cleaned data into **Snowflake**, utilizing high-performance storage for medical records.
* **Inference Engine:** Integration of **Meta Llama-3-8B-Instruct** via LangChain to perform Natural Language Processing (NLP) on defect descriptions.

## 🎯 Implementation Highlights
- **Data Integrity:** Implemented "Coercion" logic to handle out-of-bounds dates (e.g., year 0012) that would typically crash a data pipeline.
- **Safety Translation:** Developed a "Medical Safety Expert" persona for the AI to translate engineering defects into clear patient-wellbeing insights.

## 🚀 Impact for Quality Engineering
This project mimics the **FMEA (Failure Mode and Effects Analysis)** process. It identifies where initial testing may have been insufficient, allowing for **Continuous Quality Improvement (CQI)** and faster response to field failures.
