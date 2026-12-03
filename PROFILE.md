# Dharmi Sapariya

I’m a B.Tech Computer Science and Engineering student at VIT-AP University, specializing in AI and Machine Learning. I like working across the stack, from the interface and API to the data behind them. Outside software, I’m interested in finance, especially markets, quantitative research, and risk.

[LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) · [SafeBite](#safebite) · [ResourceRX](#resourcerx) · [Projects](#projects) · [Credentials](#credentials)

## SafeBite

**What’s inside this snack?** Start with a photo of the ingredient list. SafeBite reads the label, checks it against dietary preferences, and suggests an alternative for the same craving.

[![SafeBite home screen with its illustrated ingredient panel and Appy mascot](./assets/safebite.webp)](https://github.com/DharmiSapariya/SafeBite)

<details>
<summary><strong>Follow Appy to the label scanner</strong></summary>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/appy-reading.png">
  <img src="./assets/appy-reading.gif" width="68" height="68" alt="Appy reading">
</picture>

The scan screen shows which part of the packet to photograph. Look for the ingredients panel, then review the extracted text before interpreting a match.

![SafeBite scan screen highlighting the ingredients panel on a packet](./assets/safe-scan.webp)

[Explore the scanner and matching logic](https://github.com/DharmiSapariya/SafeBite)

</details>

## ResourceRX

**A clinic needs an MRI scanner for a day.** ResourceRX lets it browse equipment, compare rates, and request a booking. Owners, technicians, and logistics partners have their own views of the same rental.

[![ResourceRX clinic catalogue showing modality filters, device specifications, price, and booking action](./assets/resource-clinic.webp)](https://github.com/DharmiSapariya/ResourceRX)

<details>
<summary><strong>See where clinics and equipment owners enter</strong></summary>

![ResourceRX landing page with separate actions to book or list equipment](./assets/resourcerx.webp)

**Book equipment** starts the clinic’s search. **List equipment** starts the owner’s path to making a device available.

[Explore the four portals](https://github.com/DharmiSapariya/ResourceRX)

</details>

## More builds

<details>
<summary><strong>Kavach · Inspect suspicious media</strong></summary>

Upload a suspected deepfake image or video to start a review. Kavach combines detection signals and brings the findings and reporting tools into one place.

[![Kavach media scan screen with image and video upload options](./assets/kavach.webp)](https://github.com/DharmiSapariya/Kavach)

<details>
<summary><strong>What happens after upload?</strong></summary>

Kavach checks the media using model, visual and metadata signals. The result is a prompt for review. For someone preparing a report, the project also offers a draft complaint and platform takedown text.

[Explore Kavach](https://github.com/DharmiSapariya/Kavach)

</details>

</details>

<details>
<summary><strong>WalletWise · Follow a month of spending</strong></summary>

Follow the money from a transaction to a monthly budget. The dashboard brings balances, spending categories and savings goals into one view.

[![WalletWise dashboard running with a new local demonstration account](./assets/walletwise.webp)](https://github.com/DharmiSapariya/WalletWise)

<sub>Local demo account with synthetic starter transactions.</sub>

<details>
<summary><strong>Where do the numbers come from?</strong></summary>

WalletWise seeds a new account with sample transactions and goals. After that, its React dashboard reads the account’s stored records through an Express API backed by PostgreSQL.

[Explore WalletWise](https://github.com/DharmiSapariya/WalletWise)

</details>

</details>

<details>
<summary><strong>NextSkill · Find the postings behind a skill</strong></summary>

NextSkill is a career intelligence platform in development. It uses job postings to help people see which skills employers ask for, identify gaps in their own experience, and decide what to learn next.

[![NextSkill jobs browser with demo postings and role, location, and seniority filters](./assets/nextskill.webp)](https://github.com/DharmiSapariya/NextSkill)

<sub>Local jobs browser connected to FastAPI and a PostgreSQL database of seeded postings.</sub>

<details>
<summary><strong>Inside the job-market pipeline</strong></summary>

- **Job-market data.** An ingestion pipeline collects postings from Adzuna and RemoteOK. A skill taxonomy and NLP extraction turn job descriptions into searchable skill data.
- **Career tools.** The app brings together skill-gap reports, résumé analysis, job matching, salary estimates, and role and skill graphs.
- **Stack.** React, FastAPI, PostgreSQL, Redis, and Python. The repository also includes a Streamlit dashboard for exploring the data.

[![NextSkill landing page running locally](https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/assets/nextskill-landing.webp)](https://github.com/DharmiSapariya/NextSkill)

<sub>Landing page captured from the locally running React build.</sub>

</details>

<details>
<summary><strong>Follow a skill recommendation back to its job posting</strong></summary>

I ran the React app against its FastAPI backend and a local PostgreSQL database. The screens below use **seeded demo data**. The example listings, employers, and demand percentages shown are illustrative.

**Skill-gap report** · Choose a target role, enter your current skills, and run the report. In this example, the app compares Python against software engineering postings and ranks the missing skills by how often they appear. Each recommendation shows example postings from the demo dataset.

![NextSkill skill-gap report with ranked skills, demand bars, and example postings](https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/assets/nextskill-report-results.webp)

**Jobs browser** · Explore the postings behind the analysis. Filter by role, location, or seniority, and open a listing to inspect its details.

![NextSkill jobs browser showing role, location, and seniority filters above example listings](https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/assets/nextskill-jobs.webp)

</details>

</details>

## Research notes

<details>
<summary><strong>Mandate Margin · Check a payment</strong></summary>

[![Mandate Margin’s operator console for the synthetic bank](https://raw.githubusercontent.com/DharmiSapariya/Mandate-Margin/main/docs/images/01-overview.png)](https://github.com/DharmiSapariya/Mandate-Margin)

An owner authorizes an agent to pay two electricity accounts. The agent chooses the wrong account. The signature can still be valid and the amount can still fall under the spending cap. Mandate Margin uses this case to explore what a bank can check before it releases a payment.

The local prototype verifies the payee, amount, expiry and other terms of a signed mandate. A risk model then helps decide whether an authorized payment should proceed or needs review. The release step checks the grant again. All funds, identities and training examples in this demo are synthetic.

**At the payment desk** · Try two instructions against the same signed mandate. The owner authorized electricity account A for up to ₹2,000.

<details>
<summary><strong>₹1,500 to account B · Would it clear?</strong></summary>

The payee check blocks it. A valid signature proves who signed the mandate. The payee field tells the bank which account that signature covers.

</details>

<details>
<summary><strong>₹1,500 to account A · Would it clear?</strong></summary>

Assuming the other mandate terms hold, the instruction passes the authority check. The risk model can still ask for review. The release step verifies the grant again.

</details>

[Open the banking prototype](https://github.com/DharmiSapariya/Mandate-Margin) · [Watch the recorded walkthrough](https://github.com/DharmiSapariya/Mandate-Margin/blob/main/docs/DEMO.md)

</details>

### Amazon ML Challenge

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/blocking-recall.svg">
  <img src="./assets/blocking-recall-motion.svg" width="100%" alt="92.35 percent blocking recall. The shortlist kept 159,970 known links and missed 13,243.">
</picture>

<details>
<summary><strong>How the shortlist was measured</strong></summary>

The team had one clean business directory and two noisy ones. A single business could appear under several spellings, with an abbreviated address or with the street and landmark in a different order. My part was to normalize those records, build a shortlist of possible matches, and look at the true pairs we had missed. The team used LightGBM to score the shortlisted pairs.

On the validated sample of **49,996 entities**, candidate generation retained **159,970 of 173,213** known links. That gives **92.35% blocking recall**. This measures how often the correct pair reached the matcher. A pair lost at this stage could never be recovered by the scoring model.

</details>

<details>
<summary><strong>What happened to the other 13,243 links?</strong></summary>

They did not reach the shortlist. Even if the scoring model classified every candidate perfectly, these pairs would still be missing. Reviewing them is a way to decide which spelling or address variations to handle in the next experiment.

</details>

[Read the matching experiments](https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026)

<details>
<summary><strong>Quantitative Research Lab · Read a forecast</strong></summary>

The four exercises ask different questions about risk. How well can last season’s gas prices predict the next season? What is a storage contract worth under a given injection and withdrawal schedule? How do credit risk estimates change when individual scores are grouped into buckets?

[![Holt–Winters natural gas forecasts compared with observed prices across walk-forward evaluation windows](https://raw.githubusercontent.com/DharmiSapariya/jpmc_quant_research_certification/main/results/figures/forecasting/03_best_model.png)](https://github.com/DharmiSapariya/jpmc_quant_research_certification)

<sub>Natural gas forecasting · Walk-forward evaluation from the research repository.</sub>

<details>
<summary><strong>How to read the forecast plot</strong></summary>

Pick a forecast window and compare the prediction with the observed price. Look at changes in direction as well as the distance between the curves. Walk-forward evaluation repeats that comparison as later observations become available.

</details>

The lab includes the forecasting, valuation and credit models alongside their baselines, sensitivity analyses, and an experiment registry. The FICO module compares bucket default rates on training and held-out data.

[Read the research and reproduce the figures](https://github.com/DharmiSapariya/jpmc_quant_research_certification)

</details>

<details>
<summary><strong>MongoDB AI Agent Platform · Replay an answer</strong></summary>

[![Agent Playground with citations and the execution events of a scripted run](https://raw.githubusercontent.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification/main/assets/screenshots/playground-scripted.png)](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification)

A user can open the source behind an answer, inspect the tool calls that produced it, and replay the recorded run. A separate Mentor reads that record to explain what happened. The screenshot above comes from the scripted local example. Live retrieval evaluation is pending.

<details>
<summary><strong>Follow one answer through the workspace</strong></summary>

1. **Answer** — read the response to the user’s question.
2. **Citation** — inspect the retrieved source behind the response.
3. **Execution** — replay the saved events and ask the Mentor to explain a step.

</details>

[Explore the agent workspace](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification)

</details>

<details>
<summary><strong>NeuraVapor · Trace the water loop</strong></summary>

[![NeuraVapor’s original working-principle drawing of the recirculating water loop](https://raw.githubusercontent.com/DharmiSapariya/NeuraVapor/main/assets/working-principle.svg)](https://github.com/DharmiSapariya/NeuraVapor)

A resistor bank stands in for a data center’s waste heat. Water flows over a hydrophobic membrane. The membrane holds back liquid water while letting vapor through, and a cooler surface condenses the vapor so it can be collected. The drawing follows that path through the capstone prototype.

<details>
<summary><strong>Trace one drop through the drawing</strong></summary>

**Reservoir → heated water block → membrane.** Vapor crosses to the colder side and condenses into the collector. The remaining liquid continues around the loop.

</details>

The second part of the project is an instrument for watching the first. A browser-based 3D twin represents the rig’s temperature, flow and noise readings. The control design uses acoustic feedback to adjust actuator power.

[Follow the water loop and digital twin](https://github.com/DharmiSapariya/NeuraVapor)

</details>

## Projects

Open a collection to find the problem each project tackles and its implementation notes.

<details>
<summary><strong>Money &amp; markets · WalletWise</strong></summary>

[**WalletWise**](https://github.com/DharmiSapariya/WalletWise)

Helps users track spending, set budgets, and explore cash-flow forecasts. In-development React app with a PostgreSQL-backed API, transaction analytics, and an AI coach.

</details>

<details>
<summary><strong>Data &amp; agents · Amazon ML, GroundGate, MongoDB</strong></summary>

[**Amazon ML Challenge**](https://github.com/DharmiSapariya/Amazom_ML_Challenge_2026)

Matches business records across noisy datasets. My work on normalization, candidate generation, and missed-match analysis. The team used LightGBM to score candidate pairs.

[**GroundGate**](https://github.com/DharmiSapariya/GroundGate)

Checks an AI agent’s assumptions against source records before acting. Hackathon prototype with a second check at database write time and a replay of synthetic scenarios.

[**MongoDB AI Agent Platform**](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification)

Lets users inspect source citations and replay agent execution. Scripted workspace demo and a separate Mentor that explains execution traces. Live retrieval evaluation is pending.

</details>

<details>
<summary><strong>Everyday tools · Kavach, SafeBite, ResourceRX, Legal Guard</strong></summary>

[**Kavach**](https://github.com/DharmiSapariya/Kavach)

Combines detection signals for reviewing suspected deepfake images and videos. Prototype exploring how detection scores can support reporting.

[**SafeBite**](https://github.com/DharmiSapariya/SafeBite)

Reads food labels and checks ingredients against dietary preferences. OCR, allergen screening, and suggested alternatives.

[**ResourceRX**](https://github.com/DharmiSapariya/ResourceRX)

Explores equipment sharing between clinics, owners, and service partners. Medical equipment leasing concept with workflows for each participant.

[**Legal Guard**](https://github.com/DharmiSapariya/Legal_Guard-features)

Explores scheduling and case intake workflows for legal services. Backend modules for meetings, transcripts, grievance intake, and public-interest litigation groups.

</details>

<details>
<summary><strong>On the workbench · NeuraVapor, Border Eye</strong></summary>

[**NeuraVapor**](https://github.com/DharmiSapariya/NeuraVapor)

Explores recovering water from waste heat using membrane distillation. Capstone prototype with sensor feedback and a browser-based 3D digital twin.

[**Border Eye**](https://github.com/DharmiSapariya/BorderEye)

Combines proximity, metal, and environmental sensors on Arduino. Coursework prototype with local readings and Bluetooth alerts.

</details>

## Credentials

<p>
<a href="https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification"><img width="32%" src="./assets/credential-cloud.png" alt="AWS Solutions Architect Associate certificate and notes"></a>
<a href="https://github.com/DharmiSapariya/Oracle-Cloud-Infrastructure-Generative-AI-Professional-Certification"><img width="32%" src="./assets/credential-oracle.png" alt="Oracle Generative AI labs and certification"></a>
<a href="https://www.credly.com/badges/9b5d068b-0566-479f-812b-93b06d01041b"><img width="32%" src="./assets/credential-agent.png" alt="Verify the MongoDB skill badge"></a>
</p>

<details>
<summary><strong>February 2026 · First models</strong></summary>

**Kaggle Intro to Machine Learning**  
Model validation, decision trees, and random forests. Completed Feb 2026.  
[Course notebooks](https://github.com/DharmiSapariya/Kaggle-Intro-to-Machine-Learning)

</details>

<details>
<summary><strong>July 2026 · Generative AI and quantitative research</strong></summary>

**Oracle Cloud Infrastructure 2025 Certified Generative AI Professional**  
OCI Generative AI, language models, embeddings, and retrieval-augmented generation. Issued Jul 2026, valid through Jul 2028.  
[Labs and runbooks](https://github.com/DharmiSapariya/Oracle-Cloud-Infrastructure-Generative-AI-Professional-Certification)

**JPMorgan Chase & Co. Quantitative Research Job Simulation**  
Commodity pricing, credit-risk modeling, and FICO score bucketing. Completed Jul 2026 through Forage.  
[Exercises and certificate](https://github.com/DharmiSapariya/jpmc_quant_research_certification)

</details>

<details>
<summary><strong>November 2026 · Architecture and agents</strong></summary>

**AWS Certified Solutions Architect – Associate**  
Secure, resilient, and cost-aware cloud architecture. Issued Nov 2026, valid through Nov 2029.  
[Certificate and study notes](https://github.com/DharmiSapariya/aws-solutions-architect-associate-certification) · [AWS verification](https://aws.amazon.com/verification)

**Building AI Agents with MongoDB**  
Agent workflows, retrieval, and execution traces. Issued Nov 2026.  
[Verified skill badge](https://www.credly.com/badges/9b5d068b-0566-479f-812b-93b06d01041b) · [Agent platform](https://github.com/DharmiSapariya/AI-Agents-with-MongoDB-Certification)

</details>

[SQL practice on LeetCode](https://github.com/DharmiSapariya/SQL-LeetCode)

## Tools and technologies

![One NextSkill request from the React interface through FastAPI and PostgreSQL to the skill-gap report](./assets/request-path.svg)

[Explore the NextSkill repository](https://github.com/DharmiSapariya/NextSkill)

<details>
<summary><strong>Build an interface</strong></summary>

**Frontend and design**

![Frontend and design logos](https://skillicons.dev/icons?i=react,tailwind,vite,figma&theme=dark)

React, Tailwind CSS, Vite, Figma, Streamlit, Three.js

**Editors and IDEs**

![Editors and IDEs logos](https://skillicons.dev/icons?i=vscode,pycharm,idea&theme=dark)

VS Code, PyCharm, IntelliJ IDEA

</details>

<details>
<summary><strong>Serve an API</strong></summary>

**Languages**

![Languages logos](https://skillicons.dev/icons?i=py,js,ts,java,cpp,html,css&theme=dark)

Python, JavaScript, TypeScript, Java, C++, HTML, CSS, SQL

**Backend and APIs**

![Backend and APIs logos](https://skillicons.dev/icons?i=fastapi,flask,nodejs,express&theme=dark)

FastAPI, Flask, Node.js, Express

**Databases and caching**

![Databases and caching logos](https://skillicons.dev/icons?i=postgres,mongodb,redis&theme=dark)

PostgreSQL, MongoDB, MongoDB Atlas, Redis

</details>

<details>
<summary><strong>Train a model</strong></summary>

**Machine learning and AI**

![Machine learning and AI logos](https://skillicons.dev/icons?i=pytorch,opencv,sklearn&theme=dark)

PyTorch, OpenCV, scikit-learn, pandas, NumPy, LightGBM, spaCy, RapidFuzz, LangChain, LangGraph, Transformers, MediaPipe

</details>

<details>
<summary><strong>Ship software or wire a board</strong></summary>

**Cloud and development**

![Cloud and development logos](https://skillicons.dev/icons?i=aws,docker,git,github,githubactions&theme=dark)

AWS, Oracle Cloud Infrastructure, Docker, Git, GitHub, GitHub Actions

**Hardware**

![Hardware logos](https://skillicons.dev/icons?i=raspberrypi,arduino&theme=dark)

Raspberry Pi, Arduino

</details>

## GitHub activity

Read the calendar by date, or [switch to the repository constellation](#github-constellation) to explore by language.

<details>
<summary>Open the contribution calendar</summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/assets/contributions.svg" width="100%" alt="GitHub contribution calendar with daily and weekly streaks" />
</p>

[Contribution calendar](https://github.com/DharmiSapariya#js-contribution-activity)

</details>

## GitHub constellation

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/constellation/still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/constellation/dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/constellation/light.svg">
  <img src="https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/constellation/still.svg" width="100%" alt="Dharmi Sapariya’s public repositories as stars grouped by programming language">
</picture>

My public GitHub activity drawn with git-constellation. Repositories become stars, languages form constellations, and dated public commits shape the Milky Way.

[Constellation refresh history](https://github.com/DharmiSapariya/DharmiSapariya/actions/workflows/constellation.yml)


[Read the Rust CLI and the star chart legend](https://github.com/DharmiSapariya/git-constellation)

<details>
<summary>How to read the constellation</summary>

[![Original chart key showing star sizes, language colours, moon phases and repository activity symbols](https://raw.githubusercontent.com/DharmiSapariya/git-constellation/main/docs/dictionary.svg)](https://github.com/DharmiSapariya/git-constellation)

</details>

---

<details>
<summary>Original profile artwork</summary>

![Dharmi Sapariya with a custom DS monogram](https://raw.githubusercontent.com/DharmiSapariya/DharmiSapariya/main/banner.svg)

</details>

[LinkedIn](https://www.linkedin.com/in/dharmi-sapariya-b98754390/) · [Browse the repositories](https://github.com/DharmiSapariya/DharmiSapariya?tab=repositories)
