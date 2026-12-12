<div align="center">

<img src="./assets/banner.svg" alt="Santhosh Sharma" width="100%" />

# Santhosh Sharma

**I build backend systems that hold up under load, and prove it with numbers.**

Backend · Data · AI &nbsp;|&nbsp; CS undergrad, class of 2027 &nbsp;|&nbsp; Hyderabad, India

[Portfolio](https://santhoshsharrma.me/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/santhoshsharma) &nbsp;·&nbsp; [Email](mailto:santhoshsharmapaturi@gmail.com) &nbsp;·&nbsp; [Writing](https://builder.aws.com/content/3KaTjkYGSofPpb2YpXD0ve2PKuy/hosting-a-static-website-on-aws-with-s3-and-cloudfront-without-breaking-the-bank)

</div>

---

## About

I started in data science and moved toward the systems underneath it: services that take events in, keep them consistent, and serve them fast. That is where I want to work, across backend, data engineering and applied AI.

How I work:

- **I own the whole path.** Design, implementation, tests, load tests, deployment, README.
- **I make the trade-off explicit.** Every project below lists the call I made and what it cost.
- **I report results as measured.** Local numbers are labelled local. Weak results are published, not buried.

---

## Skills
 
| Area | Tools |
|---|---|
| **Languages** | Python, Java, SQL |
| **Frameworks** | Spring Boot, FastAPI, REST API |
| **Databases** | PostgreSQL, Redis, MySQL, pgvector |
| **AI / ML** | PyTorch, ONNX Runtime, CLIP, scikit-learn, LangGraph, pandas, numPy |
| **DevOps & Cloud** | AWS (S3, CloudFront), Docker, Linux, Git |
| **Testing** | JUnit 5, Pytest, Vitest, k6 |
| **Frontend** | React, TypeScript, HTML, CSS |
---

## Featured Projects

### 1. [XP Engine](https://github.com/santhoshsharrma/xp-engine) &nbsp;·&nbsp; Backend
*Gamification backend: XP, daily streaks, real-time leaderboards.*

- **Problem:** concurrent requests can double-award XP or overwrite each other's updates.
- **Decision:** enforce correctness in the transaction layer (idempotent event processing plus transaction-level locking) instead of trusting callers to behave.
- **Result:** **1.54 ms** p50 rank lookups at **1M+ users**. **~918 req/s** with **0% failures** over **110K+ requests** *(local, k6)*.

`Java 21` `Spring Boot` `PostgreSQL` `Redis` `Docker` `JDBC` `JUnit 5` `k6`

### 2. [Orpheus](https://github.com/santhoshsharrma/orpheus-flow) &nbsp;·&nbsp; [Live](https://orpheus-flow.lovable.app) &nbsp;·&nbsp; AI Engineering
*Speak naturally, get clean emails, notes and messages.*

- **Problem:** people think out loud. Raw transcripts are full of fillers and self-corrections ("Thursday, actually Friday").
- **Decisions:** the rewrite prompt forbids inventing names, dates or commitments, so output stays faithful. AI calls run only in server routes, so keys never reach the browser. No accounts and no stored audio, by design.
- **Result:** streaming transcription and rewrite in four styles, with explicit handling for rate limits, oversized audio and denied mic permission.

`TypeScript` `React 19` `TanStack Start` `Vercel AI SDK` `Vitest`

### 3. [VERITAS Detection Engine](https://github.com/santhoshsharrma/veritas-detection-engine) &nbsp;·&nbsp; AI Engineering
*Research prototype: is this image AI-generated?*

- **Problem:** detectors that score well on one dataset often fail on unseen generators.
- **Decisions:** two selectable detectors (EfficientNet-B0 on ONNX Runtime, CLIP ViT-L/14 with a trained head) instead of an unvalidated ensemble. A deterministic fusion layer, so the LLM explains the verdict and never decides it.
- **Result:** **98.4% accuracy, 0.9985 ROC-AUC** on 20K CIFAKE test images. Transfer to Midjourney and GAN images is weak, and the README says so. 50 tests, Ruff clean.

`Python` `FastAPI` `PyTorch` `ONNX Runtime` `CLIP` `LangGraph` `pgvector` `Docker`

---

## More Work

### Mini Projects

| Project | What I built and decided | Stack |
|---|---|---|
| [**Java Image Crawler**](https://github.com/santhoshsharrma/java-image-crawler) | Concurrent crawler with no framework. Fixed pool of 5 threads to keep load on target sites bounded | `Java` `HttpClient` `JSoup` |
| [**LinkedIn Networking Tracker**](https://github.com/santhoshsharrma/linkedin-networking-engine) · [Live](https://linkedin-networking-engine.vercel.app/) | Outreach tracker with daily goals, follow-up prompts and accept-rate analytics. No backend, no tracking, no scraping, by design. Data stays in the browser | `JavaScript` `Vercel` |

### Data Science & Analytics

| Project | What I built and decided | Stack |
|---|---|---|
| [**Startup Fund Intelligence**](https://github.com/santhoshsharrma/startupfundinganalysis) · [Live](https://startupfunding-analysis.vercel.app/) | One dashboard over 500 funding records and 6 dimensions: filters, KPI aggregation, sortable deals | `React` `Vite` `Recharts` |
| [**CORRLY**](https://github.com/santhoshsharrma/correlation-matrix-analyzer) · [Live](https://santhoshsharrma.github.io/correlation-matrix-analyzer/) | Correlation analysis cut from 7 manual steps to 2 (71.4%), with high-correlation detection and AI-assisted reports | `JavaScript` `Statistics` |
| [**Titanic Survival**](https://www.kaggle.com/code/theodorossantos/titanic-who-survived-and-why) | 82% accuracy from correlation-guided feature engineering and a Random Forest | `Python` `scikit-learn` |

---

## Writing

- [Hosting a Static Website on AWS with S3 and CloudFront, Without Breaking the Bank](https://builder.aws.com/content/3KaTjkYGSofPpb2YpXD0ve2PKuy/hosting-a-static-website-on-aws-with-s3-and-cloudfront-without-breaking-the-bank) · AWS Builder Center

## Recognition

- **2nd Place, Best Project Award.** Led a 3-member team among 40 teams (top 5%)
- **Published research:** [*Startup financial funding and investment insights*](https://ijdim.com/journal/index.php/ijdim/article/view/1412/1345), ijdim.com, Sep 2026

---

## Contact

Open to backend, data and AI engineering internships and entry-level roles.

[santhoshsharmapaturi@gmail.com](mailto:santhoshsharmapaturi@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/santhoshsharma) &nbsp;·&nbsp; [Portfolio](https://santhoshsharrma.me/)
