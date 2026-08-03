<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Sanders Keane Dylan — agentic systems and applied machine learning" src="./assets/header-light.svg" width="100%">
</picture>

<br>

<div align="center">
  <a href="mailto:sanderskeanedylan@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/sanderskeaned"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Open_to-AI_%2F_Agentic_Engineering_Roles-2563EB?style=for-the-badge" alt="Open to AI / Agentic Engineering roles">
</div>

<br>

Final-year Computer Science student in Jakarta building **agentic systems** — multi-agent orchestration, LLM applications on the Anthropic Claude and Gemini APIs, and applied ML that reaches production rather than stopping at a notebook.

Published ML co-author · AI research assistant on a nationally funded (Dikti) study · Database teaching assistant · GPA 3.95/4.00

---

## Currently

- **Building** a multi-agent spec-driven planning framework — seven specialist sub-agents, five-phase pipeline, on-disk memory
- **Researching** supply-chain agility with a hybrid SEM + Random Forest pipeline, as a research assistant on a Dikti national grant
- **Writing** an undergraduate thesis benchmarking ML models for breast cancer subtype classification on TCGA-BRCA RNA-seq

---

## Selected work

<details open>
<summary><b>🫁 Krida LungVision</b> — chest X-ray multi-pathology classifier, deployed &nbsp;<code>DenseNet121</code> <code>ONNX</code> <code>FastAPI</code> <code>Next.js</code></summary>

<br>

DenseNet121 fine-tuned on NIH ChestX-ray14 — ~112k images, 13 pathologies — exported to ONNX Runtime for **sub-50 ms inference** behind a FastAPI backend, with a Next.js clinical dashboard.

**The constraint that shaped it:** the model never decides alone. Per-pathology Grad-CAM explainability feeds a radiologist human-in-the-loop triage workflow (Critical / Moderate / Routine), because in a clinical setting an unreviewed prediction is a liability, not a feature.

| | |
| --- | --- |
| Inference | < 50 ms via ONNX Runtime |
| Dataset | NIH ChestX-ray14, ~112k images |
| Classes | 13 pathologies |
| Explainability | Per-pathology Grad-CAM |

→ **[krida-lungvision](https://github.com/sanderskeaned/krida-lungvision)**
</details>

<details>
<summary><b>🧠 SKD Plan</b> — multi-agent spec-driven planning framework &nbsp;<code>Claude Code</code> <code>MCP</code> <code>Memory architecture</code></summary>

<br>

Orchestrates **seven specialist sub-agents** across a five-phase pipeline — Discovery → Requirements → System Design → UI/UX → Task Breakdown — emitting versioned, build-ready specification bundles.

**The interesting problem was memory and handoff.** An on-disk architecture separates semantic, working, episodic and decision memory, with a retrieve-before-reason protocol and a formal spec contract between stages, so each agent's output is *verifiable* rather than merely plausible. Tiered autonomy modes control how much the pipeline decides on its own.

> 🔒 Private while the architecture stabilises — happy to walk through the design and code on request.

</details>

<details>
<summary><b>🧪 Center for Health Psychology</b> — digital assessment platform &nbsp;<code>Next.js</code> <code>tRPC</code> <code>PostgreSQL</code> <code>RBAC</code></summary>

<br>

Assessment platform administering four validated psychological instruments — PSS-10, GPIUS-2, SRS, SRQ-29 — through a deterministic scoring engine.

Type-safe tRPC APIs over a relational PostgreSQL schema (Drizzle ORM), with granular role-based access control across four roles. The scoring engine is currently under computational score-equivalence validation for a **SINTA-2 journal paper**.

→ **[center-for-health-psychology](https://github.com/sanderskeaned/center-for-health-psychology)**

</details>

<details>
<summary><b>📊 Credit Risk Classification</b> — interpretable risk tiering, ~96% accuracy &nbsp;<code>Python</code> <code>scikit-learn</code></summary>

<br>

A C4.5-style decision tree over a 2,000-record financial dataset, sorting applicants into three risk tiers at ~96% test accuracy.

Chosen deliberately over higher-accuracy black boxes: in credit scoring the *reason* for a refusal matters as much as the refusal, and every classification here traces to a readable rule path.

→ **[View repository](https://github.com/sanderskeaned/credit_risk_app)**

</details>

<details>
<summary><b>⚙️ Computer Fault Detection</b> — ML classifier + LLM diagnosis &nbsp;<code>Python</code> <code>Gemini 2.5 Flash</code></summary>

<br>

Pairs a decision-tree classifier with Gemini 2.5 Flash: the model predicts the fault, the LLM turns that prediction into a natural-language diagnosis and a recommended fix. A small, clean example of using an LLM for the part it is actually good at — explanation — while a deterministic model handles classification.

→ **[View repository](https://github.com/sanderskeaned/Computer-Fault-Detection-App)**

</details>

---

## Stack

<table>
<tr>
<td><b>AI&nbsp;&&nbsp;ML</b></td>
<td><img src="https://skillicons.dev/icons?i=tensorflow,sklearn,opencv,py" alt="TensorFlow, scikit-learn, OpenCV, Python"></td>
</tr>
<tr>
<td><b>Languages</b></td>
<td><img src="https://skillicons.dev/icons?i=py,ts,js,kotlin,java,cpp,cs,php" alt="Python, TypeScript, JavaScript, Kotlin, Java, C++, C#, PHP"></td>
</tr>
<tr>
<td><b>Web</b></td>
<td><img src="https://skillicons.dev/icons?i=nextjs,react,nodejs,fastapi,flask,laravel,tailwind" alt="Next.js, React, Node.js, FastAPI, Flask, Laravel, Tailwind"></td>
</tr>
<tr>
<td><b>Data</b></td>
<td><img src="https://skillicons.dev/icons?i=postgres,mysql,supabase,firebase" alt="PostgreSQL, MySQL, Supabase, Firebase"></td>
</tr>
<tr>
<td><b>Infra</b></td>
<td><img src="https://skillicons.dev/icons?i=docker,git,linux,vercel,figma" alt="Docker, Git, Linux, Vercel, Figma"></td>
</tr>
</table>

**Also:** Anthropic Claude API · Claude Code (sub-agents, MCP, hooks, skills) · Gemini · RAG · prompt engineering · human-in-the-loop design · Explainable AI (Grad-CAM) · ONNX Runtime · Oracle PL/SQL · Drizzle ORM · tRPC · Alibaba Cloud (Certified Associate)

---

## Research

- **Undergraduate thesis** *(in progress)* — Comparative analysis of ML models for breast cancer subtype classification on TCGA-BRCA RNA-seq with PAM50 labels: VST normalisation, two-stage feature selection (DESeq2 + RFE within cross-validation), SMOTE; evaluated by macro-F1 and AUC-ROC.
- *Computational Score-Equivalence Validation of a Digital Psychological Assessment Scoring Engine* — in preparation, **JTIIK (SINTA 2)**
- *Pneumonia Detection using X-Ray Images with CNN and SVM* — co-author, International Conference on Sustainable Technology and Healthcare Engineering, **2024**
- *Pengaruh Pre-Test dan Post-Test Pada Inklusivitas Ekstrakurikuler Python bagi Siswa-Siswi SMA di Jakarta* — co-author, Jurnal Atma Inovasia, **2024**

---

<div align="center">

Open to **AI / agentic engineering internships and entry-level roles** — Jakarta-based, available hybrid, on-site or remote.

<br>

![](https://github-readme-stats.shion.dev/api?username=sanderskeaned&theme=dark&hide_border=false&include_all_commits=true&count_private=false)<br/>

![](https://streak-stats.demolab.com/?user=sanderskeaned&theme=dark&hide_border=false)<br/>

![](https://github-readme-stats.shion.dev/api/top-langs/?username=sanderskeaned&theme=dark&hide_border=false&include_all_commits=true&count_private=false&layout=compact)

</div>
