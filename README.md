<div align="center">
  <a href="mailto:sanderskeanedylan@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/sanderskeaned"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Open_to-Software_%26_AI%2FML_Roles-2563EB?style=for-the-badge" alt="Open to software and AI/ML roles">
</div>

<br>

Final-year Informatics student at UKRIDA, Jakarta. I build **full-stack web applications** with TypeScript and Python and work on **applied machine learning**, from research pipelines to models served behind an API.

AI research assistant on a Dikti-funded study · Teaching assistant for undergraduate and master's courses · Two published papers · GPA 3.95/4.00

---

## Currently

- **Finishing** my undergraduate thesis (defense in January 2027): four ML models for breast cancer subtype classification on TCGA-BRCA RNA-seq, best macro-F1 0.918
- **Researching** supply-chain agility with a hybrid SEM + Random Forest pipeline, as a research assistant on a Dikti national grant
- **Teaching** Computer Vision and Image Processing (undergraduate), plus Machine Learning Fundamentals and AI Research Methodology in UKRIDA's Master of Artificial Intelligence program

---

## Selected work

<details open>
<summary><b>🧪 Center for Health Psychology</b>: digital assessment platform, live &nbsp;<code>Next.js</code> <code>tRPC</code> <code>PostgreSQL</code> <code>RBAC</code></summary>

<br>

Assessment platform for UKRIDA's Center for Health Psychology. It administers four validated psychological instruments (PSS-10, GPIUS-2, SRS, SRQ-29) and scores them automatically.

Type-safe tRPC API over a relational PostgreSQL schema (Drizzle ORM), with role-based access for four user roles. The scoring engine is the subject of a manuscript prepared for **JTIIK (SINTA 2)**.

→ **[center-for-health-psychology](https://github.com/sanderskeaned/center-for-health-psychology)** · live at **[chp.my.id](https://chp.my.id)**

</details>

<details>
<summary><b>🫁 Krida LungVision</b>: chest X-ray multi-pathology classifier, team course project &nbsp;<code>PyTorch</code> <code>ONNX</code> <code>FastAPI</code> <code>Next.js</code></summary>

<br>

Built with a team of four for a Computer Vision course. DenseNet121 on NIH ChestX-ray14, exported to ONNX Runtime for **under-50 ms inference** behind a FastAPI backend. I built the web application: the Next.js case-review dashboard and the API around the model.

**The constraint that shaped it:** the model never decides alone. Per-pathology Grad-CAM heatmaps feed a radiologist review queue (Critical / Moderate / Routine), because in a clinical setting an unreviewed prediction is a liability, not a feature.

| | |
| --- | --- |
| Inference | < 50 ms via ONNX Runtime |
| Dataset | NIH ChestX-ray14, 112,120 images |
| Classes | 13 pathologies (multi-label) |
| Mean AUC | 0.68 |
| Explainability | Per-pathology Grad-CAM |

→ **[krida-lungvision](https://github.com/sanderskeaned/krida-lungvision)**
</details>

<details>
<summary><b>⚙️ Computer Fault Detection</b>: ML classifier + LLM diagnosis &nbsp;<code>Python</code> <code>Gemini 2.5 Flash</code></summary>

<br>

Pairs a decision-tree classifier with Gemini 2.5 Flash. The model predicts the fault, and the LLM turns that prediction into a plain-language diagnosis and a recommended fix. A small example of using an LLM for what it does well (explanation) while a deterministic model handles classification.

→ **[View repository](https://github.com/sanderskeaned/Computer-Fault-Detection-App)**

</details>

<details>
<summary><b>📊 Credit Risk Classification</b>: interpretable risk tiering, ~96% accuracy &nbsp;<code>Python</code> <code>scikit-learn</code></summary>

<br>

A C4.5-style decision tree over a 2,000-record financial dataset, sorting applicants into three risk tiers at about 96% test accuracy.

Chosen on purpose over black-box models: in credit scoring the *reason* for a refusal matters as much as the refusal, and every classification here traces back to a readable rule path.

→ **[View repository](https://github.com/sanderskeaned/credit_risk_app)**

</details>

**Also built:** [HMIF U-Mobile](https://github.com/sanderskeaned/HMIF-U-Mobile), an Android app for UKRIDA's Informatics Student Association (Kotlin), and a production website for a CCTV company (Laravel).

---

## Stack

<table>
<tr>
<td><b>AI&nbsp;&&nbsp;ML</b></td>
<td><img src="https://skillicons.dev/icons?i=py,pytorch,sklearn" alt="Python, PyTorch, scikit-learn"></td>
</tr>
<tr>
<td><b>Languages</b></td>
<td><img src="https://skillicons.dev/icons?i=ts,py,php" alt="TypeScript, Python, PHP"></td>
</tr>
<tr>
<td><b>Web</b></td>
<td><img src="https://skillicons.dev/icons?i=nextjs,react,fastapi,laravel" alt="Next.js, React, FastAPI, Laravel"></td>
</tr>
<tr>
<td><b>Data</b></td>
<td><img src="https://skillicons.dev/icons?i=postgres,mysql" alt="PostgreSQL, MySQL"></td>
</tr>
<tr>
<td><b>Tools</b></td>
<td><img src="https://skillicons.dev/icons?i=git,github,linux,vercel" alt="Git, GitHub, Linux, Vercel"></td>
</tr>
</table>

**Also:** SQL · Oracle PL/SQL · tRPC · Drizzle ORM · ONNX Runtime · Grad-CAM · Gemini API · Anthropic Claude API · Claude Code (sub-agents, MCP, hooks, skills) · spec-driven development · prompt engineering · Alibaba Cloud (Certified Associate)

---

## Teaching

Teaching assistant at UKRIDA every semester since February 2025.

| Semester | Courses |
| --- | --- |
| Aug 2026 – now | Computer Vision and Image Processing (undergraduate) · Machine Learning Fundamentals and AI Research Methodology (Master of Artificial Intelligence) |
| Feb – Jun 2026 | Advanced Database Programming (PL/SQL): teaching, tutoring, grading assignments and exams |
| Aug – Dec 2025 | Object-Oriented Programming Concepts, taught through game projects presented at a campus game showcase |
| Feb – Jun 2025 | Database Programming · Data Communication |

---

## Research

- **Undergraduate thesis** *(completed, defense January 2027)*: Comparison of Classification Algorithms for Breast Cancer Molecular Subtypes on RNA-seq Data. SVM, Random Forest, KNN and MLP across four count transformations, with and without SMOTE (32 configurations), on 800 TCGA-BRCA patients with repeated nested cross-validation. Best macro-F1 0.918.
- *Computational Score-Equivalence Validation of a Digital Psychological Assessment Scoring Engine*: manuscript prepared for **JTIIK (SINTA 2)**
- *Pneumonia Detection using X-Ray Images with CNN and SVM*: co-author, International Conference on Sustainable Technology and Healthcare Engineering, **2024** · [IEEE Xplore](https://ieeexplore.ieee.org/document/11300234)
- *Pengaruh Pre-Test dan Post-Test pada Inklusivitas Ekstrakurikuler Python bagi Siswa/i Peserta*: co-author, Jurnal Atma Inovasia 5(2), **2025** · [DOI](https://doi.org/10.24002/jai.v5i2.10250)

<sub>Both published papers list my name as "Sanders Keane Dylan Daniyola".</sub>

---

<div align="center">

Open to **software engineering, AI/ML and data internships or entry-level roles**. Jakarta-based, available hybrid, on-site or remote.

<br>

![](https://github-readme-stats.shion.dev/api?username=sanderskeaned&theme=dark&hide_border=false&include_all_commits=true&count_private=false)<br/>

![](https://streak-stats.demolab.com/?user=sanderskeaned&theme=dark&hide_border=false)<br/>

![](https://github-readme-stats.shion.dev/api/top-langs/?username=sanderskeaned&theme=dark&hide_border=false&include_all_commits=true&count_private=false&layout=compact)

</div>
