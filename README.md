<div align="center">

# Parth Agrawal

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=74D0C0&center=true&vCenter=true&width=640&lines=Backend+and+AI%2FML+engineer;B.Tech+ICT+at+Dhirubhai+Ambani+University;Looking+for+a+Summer+2027+internship;650%2B+competitive+programming+problems+solved)](https://parthagrawal-07-github-io.vercel.app/)

[![Portfolio](https://img.shields.io/badge/Portfolio-74D0C0?style=for-the-badge&logo=vercel&logoColor=black)](https://parthagrawal-07-github-io.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/parth-agrawal-368869325/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:parthagrawal2904@gmail.com)
[![Codeforces](https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white)](https://codeforces.com/profile/sortshort)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/sortshort/)
[![CodeChef](https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white)](https://www.codechef.com/users/sortshort)

</div>

---

### About

I'm a B.Tech student in Information and Communication Technology at **Dhirubhai Ambani University** (formerly DA-IICT), Gandhinagar, class of 2028. I mostly work on backends: APIs, database design, and the retrieval side of LLM apps. Off the clock I do competitive programming and quant research on WorldQuant BRAIN.

**Right now:** looking for a Summer 2027 internship in backend or AI/ML engineering. Résumé and contact details are on my [portfolio](https://parthagrawal-07-github-io.vercel.app/).

---

### 🚀 Projects

<table>
<tr>
<td width="50%" valign="top">

**[AURA](https://aura-dau-web.vercel.app)** · team project, backend<br>
Campus assistant for DAU that answers from the university's own documents and cites them. I built the 12-role access control (Google sign-in, FastAPI JWT, retrieval filtered by role), the legacy ERP connector, and led a security audit.<br>
<sub>FastAPI · LangGraph · Pinecone · PostgreSQL · Redis · Next.js</sub><br>
<sub>[Live](https://aura-dau-web.vercel.app) · [Code v2](https://github.com/AURA-Cloud-Web/AURA) · [Code v1](https://github.com/Aura-DAU/aura)</sub>

</td>
<td width="50%" valign="top">

**[CohereSpace](https://github.com/ParthAgrawal-07/AI-Requirements-Conflict-Detector)** · team of ten, backend lead<br>
Shared workspace for software requirements that checks every change for conflicts, duplicates and gaps. 0.89 recall on our benchmark; 4,790 backend tests at 99% statement coverage.<br>
<sub>FastAPI · Celery · PostgreSQL + pgvector · Redis · React · TypeScript</sub><br>
<sub>[Live demo](https://rcd-demo.indiasouthcentral.cloudapp.azure.com/) · [Code](https://github.com/ParthAgrawal-07/AI-Requirements-Conflict-Detector)</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[IncidentPilot](https://github.com/ParthAgrawal-07/incidentpilot)** · agentic AI, incident response<br>
Parallel log, metric and code agents, an evidence critic, resumable DAG scheduling and a human-approved fix sandbox. 94.5% top-1 root-cause accuracy in a 79-scenario offline benchmark (simulated telemetry and synthetic claims, not live LLM accuracy).<br>
<sub>Python · FastAPI · PostgreSQL + pgvector · Redis · MCP · Prometheus · Loki · Docker</sub><br>
<sub>[Code](https://github.com/ParthAgrawal-07/incidentpilot) · [Results](https://github.com/ParthAgrawal-07/incidentpilot#results)</sub>

</td>
<td width="50%" valign="top">

**[FraudLens](https://github.com/ParthAgrawal-07/fraudlens)** · end-to-end ML engineering<br>
Payment-fraud scoring with point-in-time features, a distilled INT8 ONNX student, Redis serving, analyst cases and drift monitoring. On the IEEE-CIS validation split, the served model achieved PR-AUC 0.532, 46.8% recall at 1% FPR and 1.25 ms median CPU model inference (not API latency).<br>
<sub>Python · Polars · LightGBM · PyTorch · ONNX Runtime · FastAPI · Redis</sub><br>
<sub>[Code](https://github.com/ParthAgrawal-07/fraudlens) · [Live demo (API key for scoring)](https://fraudlens-api-qbh2.onrender.com) · [Results](https://github.com/ParthAgrawal-07/fraudlens#results)</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Fault-Tolerant File Distribution** · C, Linux<br>
TCP file service where the server injects connection failures and the client recovers, even from its own crash, without re-sending a byte. Per-core epoll and sendfile() cut server CPU per GB by 2.4 to 2.9 times.<br>
<sub>C · TCP sockets · epoll · ASan/UBSan · GitHub Actions</sub><br>
<sub>🔒 Private repo (group coursework). Happy to walk through it.</sub>

</td>
<td width="50%" valign="top">

**[FinFolio](https://github.com/ParthAgrawal-07/Finfolio_Financial_Management_System)** · full stack<br>
Wealth management platform with a 22-table PostgreSQL schema, an append-only cash ledger and overdraft checks that hold under concurrent withdrawals. 80 integration tests and a 5-job CI pipeline.<br>
<sub>TypeScript · Express · FastAPI · PostgreSQL · Redis · React · Docker</sub><br>
<sub>[Code](https://github.com/ParthAgrawal-07/Finfolio_Financial_Management_System)</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**CivicVote** · being rebuilt<br>
Online voting for student elections: one vote per person enforced in the database, and ballots that never store who voted.<br>
<sub>Node.js · Express · Prisma · PostgreSQL · React</sub><br>
<sub>🔒 Private while the rebuild is in progress.</sub>

</td>
<td width="50%" valign="top">

**[Career Path Pro](https://huggingface.co/spaces/Parth2904/career-path-pro)** · ML, live<br>
Estimates a student's chance of campus placement and suggests the smallest changes that would reach the decision line. Logistic regression, picked from 12 algorithms (test PR-AUC 0.823), running in the browser.<br>
<sub>Python · scikit-learn · pandas · JavaScript</sub><br>
<sub>[Live demo](https://huggingface.co/spaces/Parth2904/career-path-pro) · 🔒 code private for now</sub>

</td>
</tr>
</table>

**Smaller things:** [Remote Code Runner](https://github.com/ParthAgrawal-07/RemoteCodeRunner) (C, sandboxed remote execution over TCP) · [CareerPilot AI](https://github.com/ParthAgrawal-07/CareerPilot-AI) (stream guidance chat for students) · [Astram](https://github.com/ParthAgrawal-07/Astram_Final) (cross-college TypeScript build)

---

### 🏆 Competitive Programming

| Platform | Handle | Rating |
|---|---|---|
| Codeforces | [sortshort](https://codeforces.com/profile/sortshort) | **Pupil** · peak 1247 |
| CodeChef | [sortshort](https://www.codechef.com/users/sortshort) | **3★** · peak 1630 |
| LeetCode | [sortshort](https://leetcode.com/u/sortshort/) | peak 1728 |

**650+** problems solved across the three. Also **WorldQuant BRAIN** Gold level (rank 1 at DA-IICT, top 5% globally, 15+ alphas submitted) and **Flipkart Gridlock Hackathon 2.0** Phase 2.

---

### 🛠️ Tech Stack

<table>
<tr><td><b>Languages</b></td><td><img src="https://skillicons.dev/icons?i=c,cpp,python,ts,js&perline=10" height="36" alt="C, C++, Python, TypeScript, JavaScript"></td></tr>
<tr><td><b>Backend and data</b></td><td><img src="https://skillicons.dev/icons?i=fastapi,express,nodejs,postgres,redis,sqlite&perline=10" height="36" alt="FastAPI, Express, Node.js, PostgreSQL, Redis, SQLite"></td></tr>
<tr><td><b>AI and ML</b></td><td><img src="https://skillicons.dev/icons?i=sklearn&perline=10" height="36" alt="scikit-learn"> &nbsp;RAG pipelines · LangGraph · Pinecone · pandas · NumPy</td></tr>
<tr><td><b>Frontend</b></td><td><img src="https://skillicons.dev/icons?i=react,nextjs,tailwind&perline=10" height="36" alt="React, Next.js, Tailwind CSS"></td></tr>
<tr><td><b>Tools</b></td><td><img src="https://skillicons.dev/icons?i=git,githubactions,docker,linux,matlab&perline=10" height="36" alt="Git, GitHub Actions, Docker, Linux, MATLAB"></td></tr>
</table>

---

### 📊 GitHub Activity

<p align="center">
<img src="https://ghchart.rshah.org/74d0c0/ParthAgrawal-07" width="100%" alt="Contribution calendar for the past year">
</p>

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=ParthAgrawal-07&show_icons=true&count_private=true&hide=stars&show=prs_merged&theme=transparent&hide_border=true&title_color=74d0c0&icon_color=e3a857&text_color=93a19d" alt="Commits, pull requests and issues">
<img height="170" src="https://streak-stats.demolab.com?user=ParthAgrawal-07&theme=transparent&hide_border=true&ring=74D0C0&fire=E3A857&currStreakLabel=74D0C0&sideNums=74D0C0&sideLabels=93A19D&dates=93A19D&stroke=93A19D33" alt="Contribution streak">
</p>

<p align="center">
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ParthAgrawal-07&layout=compact&theme=transparent&hide_border=true&title_color=74d0c0&text_color=93a19d" alt="Most used languages">
</p>
