# 📖 Traditional Arabic Medicine Validation System
 
> **Agentic AI Course Project @ Egypt University of Informatics | 2026**
 
---
 
## 🧠 What is this project?
 
This project bridges a **16th-century Arabic medical manuscript** and **modern biomedical science**.
 
The book — *تذكرة أولي الألباب والجامع للعجب العجاب* (*Tadhkirat Uli al-Albab*) by **Dawud al-Antaki** — contains hundreds of herbal medicine prescriptions: herbs, diseases they treat, treatment plans, and their effects. The question this project asks is simple but profound:
 
> *Does what a 16th-century physician prescribed hold up against modern peer-reviewed science?*
 
Using NLP, OCR, and an agentic AI pipeline, we extract that knowledge, structure it, and automatically validate it against contemporary academic literature.
 
---
 
## ⚙️ How it works
 
The system is built in two layers:
 
**Layer 1 — Preprocessing (Knowledge Extraction)**
- OCR pipeline extracts Arabic text from the manuscript
- NLP models identify and structure: herb names (Arabic + English + scientific), diseases, treatment plans, side effects
- Output: two clean structured datasets with model-assessed translation accuracy scores
**Layer 2 — Validation (Evidence-Based Verification)**
- Each extracted claim is formed into a hypothesis:
  *"Herb X treats Disease Y via Treatment Plan Z and has Side Effects W"*
- An agentic pipeline queries **Google Scholar** and **biomedical databases** to find peer-reviewed evidence
- Results are matched, scored, and flagged as validated, partially validated, or unverified
---
 
## 🛠️ Tech Stack
 
| Layer | Technologies |
|---|---|
| NLP & Extraction | Python, OCR, NLP Pipelines |
| Agentic AI | LangChain, LLMs, Prompt Engineering |
| Data & APIs | FastAPI, Google Scholar API, Biomedical Databases |
| Data Storage | Structured Excel Datasets |
 
---
 
## 📂 Repository Status
 
> 🚧 **Full source code, datasets, and documentation will be uploaded upon project completion.**
>
> This project is currently in active development as part of the Agentic AI course. The complete pipeline, dataset samples, validation results, and setup guide will all be pushed here soon — stay tuned.
 
---
 
## 👤 Author
 
**Seif Elislam** — AI Engineering Student @ Egypt University of Informatics
[LinkedIn](https://www.linkedin.com/in/seifelislam-ai/) | [GitHub Profile](https://github.com/Seif0Elislam)
