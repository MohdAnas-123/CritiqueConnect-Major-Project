# CritiqueConnect
### AI-Driven Semantic Analysis and Generative Feedback Synthesis

> B.Tech Final Year Major Project — KIET Group of Institutions, Ghaziabad  
> Affiliated to Dr. A.P.J. Abdul Kalam Technical University (AKTU)  
> Session 2025–26

---

## What is CritiqueConnect?

CritiqueConnect is an AI-powered peer feedback intelligence platform that transforms raw, unstructured peer reviews into structured, actionable insights. It combines BERT-based semantic analysis with GPT-based generative synthesis to do what no existing peer review tool does — aggregate feedback from multiple reviewers, remove redundancy, classify intent, and return a prioritised improvement plan the creator can act on immediately.

The platform is live at **[critique-connect-front-end.vercel.app](https://critique-connect-front-end.vercel.app/)**

---

## The Problem

Traditional peer review systems — Peergrade, Coursera peer review, Google Forms — collect feedback but do nothing with it. Five reviewers submit five blocks of raw text. The creator reads them in sequence, guesses which concerns are shared and which are outliers, and tries to make a plan from the resulting mess. There is no filtering, no synthesis, and no prioritisation.

CritiqueConnect fixes the organisation problem. Fix the organisation, and the feedback that was already there becomes actionable.

---

## Pipeline

```
Raw Peer Feedback
       ↓
Preprocessing  (normalise → tokenise → filter low-signal comments)
       ↓
BERT Semantic Analysis  (embed → classify sentiment + intent → cluster)
       ↓
Quality Scoring  (Q = w1×Sp + w2×Cl + w3×Cs)
       ↓
GPT Generative Synthesis  (summarise clusters → generate recommendations)
       ↓
Structured Report  (strengths · weaknesses · priority action plan)
```

---


## Backend Workflow

<p align="center">
  <img src="assets/workflow.png" alt="CritiqueConnect Workflow" width="1000"/>
</p>

---

## Results

| Metric | Result | Baseline |
|--------|--------|----------|
| Sentiment Classification Accuracy | **83%** | 71% (TF-IDF + SVM) |
| Intent Recognition Accuracy | **79%** | 61% (IBM Watson NLU) |
| Clustering Silhouette Score | **0.71** | 0.52 (TF-IDF K-Means) |
| Constructiveness (Human Eval) | **4.5 / 5** | 3.7 / 5 (ChatGPT direct) |

---

## Core Features

- BERT-based contextual embedding and sentiment classification
- Four-way intent recognition (Suggestion / Criticism / Appreciation / Clarification)
- Semantic clustering with automatic k selection via silhouette sweep
- Weighted quality scoring to filter low-effort feedback before synthesis
- GPT-based cluster summarisation and actionable recommendation generation
- Sentiment distribution visualisation (donut chart)
- Gamification layer — XP, badges, and leaderboard for reviewer incentives

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | ReactJS |
| Backend | FastAPI |
| NLP Models | BERT, SBERT, GPT-3.5-turbo |
| ML Framework | PyTorch |
| NLP Library | HuggingFace Transformers |
| Database | MongoDB |
| External API | OpenAI API |
| Deployment | Vercel (frontend) |
| Language | Python |

---

## Repository Structure

```
CritiqueConnect-Major-Project/
│
├── README.md
│
├── Project-report/
│   └── CritiqueConnect_Report.pdf
│
├── PPT/
│   └── CritiqueConnect_Presentation.pptx
│
├── Research-Paper/
│   └── CC_paper.pdf
│
├── Plagiarism-Report/
│   └── CritiqueConnect_plag.pdf
│
├── Proof-of-Submission/
│   └── CritiqueConnect-AI-Driven-Semantic-Analysis-and-Generative-Feedback-Synthesis.pdf
│
└── Source-Code-Links/
    └── links.md
```

---

## Source Code

Frontend, backend, and ML model repositories are listed in [`Source-Code-Links/links.md`](./Source-Code-Links/links.md)

**Live Platform:** [critique-connect-front-end.vercel.app](https://critique-connect-front-end.vercel.app/)

---

## Formulas Used

| Formula | Description | Reference |
|---------|-------------|-----------|
| `E(i) = BERT(f(i))` | Contextual embedding | Devlin et al., NAACL 2019 |
| `P(y\|x) = exp(z_y) / Σ exp(z_k)` | Softmax classification | Goodfellow et al., 2016 |
| `Similarity(A,B) = (A·B) / (‖A‖‖B‖)` | Cosine similarity | Reimers & Gurevych, 2019 |
| `J = Σ_j Σ_i ‖x(i,j) − c(j)‖²` | K-means objective | MacQueen, 1967 |
| `S = (b − a) / max(a, b)` | Silhouette score | Rousseeuw, 1987 |
| `Q = w1×Sp + w2×Cl + w3×Cs` | Quality scoring | Saaty, 1977 |
| `Engagement = α×Quality + β×Frequency` | Reviewer engagement | Hamari et al., 2014 |

---

## Future Scope

- Domain-specific BERT fine-tuning (code review, academic writing, design critique)
- Multimodal feedback — image, audio, and video input
- Reviewer credibility scoring based on contribution history
- Explainable AI layer for synthesis transparency
- SaaS deployment for institutional adoption

---

## Team

| Name | Roll No. | Email |
|------|----------|-------|
| Mohd Anas | 2200291520108 | mohd.2226cseai1133@kiet.edu |
| Nikhil Raikwar | — | nikhil.2226cseai1100@kiet.edu |
| Gaurav Verma | — | gaurav.2226cseai1153@kiet.edu |
| Hritik Roushan | — | hritik.2226cseai1103@kiet.edu |

**Supervisor:** Dr. Shelly Gupta — shelly.gupta24@gmail.com  

---

## Publication

**Conference:** 9th International Conference on Electronics, Communication and Aerospace Technology (ICECA-2025)  
**ISBN:** 979-8-3315-9928-7  
**Publisher:** IEEE  
**Paper:** *CritiqueConnect: Augmenting Human Creativity through AI-Driven Semantic Analysis and Adaptive Feedback Synthesis — A Review*

---

## License

Developed for academic and research purposes under KIET Group of Institutions, Ghaziabad.  
© 2025–26 CritiqueConnect Team. All rights reserved.