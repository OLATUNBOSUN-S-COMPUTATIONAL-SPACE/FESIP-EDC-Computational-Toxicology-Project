# FESIP-EDC-Computational-Toxicology-Project

> **Evaluating the Impacts of Endocrine Disrupting Chemicals on Nuclear Receptors via In Silico Characterization and Predictive Toxicological Modeling within a One Health System.**

---

## 🔬 Project Overview
[cite_start]This project establishes a predictive framework that accounts for receptor flexibility, allosteric regulation, and cross-species conservation to characterize the toxicological potential of endocrine-disrupting chemicals (EDCs)[cite: 22].

### 👥 Research Team
* **Lead Researcher:** Olatunbosun Agunbiade
* **Supervisor:** Dr. Bolorunduro
* **Team Members:** Badawi Mohammed, Imene Malleem, Chukwu Maryann

---

## 📅 Working Protocol & Timeline

### Phase 1: Data Curation & Structural Prep (Weeks 1–3)
[cite_start]**Objective:** Construct a data pipeline for comparative cross-species assessment[cite: 24, 70].

| Sub-Phase | Lead | Tasks & Responsibilities |
| :--- | :--- | :--- |
| **A. Chemical Curation** | Olatunbosun | [cite_start]Curate 300–500 EDCs from ChEMBL/ToxCast; retrieve 3D structures via PubChem[cite: 34, 35]. |
| **B. Structural Prep** | Imene & Maryann | [cite_start]Retrieve 3D models for Human, Mouse, and Zebrafish from PDB/AlphaFold; standardize structures[cite: 37, 38, 39]. |
| **C. Feature Engineering** | Olatunbosun | [cite_start]Generate molecular/ADMET descriptors using RDKit and DeepChem for the initial feature matrix[cite: 40, 41]. |

### Phase 2: Predictive Modeling & Analytics (Weeks 4–7)
[cite_start]**Objective:** Develop a Random Forest classifier for predictive hazard assessment[cite: 25, 71].

| Sub-Phase | Lead | Tasks & Responsibilities |
| :--- | :--- | :--- |
| **A. EDA** | Olatunbosun | [cite_start]Perform exploratory data analysis; generate correlation heatmaps for bioaccumulation indicators[cite: 44]. |
| **B. Model Training** | Badawi & Olatunbosun | [cite_start]Implement Random Forest classifier using Scikit-learn for hazard potential prediction[cite: 42, 43]. |
| **C. Validation** | Badawi & Olatunbosun | [cite_start]Execute scaffold-based data splitting and k-fold cross-validation; document ROC–AUC and F1[cite: 45, 46, 47]. |

### Phase 3: Molecular Docking & Binding Stability (Weeks 8–10)
[cite_start]**Objective:** Implement a dual-site docking protocol for orthosteric and allosteric mapping[cite: 26, 72].

| Sub-Phase | Lead | Tasks & Responsibilities |
| :--- | :--- | :--- |
| **A. Ligand Opt.** | Imene & Maryann | [cite_start]Standardize protonation/geometries via BIOVIA Discovery Studio or Meeko; convert to PDBQT[cite: 50]. |
| **B. Dual-Grid Docking** | Olatunbosun & Imene | [cite_start]Conduct simulations using AutoDock Vina to evaluate site-specific interactions[cite: 51]. |
| **C. Interaction Analysis** | Joint Team | [cite_start]Use PyMOL for 3D binding models, interaction diagrams, and electrostatic surface representations[cite: 52]. |

---

## 🧪 Final Stage: Integrated Hazard Synthesis (Weeks 11–12)
[cite_start]**Objective:** Synthesize data into a unified hazard profile characterizing risk across vertebrate species[cite: 28, 73].

### 1. Integration Pillars (Joint Task)
* [cite_start]**ML Predictions (Badawi):** Toxicity classifications from the Random Forest model[cite: 59].
* [cite_start]**Docking Scores (Imene):** Binding affinity values ($kcal/mol$) across all species[cite: 59].
* [cite_start]**ADMET Metrics (Maryann):** Descriptors for metabolic stability and bioaccumulation[cite: 59].
* [cite_start]**Composite Ranking (Olatunbosun):** Mathematical weighting to produce the final Comparative Hazard Ranking[cite: 60].

### 2. Integrated Workflow Protocol
* **Data Normalization:** Scale all metrics (0 to 1) for direct comparative analysis.
* [cite_start]**One Health Synthesis:** Identify chemicals with high hazard potential across all three vertebrate taxa[cite: 61].
* [cite_start]**Visual Documentation:** Finalize ROC–AUC curves, interaction figures, and the master Hazard Heatmap[cite: 56].

---

## 🛠 Project Management & Standards
* [cite_start]**Version Control:** This **private GitHub repository** serves as the primary host for all source code, analysis pipelines, and structural files[cite: 33, 149].
* **Supervision:** Olatunbosun will report weekly progress to **Dr. [cite_start]Bolorunduro**, who will conduct the final review of the research manuscript[cite: 151].
* **Storage Formats:** Datasets are stored in **CSV**; visualizations rendered as high-resolution **PDF/PNG**[cite: 55, 56].
* [cite_start]**Ethical Commitment:** This project supports the **3Rs of animal research** (Replacement, Reduction, Refinement) through computational modeling[cite: 68].
