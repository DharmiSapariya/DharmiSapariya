<img src="./assets/hero.svg" width="100%" alt="Dharmi Sapariya. I build software across the whole stack and read about markets for fun. Looking for internships." />

[LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) · [Project map](#project-map) · [Building now](#building-now) · [Things I’ve made](#things-ive-made) · [Credentials](#the-paperwork) · [Tools](#tools) · [Night sky](#my-repos-as-a-night-sky)

I’m a B.Tech student in computer science at VIT-AP University, specializing in AI and machine learning. I’m happiest when a project goes all the way through: the screen someone clicks, the API behind it, and the data underneath. Outside of code I read about finance, mostly markets, quantitative research and how risk gets measured.

I’m applying for internships right now. If something below looks like your kind of problem, [LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) is the quickest way to reach me.

<a name="project-map"></a>

<p align="center"><sub>Choose a tile to open its repository.</sub></p>

<p align="center"><a href="https://github.com/DharmiSapariya/Legal_Guard-features"><img src="./assets/compact-spiral/legal-guard.svg" width="18%" alt="Legal Guard repository" /></a><a href="https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification"><img src="./assets/compact-spiral/mongodb-ai-agent-platform.svg" width="10%" alt="MongoDB AI Agent Platform repository" /></a><a href="https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026"><img src="./assets/compact-spiral/amazon-ml-challenge.svg" width="32%" alt="Amazon ML Challenge repository" /></a><br><a href="https://github.com/DharmiSapariya/BorderEye"><img src="./assets/compact-spiral/border-eye.svg" width="19%" alt="Border Eye repository" /></a><a href="https://github.com/DharmiSapariya/WalletWise"><img src="./assets/compact-spiral/walletwise.svg" width="10%" alt="WalletWise repository" /></a><a href="https://github.com/DharmiSapariya/NextSkill"><img src="./assets/compact-spiral/nextskill.svg" width="8%" alt="NextSkill repository" /></a><a href="https://github.com/DharmiSapariya/Kavach"><img src="./assets/compact-spiral/kavach.svg" width="23%" alt="Kavach repository" /></a><br><a href="https://github.com/DharmiSapariya/NeuraVapor"><img src="./assets/compact-spiral/neuravapor.svg" width="23%" alt="NeuraVapor repository" /></a><a href="https://github.com/DharmiSapariya/ResourceRX"><img src="./assets/compact-spiral/resourcerx.svg" width="9%" alt="ResourceRX repository" /></a><a href="https://github.com/DharmiSapariya/SafeBite"><img src="./assets/compact-spiral/safebite.svg" width="28%" alt="SafeBite repository" /></a></p>

[NextSkill](#project-nextskill) · [WalletWise](#project-walletwise) · [MongoDB AI Agent Platform](#project-mongodb-ai-agent-platform) · [Amazon ML Challenge](#project-amazon-ml-challenge) · [Kavach](#project-kavach) · [SafeBite](#project-safebite) · [ResourceRX](#project-resourcerx) · [NeuraVapor](#project-neuravapor) · [Border Eye](#project-border-eye) · [Legal Guard](#project-legal-guard)

<a name="building-now"></a>
<img src="./assets/b-now.svg" width="100%" alt="Building now" />

<a name="project-nextskill"></a>

### [NextSkill](https://github.com/DharmiSapariya/NextSkill)

A career intelligence platform, still in development. The idea is simple: job postings already say what employers want, so read enough of them and you can tell someone which skills they’re missing and what to learn next.

**How it works.** An ingestion pipeline pulls postings from Adzuna and RemoteOK. A skill taxonomy and NLP extraction turn each description into structured skills. On top of that sit skill-gap reports, résumé analysis, job matching, salary estimates, and graphs of roles and skills. The stack is React, FastAPI, PostgreSQL and Redis, plus a Streamlit dashboard for poking at the data.

<p align="center"><a href="https://github.com/DharmiSapariya/NextSkill"><img src="./assets/nextskill-landing.webp" width="100%" alt="NextSkill, landing page, local build" /></a></p>

<details>
<summary><strong>Walk through the product</strong></summary>

I ran the React app against its FastAPI backend and a local PostgreSQL database. The screens use **seeded demo data**, so the listings, employers and demand percentages are illustrative.

**Skill-gap report.** Pick a target role, enter your current skills, run the report. In this example it compares Python against software engineering postings and ranks the missing skills by how often they appear, with example postings for each.

<p align="center"><a href="https://github.com/DharmiSapariya/NextSkill"><img src="./assets/nextskill-report-results.webp" width="100%" alt="Skill-gap report, seeded demo data" /></a></p>

**Jobs browser.** The postings behind the analysis. Filter by role, location or seniority and open a listing to see the details.

<p align="center"><a href="https://github.com/DharmiSapariya/NextSkill"><img src="./assets/nextskill-jobs.webp" width="100%" alt="Jobs browser, seeded demo data" /></a></p>

</details>

<a name="things-ive-made"></a>
<img src="./assets/b-work.svg" width="100%" alt="Things I’ve made" />

<a name="project-walletwise"></a>

### [WalletWise](https://github.com/DharmiSapariya/WalletWise)

A personal finance app that I’m still building: spending, budgets, savings goals, and an AI coach that has read your numbers.

**How it works.** A seven-page React app talks to an Express API backed by PostgreSQL. The coach is powered by Claude and answers using your own transactions rather than generic advice. The screenshot is the dashboard on a demo account.

<p align="center"><a href="https://github.com/DharmiSapariya/WalletWise"><img src="./assets/shots/walletwise-dashboard.jpg" width="100%" alt="WalletWise, dashboard, demo account" /></a></p>

<a name="project-mongodb-ai-agent-platform"></a>

### [MongoDB AI Agent Platform](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification)

Ask a MongoDB question, see which sources the answer came from, then replay exactly what the agent did.

**How it works.** A question first goes through a FastAPI layer that checks the request budget and account. The primary agent then retrieves evidence and answers, and every step of the run is saved as an event. Execution Replay steps back through those events, and a separate Mentor agent explains a recorded trace. The screen below is Replay stepping through a saved run of six events. It runs on scripted fixtures, and live retrieval evaluation is still pending.

<p align="center"><a href="https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification"><img src="./assets/shots/mongodb-execution-replay.webp" width="100%" alt="MongoDB AI Agents, execution replay, scripted fixtures" /></a></p>

<a name="project-amazon-ml-challenge"></a>

### [Amazon ML Challenge](https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026)

Matching business records that describe the same place across noisy datasets. My part of the team’s work was normalization, candidate generation and the analysis of missed matches.

**How it works.** Matching is split in two, because retrieval sets the ceiling on recall and the matcher decides precision. Records are normalized, blocked on eight key types, and ranked into their top 17 candidate pairs. Each pair gets 20 name, address and structure features, LightGBM scores the chance of a match, and a threshold of 0.8 decides. On the test set that scored 29,434,096 candidate pairs and found at least one match for 1,558,568 of 1,732,544 first-set entities, which is 90.0%.

<p align="center"><a href="https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026"><img src="./assets/amazon-pipeline.svg" width="100%" alt="Matching records in two stages: normalize, blocking, top 17 candidate pairs, 20 features, LightGBM scoring, and a 0.8 threshold. Stage A finds candidates and sets the recall ceiling. Stage B decides and sets precision. 29,434,096 candidate pairs were scored and 90.0 percent of first-set entities found at least one match." /></a></p>

<a name="project-kavach"></a>

### [Kavach](https://github.com/DharmiSapariya/Kavach)

Free deepfake detection aimed at women in India, in active development. A four-signal pipeline gives an image or video a confidence score from 0 to 100, and the tool then helps with what comes next: a WhatsApp bot for quick verdicts, a draft FIR, and pre-written takedown reports for the platform.

<p align="center"><a href="https://github.com/DharmiSapariya/Kavach"><img src="./assets/shots/kavach.png" width="100%" alt="Kavach, image scanner" /></a></p>

<a name="project-safebite"></a>

### [SafeBite](https://github.com/DharmiSapariya/SafeBite)

A deep-learning course project, in development. It reads a food label and answers safe, flagged or unclear, and says unclear whenever it can’t read the label well. If something is off-limits, it suggests swaps that match the texture, flavour and mouth-feel of what you wanted, while filtering out allergens in your profile.

<p align="center"><a href="https://github.com/DharmiSapariya/SafeBite"><img src="./assets/shots/safebite.webp" width="100%" alt="SafeBite, food label scanner home page" /></a></p>

<a name="project-resourcerx"></a>

### [ResourceRX](https://github.com/DharmiSapariya/ResourceRX)

Hospitals have expensive equipment sitting idle while clinics can’t afford their own, so this is a sharing marketplace between them, built with Jasmine. It has four role-based portals, and the AI assistant runs locally through Ollama for local inference.

<p align="center"><a href="https://github.com/DharmiSapariya/ResourceRX"><img src="./assets/shots/resourcerx.webp" width="100%" alt="ResourceRX, equipment catalogue" /></a></p>

<a name="project-neuravapor"></a>

### [NeuraVapor](https://github.com/DharmiSapariya/NeuraVapor)

A capstone prototype that treats data-center waste heat as a resource. Membrane distillation turns that heat into distilled water inside a sealed, recirculating loop. An acoustic sensor drives a noise-adaptive control loop, and the sensor data feeds a live 3D digital twin in the browser. The whole rig costs roughly INR 6,000 to 7,000.

<p align="center"><a href="https://github.com/DharmiSapariya/NeuraVapor/blob/main/assets/working-principle.svg"><img src="./assets/neuravapor.svg" width="650" alt="NeuraVapor, working principle" /></a></p>

<a name="project-border-eye"></a>

### [Border Eye](https://github.com/DharmiSapariya/BorderEye)

A coursework prototype on an Arduino Uno. Dual ultrasonic, metal, gas and temperature sensors on a four-wheel chassis feed a small LCD, and alerts go out over Bluetooth.

<p align="center"><a href="https://github.com/DharmiSapariya/BorderEye/blob/main/assets/border-eye-hardware.jpg"><img src="./assets/borderEye.svg" width="360" alt="Border Eye, the assembled prototype" /></a></p>

<a name="project-legal-guard"></a>

### [Legal Guard](https://github.com/DharmiSapariya/Legal_Guard-features)

Backend modules for scheduling and case intake in legal services: meetings, transcripts, grievance intake and public-interest litigation groups.

<p align="center"><a href="https://github.com/DharmiSapariya/Legal_Guard-features"><img src="./assets/legalguard.svg" width="420" alt="Legal Guard, modules, a sketch" /></a></p>

<a name="the-paperwork"></a>
<img src="./assets/b-cred.svg" width="100%" alt="Credentials" />

### Badges

<p align="center"><a href="https://academy.claude.com/verify/9f30af417c71a4dcd4aff5f9f1cefd39"><img src="./assets/credentials/claude-badge.svg" width="50%" alt="Claude Academy MCP badge" /></a><a href="https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification/blob/main/certification/aws-saa-c03-certificate.pdf"><img src="./assets/credentials/aws-badge.svg" width="50%" alt="AWS Solutions Architect badge" /></a><br><a href="./assets/credentials/oracle.png"><img src="./assets/credentials/oracle-badge.svg" width="50%" alt="Oracle Generative AI badge" /></a><a href="https://www.credly.com/badges/9b5d068b-0566-479f-812b-93b06d01041b"><img src="./assets/credentials/mongodb-badge.svg" width="50%" alt="MongoDB AI Agents badge" /></a></p>

### Certificates

<p align="center"><a href="https://github.com/DharmiSapariya/claude-academy-mcp/blob/main/assets/badge.pdf"><img src="./assets/credentials/claude-document.svg" width="50%" alt="Claude Academy MCP completion record" /></a><a href="https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification/blob/main/certification/aws-saa-c03-certificate.pdf"><img src="./assets/credentials/aws-document.svg" width="50%" alt="AWS Solutions Architect certificate" /></a><br><a href="./assets/credentials/oracle.png"><img src="./assets/credentials/oracle-document.svg" width="50%" alt="Oracle Generative AI certificate" /></a><a href="https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification/blob/main/assets/certification/mongodb-ai-agents-certificate.pdf"><img src="./assets/credentials/mongodb-document.svg" width="50%" alt="MongoDB AI Agents certificate" /></a><br><a href="https://github.com/DharmiSapariya/jpmc_quant_research_certification/blob/main/docs/JPMorgan_Chase_certificate.pdf"><img src="./assets/credentials/jpmorgan-document.svg" width="50%" alt="JPMorgan Chase Quantitative Research certificate" /></a><a href="./assets/credentials/kaggle.png"><img src="./assets/credentials/kaggle-document.svg" width="50%" alt="Kaggle Intro to Machine Learning certificate" /></a></p>

<a name="tools"></a>

<p align="center"><img src="./assets/b-tools.svg" width="100%" alt="The elements" /></p>

<p align="center"><img src="./assets/elements.svg" width="100%" alt="A periodic table of the tools I use, 45 elements in eight groups: languages, frontend, backend, machine learning and AI, data, cloud and workflow, hardware and editors." /></p>

<details>
<summary>Read the full tool list</summary>


**Languages.** Python, JavaScript, TypeScript, Java, C++, HTML, CSS, SQL.  
**Frontend.** React, Tailwind CSS, Vite, Figma, Streamlit, Three.js.  
**Backend.** FastAPI, Flask, Node.js, Express.  
**ML and AI.** PyTorch, OpenCV, scikit-learn, pandas, NumPy, LightGBM, spaCy, RapidFuzz, LangChain, LangGraph, Transformers, MediaPipe.  
**Data.** PostgreSQL, MongoDB, MongoDB Atlas, Redis.  
**Cloud and workflow.** AWS, Oracle Cloud Infrastructure, Docker, Git, GitHub, GitHub Actions.  
**Hardware.** Raspberry Pi, Arduino.  
**Editors.** VS Code, PyCharm, IntelliJ IDEA.

</details>

<a name="my-repos-as-a-night-sky"></a>
<img src="./assets/b-sky.svg" width="100%" alt="My repositories as a night sky" />

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./constellation/still.svg">
  <img src="./constellation/dark.svg" width="100%" alt="Dharmi Sapariya’s public repositories as stars grouped by programming language">
</picture>

This is drawn by [git-constellation](https://github.com/DharmiSapariya/git-constellation), a tool I wrote in Rust. Repositories become stars, languages form constellations, and dated public commits shape the Milky Way.

[Constellation refresh history](https://github.com/DharmiSapariya/DharmiSapariya/actions/workflows/constellation.yml)


[Back to the project map ↑](#project-map)
