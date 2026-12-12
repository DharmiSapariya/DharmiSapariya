<img src="./assets/hero.svg" width="100%" alt="Dharmi Sapariya. I build software across the whole stack and read about markets for fun. Looking for internships." />

[LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) · [Project map](#project-map) · [Building now](#building-now) · [Things I’ve made](#things-ive-made) · [Credentials](#the-paperwork) · [Tools](#tools) · [Night sky](#my-repos-as-a-night-sky)

I’m a B.Tech student in computer science at VIT-AP University, specializing in AI and machine learning. I’m happiest when a project goes all the way through: the screen someone clicks, the API behind it, and the data underneath. Outside of code I read about finance, mostly markets, quantitative research and how risk gets measured.

I’m applying for internships right now. If something below looks like your kind of problem, [LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) is the quickest way to reach me.

<a name="project-map"></a>

**Project map** · Select a tile to open its repository, or use the links below for project notes.

<p align="center"><a href="https://github.com/DharmiSapariya/Legal_Guard-features"><img src="./assets/project-map/legal-guard.svg" width="33%" alt="Legal Guard repository" /></a><a href="https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification"><img src="./assets/project-map/mongodb-ai-agent-platform.svg" width="34%" alt="MongoDB AI Agent Platform repository" /></a><a href="https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026"><img src="./assets/project-map/amazon-ml-challenge.svg" width="33%" alt="Amazon ML Challenge repository" /></a><br><a href="https://github.com/DharmiSapariya/BorderEye"><img src="./assets/project-map/border-eye.svg" width="25%" alt="Border Eye repository" /></a><a href="https://github.com/DharmiSapariya/WalletWise"><img src="./assets/project-map/walletwise.svg" width="25%" alt="WalletWise repository" /></a><a href="https://github.com/DharmiSapariya/NextSkill"><img src="./assets/project-map/nextskill.svg" width="25%" alt="NextSkill repository" /></a><a href="https://github.com/DharmiSapariya/Kavach"><img src="./assets/project-map/kavach.svg" width="25%" alt="Kavach repository" /></a><br><a href="https://github.com/DharmiSapariya/NeuraVapor"><img src="./assets/project-map/neuravapor.svg" width="33%" alt="NeuraVapor repository" /></a><a href="https://github.com/DharmiSapariya/ResourceRX"><img src="./assets/project-map/resourcerx.svg" width="34%" alt="ResourceRX repository" /></a><a href="https://github.com/DharmiSapariya/SafeBite"><img src="./assets/project-map/safebite.svg" width="33%" alt="SafeBite repository" /></a></p>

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

Six things I finished in 2026. They’re pinned up in no strict order, with the newest badge in the top left. Every one has a way to check it, and the links are under each write-up below.

<img src="./assets/pinboard.svg" width="100%" alt="A pinboard of six credentials: Claude Academy Introduction to Model Context Protocol, AWS Solutions Architect Associate, OCI Generative AI Professional, MongoDB AI Agents skill badge, a JPMorgan Chase quantitative research simulation, and Kaggle Intro to Machine Learning." />

And here is the same year in the order it happened.

<img src="./assets/timeline.svg" width="100%" alt="Timeline: Kaggle in February, the JPMorgan simulation and OCI in July, AWS and MongoDB in November, Claude Academy on December 8." />

### Introduction to Model Context Protocol, Claude Academy

*Issued December 8, 2026.* [Verify this badge](https://academy.claude.com/verify/9f30af417c71a4dcd4aff5f9f1cefd39)

<img src="./assets/badges/claude-academy-mcp-badge.png" height="200" align="right" alt="Claude Academy course completion badge for Introduction to Model Context Protocol, presented to Dharmi Sapariya" />

Model Context Protocol, or MCP, is an open protocol for connecting AI applications to outside tools and data. Instead of writing custom glue every time a model needs a database, a file system or a service, you put an MCP server in front of it and any MCP client can use it.

Claude Academy lists the course as ten lessons and a quiz, about an hour of work. It builds MCP servers and clients in Python and is organized around the protocol’s three primitives: **tools** that a model can call, **resources** it can read, and **prompts** that package reusable instructions.

It connects to the agent work above. The MongoDB platform records every tool call an agent makes. MCP is the layer where tools get exposed to an agent in the first place.

### AWS Certified Solutions Architect, Associate

*Certified November 7, 2026, valid through November 7, 2029. Score 840 out of 1000, with 720 to pass.* [AWS verification](https://aws.amazon.com/verification) · [Study notes and certificate](https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification)

All four exam domains came back rated *Meets Competencies*. The exam, SAA-C03, is about choosing the right AWS design for a stated constraint, and the weighting shows what it cares about:

- **Secure architectures**, 30% of the exam
- **Resilient architectures**, 26%
- **High-performing architectures**, 24%
- **Cost-optimized architectures**, 20%

The repository is my preparation, organized by those four domains: written notes for each, flashcards, practice questions and assessments, a file of takeaways and traps I kept running into, plus cheat sheets, reference architectures and a study plan.

### Oracle Cloud Infrastructure 2025 Certified Generative AI Professional

*Certified July 20, 2026, valid through July 20, 2028.* [Labs, notes and runbooks](https://github.com/DharmiSapariya/Oracle-Cloud-Infrastructure-Generative-AI-Professional-Certification)

The path starts from AI, machine learning and deep learning basics and moves up through large language models, the OCI Generative AI service, retrieval-augmented generation with LangChain and Oracle Database 23ai, and GenAI Agents. I kept the hands-on part in a repository so it can be run without a cloud account:

- **Part one, foundations.** Four labs: logistic regression on Iris, a train/test and standardization pipeline, an MLP on concentric circles, and the OCI Data Science ADS lifecycle.
- **Part two, generative AI.** LLM fundamentals (decoding, attention, prompting and prompt injection), then OCI GenAI inference, parameters and embeddings, fine-tuning dataset tools, a cluster cost calculator, a custom endpoint, RAG with LangChain on Oracle 23ai, and GenAI Agents with a SQL tool and a runtime client.
- **Around it.** Runbooks for every console activity, a glossary and cheat sheet, two practice-exam banks of 175 and 140 questions with a shuffling terminal quiz, and more than 60 offline tests that run in GitHub Actions.

### Building AI Agents with MongoDB

*Issued November 2026, a MongoDB skill badge.* [Verified on Credly](https://www.credly.com/badges/9b5d068b-0566-479f-812b-93b06d01041b) · [The platform I built next](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification)

The badge covers agent workflows, retrieval and execution traces. The platform in the work section is a separate project that applies the same ideas, and it is still a demo on scripted fixtures with live retrieval evaluation pending. I would rather say that here than let the badge suggest more.

### JPMorgan Chase & Co. Quantitative Research Job Simulation

*Completed July 2026 through Forage.* [Exercises and certificate](https://github.com/DharmiSapariya/jpmc_quant_research_certification)

This was a simulation rather than a job. It gave me four small assignments in commodity pricing, credit risk and FICO score bucketing. I didn’t stop at the answers. I audited each one, wrote down where its method was weak, and rebuilt it as a module of a small research codebase: **four modules, 21 registered experiments, 53 generated figures, a 26-page report and an interactive dashboard.**

- **Natural-gas price forecasting.** Forecasting with proper train/test discipline and baselines to beat.
- **Storage-contract valuation.** Treated as a linear programming problem.
- **Credit-risk modelling.** Credit-risk modelling and expected loss.
- **FICO score bucketing.** Solved with dynamic programming.

Every model had to answer one question: how do we know this one is any good? That is why the repository has diagnostics, sensitivity analysis, automated tests and an experiment registry.

### Kaggle: Intro to Machine Learning

*Completed February 2026.* [Course notebooks](https://github.com/DharmiSapariya/Kaggle-Intro-to-Machine-Learning)

The first of the six. It covers model validation, decision trees and random forests. The repository has my concept notes and the practice notebooks, written with pandas, NumPy and scikit-learn.

I also keep my [SQL practice from LeetCode](https://github.com/DharmiSapariya/SQL-LeetCode) in the open.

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
