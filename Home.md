# Effects of NMDA antagonists on social behavior: a systematic review and meta-analysis of preclinical studies

This project contains the full research workflow, datasets, and outputs associated with a systematic review and meta-analysis examining the effects of non-competitive NMDA receptor antagonists on social behaviour in laboratory animals, with complementary analyses of antipsychotic modulation and locomotor activity.

The repository is designed to support transparency, reproducibility, and reuse. All major stages of the review process — from database searching and study selection to data extraction, analysis, and risk-of-bias assessment — are organised into clearly labelled folders.

This Wiki provides a high-level overview of the project and explains where specific materials can be found.

---

## 📂 Project Structure Overview

The top-level project contains the following folders:

- **Raw extracted data**
- **Meta-analysis**
- **Flowchart files**
- **Risk of bias**

Each folder corresponds to a distinct stage of the systematic review workflow.

---

## 📊 Raw extracted data

This folder contains the consolidated datasets generated after data extraction and cleaning.

### Contents
- **nmda_social_behavior.csv / .xlsx**  
  Master dataset containing all extracted data for experiments evaluating NMDA receptor antagonists.

- **antipsychotics_social_behavior.csv / .xlsx**  
  Master dataset containing all extracted data for experiments evaluating antipsychotic modulation in NMDA antagonist–exposed animals.

---

## 📈 Meta-analysis

This folder contains all statistical analysis scripts, analysis-ready datasets, and outputs.

### Structure
- **antipsychotics_on_nmda/**
- **nmda_antagonist_effects/**

Each subfolder typically contains:
- Reproducible analysis scripts (`.Rmd`)
- Rendered outputs (`.html`)
- Generated figures and tables
- Analysis-ready datasets specific to that meta-analysis

---

## 🔄 Flowchart files

This folder contains materials used to generate the PRISMA flow diagram.

### Contents
- **flowchart.Rmd**  
  Script used to generate the flowchart.

- **flowchart.html**  
  Rendered interactive version.

- **prisma_flow_diagram.png**  
  Final static image of the flow diagram.

---

## ⚖️ Risk of bias

This folder contains the risk-of-bias assessments and reliability analyses.

### Contents
- **RISK OF BIAS ASSESSMENT GUIDE.pdf**  
  Operational definitions and decision rules for bias assessment.

- **rob_and_interrater.Rmd / rob_and_interrater.html**  
  Scripts and rendered reports for bias analysis and inter-rater reliability.

- **inter_rater_kappa_raw_data.xlsx**  
  Raw data used for reliability calculations.

- **rob_raw_data.xlsx**  
  Raw risk-of-bias ratings.

- **figures/**  
  Summary plots and visualisations.

---

## 📌 How to navigate this project

If you are looking for:

- **Master extracted datasets →** `Raw extracted data`  
- **Datasets and scripts for a specific meta-analysis →** `Meta-analysis` (open the relevant subfolder)  
- **Statistical outputs and figures →** `Meta-analysis`  
- **PRISMA flow diagram →** `Flowchart files`  
- **Risk-of-bias assessment →** `Risk of bias`  

---

## 📬 Contact and reuse

This project is maintained by the study authors.  
For questions, reuse, or collaboration, please contact the project team or open an issue via the associated GitHub repository.

All materials are shared for academic and non-commercial reuse in accordance with the project licence.