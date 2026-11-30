<img src="./banner.svg" width="100%" alt="Dharmi Sapariya with a custom DS monogram" />

[LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) · [Current work](#current-work) · [Projects](#projects) · [Credentials](#credentials) · [Tools](#tools-and-technologies) · [GitHub activity](#github-activity)

I’m a B.Tech Computer Science and Engineering student at VIT-AP University, specializing in AI and Machine Learning. I like working across the stack, from the interface and API to the data behind them. Outside software, I’m interested in finance, especially markets, quantitative research, and risk.

## Current work

### [NextSkill](https://github.com/DharmiSapariya/NextSkill)

NextSkill is a career intelligence platform in development. It uses job postings to help people see which skills employers ask for, identify gaps in their own experience, and decide what to learn next.

- **Job-market data.** An ingestion pipeline collects postings from Adzuna and RemoteOK. A skill taxonomy and NLP extraction turn job descriptions into searchable skill data.
- **Career tools.** The app brings together skill-gap reports, résumé analysis, job matching, salary estimates, and role and skill graphs.
- **Stack.** React, FastAPI, PostgreSQL, Redis, and Python. The repository also includes a Streamlit dashboard for exploring the data.

[![NextSkill landing page running locally](./assets/nextskill-landing.webp)](https://github.com/DharmiSapariya/NextSkill)

<sub>Landing page captured from the locally running React build.</sub>

<details>
<summary><strong>Expand the NextSkill product walkthrough</strong></summary>

I ran the React app against its FastAPI backend and a local PostgreSQL database. The screens below use **seeded demo data**. The example listings, employers, and demand percentages shown are illustrative.

**Skill-gap report** · Choose a target role, enter your current skills, and run the report. In this example, the app compares Python against software engineering postings and ranks the missing skills by how often they appear. Each recommendation shows example postings from the demo dataset.

![NextSkill skill-gap report with ranked skills, demand bars, and example postings](./assets/nextskill-report-results.webp)

**Jobs browser** · Explore the postings behind the analysis. Filter by role, location, or seniority, and open a listing to inspect its details.

![NextSkill jobs browser showing role, location, and seniority filters above example listings](./assets/nextskill-jobs.webp)

</details>

## Projects

| Build | What it does | What to look for |
| --- | --- | --- |
| [**Amazon ML Challenge**](https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026) | Matches business records across noisy datasets. | My work on normalization, candidate generation, and missed-match analysis. The team used LightGBM to score candidate pairs. |
| [**WalletWise**](https://github.com/DharmiSapariya/WalletWise) | Helps users track spending, set budgets, and explore cash-flow forecasts. | In-development React app with a PostgreSQL-backed API, transaction analytics, and an AI coach. |
| [**GroundGate**](https://github.com/DharmiSapariya/GroundGate) | Checks an AI agent’s assumptions against source records before acting. | Hackathon prototype with a second check at database write time and a replay of synthetic scenarios. |
| [**MongoDB AI Agent Platform**](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification) | Lets users inspect source citations and replay agent execution. | Scripted workspace demo and a separate Mentor that explains execution traces. Live retrieval evaluation is pending. |
| [**Kavach**](https://github.com/DharmiSapariya/Kavach) | Combines detection signals for reviewing suspected deepfake images and videos. | Prototype exploring how detection scores can support reporting. |
| [**SafeBite**](https://github.com/DharmiSapariya/SafeBite) | Reads food labels and checks ingredients against dietary preferences. | OCR, allergen screening, and suggested alternatives. |
| [**ResourceRX**](https://github.com/DharmiSapariya/ResourceRX) | Explores equipment sharing between clinics, owners, and service partners. | Medical equipment leasing concept with workflows for each participant. |
| [**Legal Guard**](https://github.com/DharmiSapariya/Legal_Guard-features) | Explores scheduling and case intake workflows for legal services. | Backend modules for meetings, transcripts, grievance intake, and public-interest litigation groups. |
| [**NeuraVapor**](https://github.com/DharmiSapariya/NeuraVapor) | Explores recovering water from waste heat using membrane distillation. | Capstone prototype with sensor feedback and a browser-based 3D digital twin. |
| [**Border Eye**](https://github.com/DharmiSapariya/BorderEye) | Combines proximity, metal, and environmental sensors on Arduino. | Coursework prototype with local readings and Bluetooth alerts. |

## Credentials

<div align="center">
<a href="https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification"><img src="https://raw.githubusercontent.com/DharmiSapariya/aws-solutions-architect-associate-certification/main/certification/aws-saa-badge.png" height="112" alt="AWS Solutions Architect Associate badge" /></a>
<a href="https://github.com/DharmiSapariya/Oracle-Cloud-Infrastructure-Generative-AI-Professional-Certification"><img src="https://raw.githubusercontent.com/DharmiSapariya/Oracle-Cloud-Infrastructure-Generative-AI-Professional-Certification/main/assets/oci-genai-professional-badge.jpg" height="112" alt="Oracle OCI Generative AI Professional badge" /></a>
<a href="https://www.credly.com/badges/9b5d068b-0566-479f-812b-93b06d01041b"><img src="https://raw.githubusercontent.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification/main/assets/certification/mongodb-ai-agents-badge.png" height="112" alt="MongoDB AI Agents skill badge" /></a>
</div>

| Credential | Focus | Evidence |
| --- | --- | --- |
| **AWS Certified Solutions Architect – Associate** | Secure, resilient, and cost-aware cloud architecture. Issued Nov 2026, valid through Nov 2029. | [Certificate and study notes](https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification) · [AWS verification](https://aws.amazon.com/verification) |
| **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** | OCI Generative AI, language models, embeddings, and retrieval-augmented generation. Issued Jul 2026, valid through Jul 2028. | [Labs and runbooks](https://github.com/DharmiSapariya/Oracle-Cloud-Infrastructure-Generative-AI-Professional-Certification) |
| **Building AI Agents with MongoDB** | Agent workflows, retrieval, and execution traces. Issued Nov 2026. | [Verified skill badge](https://www.credly.com/badges/9b5d068b-0566-479f-812b-93b06d01041b) · [Agent platform](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification) |
| **JPMorgan Chase & Co. Quantitative Research Job Simulation** | Commodity pricing, credit-risk modeling, and FICO score bucketing. Completed Jul 2026 through Forage. | [Exercises and certificate](https://github.com/DharmiSapariya/jpmc_quant_research_certification) |
| **Kaggle Intro to Machine Learning** | Model validation, decision trees, and random forests. Completed Feb 2026. | [Course notebooks](https://github.com/DharmiSapariya/Kaggle-Intro-to-Machine-Learning) |

[SQL practice on LeetCode](https://github.com/DharmiSapariya/SQL-LeetCode)

## Tools and technologies

| Area | Logos | Tools |
| --- | --- | --- |
| **Languages** | ![Languages logos](https://skillicons.dev/icons?i=py,js,ts,java,cpp,html,css&theme=dark) | Python, JavaScript, TypeScript, Java, C++, HTML, CSS, SQL |
| **Frontend and design** | ![Frontend and design logos](https://skillicons.dev/icons?i=react,tailwind,vite,figma&theme=dark) | React, Tailwind CSS, Vite, Figma, Streamlit, Three.js |
| **Backend and APIs** | ![Backend and APIs logos](https://skillicons.dev/icons?i=fastapi,flask,nodejs,express&theme=dark) | FastAPI, Flask, Node.js, Express |
| **Machine learning and AI** | ![Machine learning and AI logos](https://skillicons.dev/icons?i=pytorch,opencv,sklearn&theme=dark) | PyTorch, OpenCV, scikit-learn, pandas, NumPy, LightGBM, spaCy, RapidFuzz, LangChain, LangGraph, Transformers, MediaPipe |
| **Databases and caching** | ![Databases and caching logos](https://skillicons.dev/icons?i=postgres,mongodb,redis&theme=dark) | PostgreSQL, MongoDB, MongoDB Atlas, Redis |
| **Cloud and development** | ![Cloud and development logos](https://skillicons.dev/icons?i=aws,docker,git,github,githubactions&theme=dark) | AWS, Oracle Cloud Infrastructure, Docker, Git, GitHub, GitHub Actions |
| **Hardware** | ![Hardware logos](https://skillicons.dev/icons?i=raspberrypi,arduino&theme=dark) | Raspberry Pi, Arduino |
| **Editors and IDEs** | ![Editors and IDEs logos](https://skillicons.dev/icons?i=vscode,pycharm,idea&theme=dark) | VS Code, PyCharm, IntelliJ IDEA |

## GitHub activity

<p align="center">
  <img src="./assets/contributions.svg" width="100%" alt="GitHub contribution calendar with daily and weekly streaks" />
</p>

[Contribution calendar](https://github.com/DharmiSapariya#js-contribution-activity)

## GitHub constellation

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./constellation/still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./constellation/dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./constellation/light.svg">
  <img src="./constellation/still.svg" width="100%" alt="Dharmi Sapariya’s public repositories as stars grouped by programming language">
</picture>

My public GitHub activity drawn with git-constellation. Repositories become stars, languages form constellations, and dated public commits shape the Milky Way.

[Constellation refresh history](https://github.com/DharmiSapariya/DharmiSapariya/actions/workflows/constellation.yml)
