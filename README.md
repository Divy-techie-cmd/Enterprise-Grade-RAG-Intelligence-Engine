
<!-- ===================================================== -->
<!-- ENTERPRISE RAG QUALITY | ANIMATED PROJECT README -->
<!-- ===================================================== -->

<div align="center">

# 🧠 ENTERPRISE RAG QUALITY

### ⚡ AI-Powered Retrieval-Augmented Generation Quality Prediction

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=750&lines=Evaluating+RAG+Answer+Grounding;Machine+Learning+%7C+NLP+%7C+AI+Engineering;Predicting+Answer+Groundedness;Building+Reliable+AI+Systems" alt="Typing Animation"/>

<br/>

<img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Project-RAG%20Quality-purple?style=for-the-badge"/>

<br/><br/>

**An end-to-end machine learning project for predicting answer grounding using retrieval metadata and engineered features.**

<br/>

</div>

---

## 🚀 Project Overview

Enterprise RAG Quality is a machine learning classification project designed to predict whether an answer is grounded based on retrieval-related metadata.

The project generates **2,000 synthetic records** and predicts the `answer_grounded` target using multiple machine learning algorithms.

> Note: This project does not implement actual vector search, document retrieval, or LLM inference. Results measure how well models recover simulated patterns, not real-world RAG performance.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🧠 Machine Learning
- Logistic Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- ROC-AUC model selection

</td>
<td width="50%">

### 📊 Analytics Dashboard
- Interactive predictions
- Model performance analytics
- Data visualization
- CSV download
- Prediction interface

</td>
</tr>
<tr>
<td width="50%">

### ⚙️ Feature Engineering
- Score × Chunks
- Document freshness
- Retrieval metadata
- Synthetic dataset generation

</td>
<td width="50%">

### 📁 Model Management
- Model comparison
- Cross-validation
- Best model selection
- Saved model artifacts
- Automated output generation

</td>
</tr>
</table>

---

## 🔬 Input Features

| Feature | Description |
|---|---|
| `retrieval_score` | Retrieval relevance score |
| `chunks_retrieved` | Number of retrieved chunks |
| `query_length` | Length of user query |
| `doc_age_days` | Document age in days |

### ⚡ Engineered Features

```python
score_chunks = retrieval_score * chunks_retrieved

freshness = 1 / (1 + doc_age_days)
```

---

## 🏗️ Machine Learning Workflow

```mermaid
flowchart TD
    A["📥 Synthetic Data Generation"] --> B["🧹 Data Loading"]
    B --> C["⚙️ Feature Engineering"]
    C --> D["✂️ Train-Test Split"]
    D --> E["🤖 Train ML Models"]
    E --> F["📊 3-Fold Cross Validation"]
    F --> G["🏆 Best Model Selection"]
    G --> H["📈 Test Evaluation"]
    H --> I["💾 Save Model & Results"]
    I --> J["🌐 Streamlit Dashboard"]

    style A fill:#164e63,color:#fff
    style G fill:#166534,color:#fff
    style J fill:#6b21a8,color:#fff
```

---

## 🤖 Models Compared

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Linear classification baseline |
| Random Forest | Ensemble classification |
| Extra Trees | Randomized tree ensemble |
| Gradient Boosting | Sequential boosting |

**Model selection:** The highest 3-fold cross-validated ROC-AUC determines the selected model. Held-out test metrics are reported separately.

---

## 📊 Model Evaluation

The project generates:

- ROC-AUC
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Model comparison leaderboard

All results are generated inside the `outputs/` directory.

---

## 🖥️ Dashboard Preview

<div align="center">

<img src="https://placehold.co/1000x500/0d1117/00d9ff?text=Enterprise+RAG+Quality+Dashboard+Preview" width="90%" alt="Dashboard Preview"/>

**Interactive Streamlit Dashboard**

</div>

Replace the placeholder above with your actual dashboard screenshot when available.

---

## 📂 Project Structure

```text
Enterprise-RAG-Quality/
│
├── README.md
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── outputs/
│   └── .gitkeep
│
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

---

## ⚡ Installation & Execution

### 1. Clone Repository

```bash
git clone https://github.com/Divya-techie-cmd/Enterprise-RAG-Quality.git

cd Enterprise-RAG-Quality
```

### 2. Create Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Generate Dataset

```bash
python -m src.generate_data
```

### 6. Train & Evaluate Models

```bash
python main.py
```

### 7. Launch Dashboard

```bash
streamlit run app.py
```

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,sklearn,numpy,pandas,git,github,vscode" alt="Technology Stack"/>

<br/><br/>

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Joblib-3776AB?style=flat-square"/>

</div>

---

## 🎯 Project Objectives

- Understand RAG-related retrieval quality signals.
- Apply feature engineering to retrieval metadata.
- Compare multiple classification algorithms.
- Evaluate models using cross-validation.
- Build an interactive ML prediction dashboard.
- Generate reproducible model evaluation outputs.

---

## 👨‍💻 Author

<div align="center">

### Divytosh Upadhyay

**AI Engineer | Machine Learning | Data Science | Generative AI**

<a href="https://github.com/Divya-techie-cmd">
<img src="https://img.shields.io/badge/GitHub-Divya--techie--cmd-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://linkedin.com/in/divytosh-upadhyay-250387290">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

<br/><br/>

**Building intelligent systems through Machine Learning, AI and Automation.**

</div>

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,100:7B2FF7&height=120&section=footer" width="100%"/>

</div>
