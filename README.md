<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f172a,50:1e3a8a,100:0ea5e9&text=Santhosh%20Sharma&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=services%20that%20take%20events%20in%2C%20keep%20them%20consistent%2C%20serve%20them%20fast&descSize=16&descAlignY=60" alt="Santhosh Sharma" width="100%">

<a href="https://github.com/santhoshsharrma">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=0EA5E9&center=true&vCenter=true&width=700&lines=Backend+%C2%B7+Data+%C2%B7+Applied+AI;1.54+ms+p50+rank+lookups+at+1M%2B+users;Shipping+CLIs+in+Go+and+Python;CS+undergrad%2C+class+of+2027+%C2%B7+Hyderabad" alt="typing intro">
</a>

<br>

[![Portfolio](https://img.shields.io/badge/portfolio-santhoshsharrma.me-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://santhoshsharrma.me/)
[![LinkedIn](https://img.shields.io/badge/linkedin-connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/santhoshsharma)
[![Email](https://img.shields.io/badge/email-say%20hi-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:santhoshsharmapaturi@gmail.com)
[![Writing](https://img.shields.io/badge/writing-AWS%20Builder-ff9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://builder.aws.com/content/3KaTjkYGSofPpb2YpXD0ve2PKuy/hosting-a-static-website-on-aws-with-s3-and-cloudfront-without-breaking-the-bank)
[![X](https://img.shields.io/badge/X-follow-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/SanthoshShrrma)

**Open to backend, data and AI engineering internships and entry-level roles.**

</div>

---

# `$ whoami`
Hey, I'm Santhosh 👋

I'm interested in building things that make developers' lives easier — from developer tools and browser extensions to AI-powered applications and agentic systems.

| Focus | Philosophy |
|---|---|
| Developer tools & extensions | Build things that solve real problems |
| AI & agentic AI | Understand what happens under the hood |
| Product development | Keep it simple and reliable |
| Open-source projects | Ship things. Learn by building. |
| | Don't be a robot. Be human. |


---

## Developer tools I've shipped

Small, sharp, installable.

<table>
<tr>
<td width="50%" valign="top">

### 🧭 [parity](https://github.com/santhoshsharrma/parity) `Go · VS Code`
**Pre-flight check for your local dev environment.**

Catches the missing `.env` key, the dead container, the port collision and the unapplied migration in one pass, in milliseconds.

- One static binary. Zero config. `check` is read-only, `fix` never overwrites or deletes.
- `--json` and exit codes for CI. Git hook included.
- **[VS Code extension](https://marketplace.visualstudio.com/items?itemName=santhoshsharrma.parity-vscode):** live sidebar of every issue, status bar error count, click-to-jump to the exact `.env` line, one-click fixes.

```bash
go install github.com/santhoshsharrma/parity/cmd/parity@latest
code --install-extension santhoshsharrma.parity-vscode
```

</td>
<td width="50%" valign="top">

### 🔬 [Elarith](https://github.com/santhoshsharrma/elarith) `Python · PyPI`
**`git diff` for LLM prompts.**

Run the same cases against a baseline and a candidate. Word-level diffs, latency and cost deltas, and a non-zero exit when a prompt change regresses.

- Deterministic assertions. No LLM-as-judge.
- Any provider via LiteLLM.
- Markdown report for your PR.

```bash
uvx elarith run --demo
```

</td>
</tr>
</table>

---

## Featured projects

| Project | What it is | The decision that matters | Result |
|---|---|---|---|
| **[XP Engine](https://github.com/santhoshsharrma/xp-engine)** | Gamification backend: XP, streaks, live leaderboards | Correctness in the transaction layer (idempotent events + locking), not in callers | **1.54 ms** p50 rank lookups at **1M+ users** · **~918 req/s**, 0% failures over 110K+ requests *(local, k6)* |
| **[VERITAS](https://github.com/santhoshsharrma/veritas-detection-engine)** | Is this image AI-generated? | Deterministic fusion layer: the LLM explains the verdict, never decides it | **98.4%** accuracy, **0.9985** ROC-AUC on CIFAKE. Weak transfer to Midjourney/GAN, stated in the README |
| **[Orpheus](https://github.com/santhoshsharrma/orpheus-flow)** · [live](https://orpheus-flow.lovable.app) | Speak naturally, get clean emails and notes | Prompt forbids inventing names, dates or commitments. No accounts, no stored audio | Streaming transcribe + rewrite in four styles |

`Java 21` `Spring Boot` `PostgreSQL` `Redis` `Docker` `k6` · `Python` `FastAPI` `PyTorch` `ONNX` `CLIP` `LangGraph` `pgvector` · `TypeScript` `React 19` `Vitest`

---

## Open source

| Repo | Contribution | Status |
|---|---|---|
| [MossabArektout/archetype-py](https://github.com/MossabArektout/archetype-py) | `archetype check --rule NAME`: repeatable rule filter, unknown-name error that lists valid rules, tests, docs, changelog ([#190](https://github.com/MossabArektout/archetype-py/pull/190), closes #187) | Merged |
| [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide) | Docs: added the missing Chapter 4 symbols to the notation table and checked each meaning and unit against the equations and the controller source. Verified with a clean Sphinx build ([#564](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/564), closes #561) | Merged |
| [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide) | Tests: unit test for one GNSS update of the EKF localizer with the Kalman gain, estimate and covariance derived by hand. Checked that it fails when R is removed from the innovation covariance ([#657](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/657), closes #614) | Merged |
---

## Try my tools in 10 seconds

```bash
# prompt regression diff, no API keys
uvx elarith run --demo

# is my local env drifted?
go install github.com/santhoshsharrma/parity/cmd/parity@latest && parity check
```

---

## Recent activity

<!--START_SECTION:activity-->
1. 🎉 Merged PR [#657](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/657) in [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
2. 💪 Opened PR [#657](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/657) in [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
3. 🗣 Commented on [#614](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/issues/614#issuecomment-7869341664) in [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
4. 🗣 Commented on [#564](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/564#issuecomment-7869332954) in [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
5. 🎉 Merged PR [#564](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/564) in [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
6. 🗣 Commented on [#190](https://github.com/MossabArektout/archetype-py/pull/190#issuecomment-7832116497) in [MossabArektout/archetype-py](https://github.com/MossabArektout/archetype-py)
<!--END_SECTION:activity-->

---

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,fastapi,pytorch,sklearn,pandas,numpy,postgres,mysql,redis,go,java,spring,docker,aws,linux,git,githubactions,react,ts,html,css&theme=dark&perline=11" alt="Python, FastAPI, PyTorch, scikit-learn, pandas, NumPy, PostgreSQL, MySQL, Redis, Go, Java, Spring, Docker, AWS, Linux, Git, GitHub Actions, React, TypeScript, HTML, CSS">

</div>

---

## Contribution city

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-gitblock.svg">
  <img alt="3D contribution city" src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%">
</picture>


</div>

---

## Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=santhoshsharrma&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="stats">
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=santhoshsharrma&layout=compact&theme=tokyonight&hide_border=true" alt="top languages">

<br>

<img src="https://streak-stats.demolab.com?user=santhoshsharrma&theme=tokyonight&hide_border=true" alt="streak">

</div>

---

## Recognition & writing

- 🥈 **2nd place, Best Project Award.** Led a 3-member team among 40 teams (top 5%)
- 📄 **Published research:** [*Startup financial funding and investment insights*](https://ijdim.com/journal/index.php/ijdim/article/view/1412/1345), Sep 2026
- ✍️ [Hosting a Static Website on AWS with S3 and CloudFront, Without Breaking the Bank](https://builder.aws.com/content/3KaTjkYGSofPpb2YpXD0ve2PKuy/hosting-a-static-website-on-aws-with-s3-and-cloudfront-without-breaking-the-bank), AWS Builder Center

---

<div align="center">

**Hiring for backend, data or AI?** → [santhoshsharmapaturi@gmail.com](mailto:santhoshsharmapaturi@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:0ea5e9,100:0f172a&section=footer" width="100%" alt="">

</div>
