# Legal-Clause-Risk-Detection

**Risk-Aware Transformer with Dynamic Attention Reweighting for Legal Clause Risk Detection**

This project presents a Transformer-based legal NLP framework for automatically identifying risky and potentially unfair clauses in Terms of Service and Privacy Policy documents.

The proposed model combines semantic representations, lexical saliency, attention supervision, and explainable AI techniques to improve clause-level risk detection while maintaining strong generalization across legal datasets.

---

## Overview

Understanding lengthy legal agreements is challenging for most users. This project introduces a risk-aware Transformer architecture that automatically detects clauses associated with privacy risks, liability limitations, arbitration agreements, unilateral modifications, and other potentially unfair contract terms.

The framework extends domain-specific Transformer models by incorporating hybrid saliency signals and attention supervision to improve interpretability and predictive performance.

---

## Key Features

- Legal-BERT backbone
- Dynamic Attention Reweighting
- Hybrid TF-IDF + SBERT saliency
- Expert Risk Mask supervision
- KL-Divergence attention alignment
- Mixed Precision Training
- Explainable AI
- Cross-dataset generalization

---

## Datasets

- CLAUDETTE
- LexGLUE UNFAIR-ToS

---

## Baseline Models

The proposed framework is compared against:

- TF-IDF + SVM
- BERT-base
- LEGAL-BERT
- Longformer

---

## Methodology

The framework consists of:

- Data preprocessing pipeline
- Hybrid saliency extraction
- MMR redundancy mitigation
- Risk-aware attention supervision
- Transformer fine-tuning
- Model evaluation
- Ablation study
- Cross-dataset validation

---

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- SentenceTransformers
- Scikit-learn
- Pandas
- NumPy

---

## Explainability

The model incorporates multiple explainability mechanisms:

- Attention visualization
- Dynamic Attention Reweighting
- Hybrid lexical and semantic saliency
- Expert-guided attention supervision

---

## Repository Structure

```text
Legal-Clause-Risk-Detection/
│
├── RM_2026_02_FINAllll.ipynb
└── README.md
```

---

## Research Contributions

- Introduced Dynamic Attention Reweighting for legal clause classification.
- Combined TF-IDF and SBERT saliency for clause-level representation.
- Improved Transformer attention using expert-guided KL-divergence supervision.
- Demonstrated strong generalization across multiple legal NLP benchmarks.

---

## Publication Status

Research manuscript currently in preparation.

---

## Author

**Asma Alkayali**

AI Engineer | Machine Learning Engineer

King Faisal University

Email: alkayaliasma@gmail.com  LinkedIn: www.linkedin.com/in/asma-alkayali
