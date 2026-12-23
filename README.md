<!--
  samin1554 profile README
  Theme: a HyperCard stack in Art Deco. The gold shapes were sculpted in 3D with
  Sculta (github.com/wrong-nebula/sculta), then flattened to SVG. Each image in
  assets/ has light, dark and phone versions.
-->

<p>
<picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/hero-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img width="100%" src="assets/hero-light.svg" alt="Sayed Amin, full-stack developer building multi-agent AI systems. A gold Art Deco sunburst rises behind a mountain range.">
</picture>
</p>

I build whole systems: the services, the agents and the interface. That includes multi-agent AI with real memory, event-driven microservices, satellite evidence pipelines, and production tooling inside legacy enterprise stacks. I study computer science and mathematics in San&nbsp;Bernardino, California.

**[Email me](mailto:Samiul27a@gmail.com)** &nbsp;·&nbsp; [Projects](#selected-work) &nbsp;·&nbsp; [Experience](#experience) &nbsp;·&nbsp; [Publications](#publications) &nbsp;·&nbsp; [Open Source](#open-source) &nbsp;·&nbsp; [Skills](#skills)

<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-3d-still.webp">
  <img width="700" src="assets/hero-3d.webp" alt="Animated 3D sculpture: a server stack topped with keycaps, floating above a glowing base inside two spinning gold and teal rings">
</picture>
</p>

<a id="selected-work"></a>

## <picture><img src="https://user-images.githubusercontent.com/74038190/216122069-5b8169d7-1d8e-4a13-b245-a8e4176c99f8.png" width="28" height="28" alt=""></picture> Selected Work

### Wildfire Evidence Agent

<p><a href="https://github.com/samin1554/wildfire-evidence-agent"><picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/wildfire-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/wildfire-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/wildfire-dark.svg">
  <img width="100%" src="assets/wildfire-light.svg" alt="Open the Wildfire Evidence Agent repository">
</picture></a></p>

Draw an area on a map, ask a question, and get an answer where each fact carries its source, observed time and limitations. Built solo, end to end.

<a href="https://github.com/samin1554/wildfire-evidence-agent"><img width="100%" src="https://raw.githubusercontent.com/samin1554/wildfire-evidence-agent/main/docs/images/demo.gif" alt="Demo: analysing the 2024 Line Fire, with staged progress, a burn-severity overlay on the map and a cited report"></a>

- Combines Sentinel-2 burn severity (dNBR and NDVI), official fire perimeters, NASA FIRMS heat detections and NWS alerts.
- A Go API and a Python LangGraph worker talk over Redis Streams, with progress streamed live to a MapLibre interface.
- A research tool, not an emergency service.

**Built with:** Go · Python · LangGraph · React · MapLibre · PostGIS · Redis Streams · Docker

### Life OS

<p><a href="https://github.com/samin1554/Life-os"><picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/life-os-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/life-os-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/life-os-dark.svg">
  <img width="100%" src="assets/life-os-light.svg" alt="Open the Life OS repository. Diagram: a supervisor agent routes to 11 specialists: Focus, Health, Goals, Email, Research, Worker, Execution, Synthesis, Pattern Learning, Weekly Review and Chaos Triage.">
</picture></a></p>

A personal life coach run by 12 LangGraph agents. It learns your patterns and takes on the tasks you keep avoiding: drafting emails, planning realistic days, generating documents, and cutting an overwhelming day down to exactly 3 things.

- Semantic memory in ChromaDB, Gmail through OAuth, and bring-your-own-key support for 9 LLM providers.
- The hosted version is offline because of VPC costs. Code is available on request.

**Built with:** Next.js · FastAPI · LangGraph · PostgreSQL · ChromaDB · Redis · Clerk

### OpenBook

<p><a href="https://github.com/samin1554/OpenBook"><picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/openbook-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/openbook-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/openbook-dark.svg">
  <img width="100%" src="assets/openbook-light.svg" alt="Open the OpenBook repository. Diagram: a React frontend calls the auth, projects, documents and AI processing services. AI processing uses Kokoro text-to-speech and PostgreSQL with pgvector, documents are stored in MinIO, and services exchange events over RabbitMQ.">
</picture></a></p>

An open-source take on NotebookLM: 6 services that answer questions about your documents and turn them into podcasts, mind maps and slide decks. Built over 8 weeks.

- Retrieval with pgvector and LLaMA&nbsp;3.3&nbsp;70B, and event-driven messaging over RabbitMQ.
- Async podcast generation with 67 voices, plus Stripe billing.

**Built with:** Spring Boot · FastAPI · React · TypeScript · pgvector · RabbitMQ · Docker · Stripe

### TechGenie

<p><a href="https://github.com/samin1554/TechGenie"><picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/techgenie-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/techgenie-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/techgenie-dark.svg">
  <img width="100%" src="assets/techgenie-light.svg" alt="Open the TechGenie repository">
</picture></a></p>

An AI career toolkit for developers. It scores GitHub profiles across 7 dimensions, writes ATS-optimized resumes and cover letters, finds skill gaps, and lists live jobs.

**Built with:** Next.js · FastAPI · PostgreSQL · OAuth2 · Stripe

### European Soccer Web App

<p><a href="https://github.com/samin1554/European-Soccer-Web-App"><picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/soccer-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/soccer-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/soccer-dark.svg">
  <img width="100%" src="assets/soccer-light.svg" alt="Open the European Soccer Web App repository">
</picture></a></p>

League data, standings and match browsing, with a TypeScript frontend and a Java backend.

**Built with:** TypeScript · Java · Spring Boot

### Fitness App

<p><a href="https://github.com/samin1554/Fitness-App"><picture>
  <source media="(max-width: 900px) and (prefers-color-scheme: dark)" srcset="assets/fitness-dark-mobile.svg">
  <source media="(max-width: 900px)" srcset="assets/fitness-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/fitness-dark.svg">
  <img width="100%" src="assets/fitness-light.svg" alt="Open the Fitness App repository">
</picture></a></p>

Logs workouts and tracks progress over time.

**Built with:** Java · Spring Boot · React

[Browse all repositories](https://github.com/samin1554?tab=repositories)

<a id="experience"></a>

## <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/icon-experience.png"><img src="https://user-images.githubusercontent.com/74038190/216122028-c05b52fb-983e-4ee8-8811-6f30cd9ea5d5.png" width="28" height="28" alt=""></picture> Experience

### Software Engineering Intern, Murphy USA

Fortune 500 · June to July 2026

- Built a **C# / .NET integration from scratch** to replace legacy SnapLogic pipelines for the Financial Systems team’s invoices, POs and transactions.
- Wrote validation queries against **IBM&nbsp;i (AS400) DB2** tables that surface incorrect POs across systems.
- Redesigned a **JD Edwards Orchestrator** workflow with custom sub-orchestrations, and JRuby / Ruby on Rails checks that catch corrupted and blank data.
- Built an **Azure DevOps CI/CD pipeline** that files bug tickets and triggers test runs on new commits.

### Undergraduate Research Assistant, Southern Arkansas University

2025 to spring 2026

- Benchmarked **VGG16, ViT, ChatGPT and Claude** on a 4-class image classification task, using IoU and accuracy.

### Research Assistant, UH Cancer Center

May to July 2024

- Built Python pipelines that collected and processed **5,000+ TikTok posts** on oral nicotine products, with validation that kept data **99% consistent** across sources.

<a id="publications"></a>

## <picture><img src="assets/icon-publications.svg" width="28" height="28" alt=""></picture> Publications

Health research, much of it using social media data. Full list on [Google Scholar](https://scholar.google.com/citations?hl=en&user=LVeArBgAAAAJ).

- **[Exploring #Zyn-Related Video Content Posted by Zynfluencers on TikTok](https://doi.org/10.1080/10826084.2026.2624783)**<br>Samia Amin, Wayne Buente, Jerel-Dayne Duque, Andrew Mettias, **Sayed Mahmud Samiul Amin**, Scott K. Okamoto, Pallav Pokhrel. *Substance Use & Misuse*, 2026.
- **[Public Engagement with Lung Cancer Screening Information: Topic Modeling of Lung Cancer-Related Reddit Posts](https://doi.org/10.3390/curroncol32100529)**<br>Aditi Jaiswal, Samia Amin, **Sayed M. S. Amin**, Donghee Nicole Lee, Sungshim Lani Park, Pallav Pokhrel. *Current Oncology*, 2025.
- **[University Application Distress: An Instagram Based Investigation of Youth Experiences](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=LVeArBgAAAAJ&citation_for_view=LVeArBgAAAAJ:u-x6o8ySG0sC)**<br>**Sayed Mahmud Samiul Amin**. *International Journal of Research Publication and Reviews*, 2024.
- **[Is There an Internet Addiction Escalating in COVID-19?](https://doi.org/10.31586/ojp.2021.111)**<br>**Sayed Mahmud Samiul Amin**. *Open Journal of Psychology*, 2021.

<details>
<summary><b>6 conference presentations</b></summary>

- **Exploring Smoker Perceptions of Oral Nicotine Pouches: A Mixed-Method Proof-of-Concept Study.** American Public Health Association Annual Meeting, 2026.
- **An mHealth-Based Rural Cardiac Rehabilitation and Smoking Cessation System: Proposal for a Proof-of-Concept Study.** 109th Annual Meeting of the Arkansas Academy of Science, Southern Arkansas University, 2026.
- **Exploring the Role of Virtual Reality for Childbirth Induction to Improve Pain, Anxiety, and Maternal Experience.** Arkansas STEM Posters at the Capitol, 2026.
- **Exploring Intention to Use Mobile Health Apps in Lung Cancer Treatment Adherence.** Arkansas INBRE Research Conference, 2025.
- **Mobile App Use for Monitoring Physical Activity in Bangladeshi Students.** 29th Annual Research, Evidence-Based Practice and Performance Improvement in Healthcare, University of Southern California, 2025.
- **The Impact of COVID-19 on the Mental Health of Adolescents: Global Scenario.** 4th Global Virtual Summit on Healthcare & Management, 2022.

</details>

<a id="open-source"></a>

## <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/icon-open-source.png"><img src="https://user-images.githubusercontent.com/74038190/212284068-b4ee9a5c-331c-4d18-9481-53dd6b9debd5.gif" width="28" height="28" alt=""></picture> Open Source

- **[Notte](https://github.com/nottelabs/notte):** designed and implemented prefix-based model validation for LLM providers, addressing a gap a maintainer had identified.
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent):** added a Semantic Scholar research skill covering 9 API endpoint types, alongside the existing arXiv skill.
- **[JavaScript Mastery Pro](https://github.com/JavaScript-Mastery-Pro):** fixed a missing `await` on a Mongoose `findOneAndUpdate` call that left a Promise unresolved in a POST handler. Merged.

<a id="skills"></a>

## <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/icon-skills.png"><img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="28" height="28" alt=""></picture> Skills

| Area | Tools |
| :-- | :-- |
| **Languages** | Java, Python, TypeScript, JavaScript, C#, Go |
| **AI** | LangGraph, RAG, pgvector, ChromaDB, PyTorch, TensorFlow |
| **Backend** | Spring Boot, FastAPI, Flask, .NET, RabbitMQ, Redis Streams |
| **Frontend** | React, Next.js, Tailwind CSS, MapLibre, HTML, CSS |
| **Data** | PostgreSQL, PostGIS, SQLite, Redis, DB2 |
| **Delivery** | Docker, GitHub Actions, Azure DevOps, Vercel, Railway |
| **Enterprise** | JD Edwards Orchestrator, IBM&nbsp;i (AS400) |

**Education:** B.S. Computer Science & Mathematics, California State University, San Bernardino. GPA 4.0, expected 2027–2028.

<p align="center"><img width="420" src="https://user-images.githubusercontent.com/74038190/212749447-bfb7e725-6987-49d9-ae85-2015e3e7cc41.gif" alt="Animated illustration: a developer at a desk with 2 monitors"></p>

## <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/icon-activity.png"><img src="https://user-images.githubusercontent.com/74038190/216122049-276bc7a5-c760-4849-805a-995d8fa6ea13.png" width="28" height="28" alt=""></picture> Activity

<!-- Pac-Man is drawn by .github/workflows/main.yml and pushed to the `output` branch. -->
<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/samin1554/samin1554/output/pacman-contribution-graph-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/samin1554/samin1554/output/pacman-contribution-graph.svg" alt="Pac-Man eating my GitHub contribution graph">
</picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=samin1554&hide_border=true&disable_animations=true&background=0B2B33&ring=F2C96B&fire=FF9A5E&currStreakLabel=F2C96B&sideLabels=F6E7C1&dates=C9B98F&sideNums=F2C96B&currStreakNum=F2C96B&stroke=C9983F">
  <img width="560" src="https://streak-stats.demolab.com?user=samin1554&hide_border=true&disable_animations=true&background=E2EFEA&ring=8A6112&fire=B8431C&currStreakLabel=0B2B33&sideLabels=0B2B33&dates=34555C&sideNums=0B2B33&currStreakNum=0B2B33&stroke=8A6112" alt="GitHub streak card: total contributions, current streak and longest streak">
</picture>
</p>

<p align="center"><img width="100%" src="https://github.com/Anmol-Baranwal/Cool-GIFs-For-GitHub/assets/74038190/80728820-e06b-4f96-9c9e-9df46f0cc0a5" alt="Animated illustration: a laptop connected to floating screens"></p>

## <picture><img src="https://user-images.githubusercontent.com/74038190/216122065-2f028bae-25d6-4a3c-bc9f-175394ed5011.png" width="28" height="28" alt=""></picture> Contact

Open to work on multi-agent AI systems, full-stack SaaS and enterprise integrations.

**[Samiul27a@gmail.com](mailto:Samiul27a@gmail.com)**

<p>
<img src="https://user-images.githubusercontent.com/74038190/214375120-7b484054-1907-4c4d-96d9-eb76cd91ee49.gif" width="200" alt="Animated illustration: a friendly robot face">
<img src="https://user-images.githubusercontent.com/74038190/216649426-0c2ee152-84d8-4707-85c4-27a378d2f78a.gif" width="120" alt="Animated illustration: a penguin typing on a laptop">
</p>

*Build the system. Then get out of its way.*
