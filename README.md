<h1 align="center">Hi, I'm Rahul Paul</h1>

<p align="center">
  <b>Final-year Computer Science (Cyber Security) student</b> who builds software and keeps it running:<br>
  <b>backend services</b>, <b>production web apps</b>, <b>ML systems</b> and <b>security tooling</b>, deployed, monitored and tested.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rahul-paul-554225251/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://leetcode.com/u/rahul_paul07/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"></a>
  <a href="mailto:rpaul1b78@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://rahulpaul-07.github.io"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
</p>

---

## About me

- B.E. in **Computer Science & Engineering (Cyber Security)** at **MS Ramaiah Institute of Technology**, Bengaluru. CGPA **9.52 / 10**, graduating 2027.
- **Project Intern, Samsung R&D Institute India (PRISM)**, Dec 2025 to Apr 2026: shrank a 260M-parameter vision-language captioning model into a **146 MB on-device build** (6.8x smaller).
- I run my own services in production: a **Linux server on Azure** I set up myself (Docker, Caddy, SSH), plus apps where I have caught real outages, added alerting and failover, and written the postmortems.
- **LeetCode Knight**, max contest rating **1858** (top 6.13% globally).
- Available for a full-time internship from **January 2027**.

---

## Featured Projects

### [Saathi: live voice interpreter for delivery directions](https://github.com/rahulpaul-07/saathi)
A customer speaks directions in one Indian language; the delivery rider hears them in another, with the gate, floor, cross, block and landmark pulled out as large chips taken from the customer's own words.

- **10 Indian languages, any pair either way.** Speech-to-text, fact extraction, local IndicTrans2 translation with numbers and address words protected, then every fact is checked before text-to-speech. No hosted LLM.
- **Self-hosted on an Azure Linux VM** behind a Caddy HTTPS reverse proxy, in Docker. Built for public traffic: per-IP and per-room rate limits, a daily API-spend budget saved to disk, a kill switch, and a zero-API-call guided demo.
- Protecting numbers and adding a fact-checked fallback raised **fact recall from 0.70 to 0.85**; character error rate **0.067** on 100 real-speech clips; **median 2.9 s / p95 4.0 s** per turn (local GPU).
- A live test with a native Kannada speaker found 7 problems; the worst (numbers garbled in translation) was **fixed and redeployed the next day**.
- **Python · FastAPI · PyTorch · IndicTrans2 · TypeScript · Docker · Caddy · Azure · Playwright · GitHub Actions**
- **[Live site](https://saathi.indiasouthcentral.cloudapp.azure.com)** · **[Demo video](https://youtu.be/SPwJ9-t3WUc)**

### [CourseAI: Smart Course Generator](https://github.com/rahulpaul-07/smart-course-generator)
Turns one sentence into a structured course, streamed lesson by lesson, with quizzes, flashcards, a per-lesson tutor and scored mock interviews. Most of the code is about what happens when the model is slow, wrong or down.

- **Caught a production outage from the live status endpoint: 0 successful AI calls in 24 hours** while CI was green. Two hardcoded models had been retired and another provider timed out at 20 s. Model IDs and timeouts now live in config, so a retired model no longer needs a redeploy.
- The status page had shown the dead provider as healthy; it now reports **per-model health and alerts** for failing or misconfigured models. Every incident is written up postmortem-style in a public audit.
- **Failover across Gemini, Groq and OpenRouter** with retries, backoff and per-provider circuit breakers, so an upstream outage degrades the response instead of failing it.
- **5-job CI pipeline**: unit and integration tests, Playwright end-to-end tests against the real API, an LLM-as-judge eval gate, and an **autocannon load test that fails the build on any error or a p99 over 250 ms**.
- **React · TypeScript · Node.js · Express · MongoDB · SSE · Zod · Jest · Playwright · autocannon · GitHub Actions**
- **[Live demo](https://smart-course-generator.vercel.app/)**

### [Three-Way Payment Reconciliation Engine](https://github.com/rahulpaul-07/Three-Way-Financial-Reconciliation-Engine)
Reconciles a merchant's order ledger against the payment gateway's report and the bank statement: three systems recording the same money that never agree.

- Tiered deterministic matchers resolve **90.8% of 141 entities at 100% accuracy** across 14 defect classes; every unresolved record lands in an exception report with its reason, so nothing is silently dropped.
- **Hungarian algorithm implemented from scratch** for contested matches, verified against brute force on 300 test cases, behind rules for paise-exact money, MDR fees and T+1 settlement. Cost scales linearly up to 5,022 entities.
- Served as **one Docker container** behind a versioned REST API with per-client rate limits. Traced a 22 s cold start to a keep-alive cron that GitHub ran every 2 to 7 hours instead of every 10 minutes, and closed a rate-limit bypass through a spoofed `X-Forwarded-For` header.
- **179 + 393 tests in a 7-job CI pipeline**; one job fails the build if accuracy drops, another runs with no model configured to test graceful degradation.
- **Python · FastAPI · Uvicorn · pytest · Docker · React · TypeScript · GitHub Actions · Render**
- **[Live dashboard](https://rahulpaul-07.github.io/Three-Way-Financial-Reconciliation-Engine/)** · **[Five-minute walkthrough](https://youtu.be/NjFKpmBX1Zk)**

### [Sentinel: an AppSec agent that proves its findings](https://github.com/rahulpaul-07/Sentinel-Autonomous-AppSec-Agent)
An LLM proposes vulnerabilities; Sentinel counts one only after an exploit has run against the real code in a locked-down Docker sandbox **and a line tracer confirms the reported line executed**. Each fix is verified by replaying the exploit that proved the bug.

- Sandbox with no network, read-only root, all capabilities dropped and an unprivileged user; a static reachability gate runs before any model call.
- A self-audit found and fixed a critical flaw where an exploit could forge its own proof, plus report-XSS and prompt-injection issues, each pinned by a regression test.
- **340 offline + 15 Docker tests**; SARIF 2.1.0 output and `--fail-on` for CI; any model through LiteLLM.
- **Python · LiteLLM · Docker · AST taint analysis · pytest · GitHub Actions**
- **[Project page](https://rahulpaul-07.github.io/Sentinel-Autonomous-AppSec-Agent/)** · **[Sample report](https://rahulpaul-07.github.io/Sentinel-Autonomous-AppSec-Agent/sample-report.html)**

### [DNSentinel: DNS threat detection platform](https://github.com/rahulpaul-07/dns-sentinel)
Detects DGA domains, DNS tunnelling and exfiltration, from sensor to analyst dashboard, with SOAR-style containment and a human in the loop. Co-built with Utkarsh Dubey.

- FastAPI service with 21 REST endpoints and **SSE live streaming** to a React dashboard, deployed with Docker Compose behind nginx. The health probe returns 503 when the database degrades, and containment rules auto-expire after 24 h so a false positive cannot wedge the network.
- Traced a flood of false positives to the default decision threshold rather than the features: recalibrating to a 5% false-positive budget cut them **from 407 to 21 with recall unchanged** on a cross-dataset test.
- **Python · FastAPI · SQLAlchemy · React · scikit-learn · Docker Compose · nginx · pytest · CodeQL**
- **[Live demo](https://dns-sentinel.vercel.app)**

### [Rubik's Cube Studio](https://github.com/rahulpaul-07/rubiks-cube-studio)
Scan a real cube with your webcam, verify the colours, and watch a hand-written Kociemba two-phase solver drive an animated 3D solution.

- Solver written from scratch (cubie model, coordinates, pruning tables, IDA\* search) in a Web Worker: **~20.6 moves** on average, correct on **1,500+ random cubes** against an independent engine.
- **TypeScript · Three.js · Vite · Playwright** · **[Live demo](https://rubiks-cube-studio.vercel.app)**

### [Autonomous Choke Controller](https://github.com/rahulpaul-07/autonomous-choke-controller)
A constrained model predictive controller for the production choke on an oil well, written for Honeywell Campus Connect (hackathon round 2).

- **0 constraint violations** across 30 nominal runs and **+5.6% oil** over a cautious operator; a conventional PI controller violates on 69% of intervals.
- **Python · MPC · FastAPI · Streamlit** · **[Try it in the browser](https://autonomous-choke-controller-v1.streamlit.app)**

---

## Research

- **EmoCapNet** (Samsung PRISM): continuous emotion control for image captioning. Co-author; submitted to **ICASSP 2027**, under review. I built and ran its evaluation across four LLM judges (17 to 45% lower error than discrete control).
- **Springer Nature** book chapter (2026), co-author: [*Applications of Quantum Computing for Internet of Things*](https://link.springer.com/chapter/10.1007/978-981-95-6276-3_3).

---

## Tech

**Languages**: Python, C++, TypeScript, JavaScript, SQL, Bash<br>
**Infrastructure & reliability**: Linux, Docker, Docker Compose, Caddy, nginx, Azure (VM), GitHub Actions, monitoring and alerting, load testing<br>
**Backend & web**: FastAPI, Node.js, Express, React, MongoDB, SQLite, REST APIs<br>
**ML**: PyTorch, scikit-learn, Hugging Face Transformers, SHAP<br>
**Testing**: pytest, Jest, Vitest, Playwright<br>
**Foundations**: Data Structures & Algorithms (C++), Operating Systems, Computer Networks, Distributed Systems, DBMS, OOP

---

<p align="center">
  <img src="https://leetcard.jacoblin.cool/rahul_paul07?theme=dark&font=Baloo%20Da&ext=heatmap" alt="LeetCode stats">
</p>

---

<p align="center">
  Open to software engineering and SRE internships from January 2027. The fastest way to reach me is <a href="mailto:rpaul1b78@gmail.com">email</a>.
</p>
