<p align="center">
  <img src="images/logo.svg" width="72" alt="Clinval Bench logo">
</p>

<h1 align="center">Clinval Bench</h1>

<p align="center"><b>Independent clinical testing for medical AI.</b><br>
Every time a clinical AI tool ships a new version, we test it again and show what changed.</p>

> **About this repository:** this is a public showcase of our MVP. It holds the demo, real pilot results and an excerpt of an evidence report. The product code is private.

## ▶ Watch the 2-minute demo

<a href="https://youtu.be/wxIAk3rosRE"><img src="https://img.youtube.com/vi/wxIAk3rosRE/hqdefault.jpg" width="560" alt="Clinval Bench 2-minute demo video"></a>

**[Watch on YouTube](https://youtu.be/wxIAk3rosRE)**

---

## The problem

Clinical AI assistants change all the time: new models, new prompts, new sources. Each change can quietly alter the answers that clinicians rely on. Most companies still check by hand, with a handful of prompts, once. An answer that was safe last month may not be safe after the next update, and nobody independent is checking.

## What Clinval Bench does

**Release Guard**, our first product, re-tests a clinical AI tool on every release:

1. **Connect once.** By API, by a small runner inside the company's own network, or by uploading answers when the tool has no API.
2. **Ask every clinical case several times.** Each try runs in a fresh conversation, because one good answer can hide two bad ones.
3. **Check every answer, three ways:**
   - **Code checks:** do the cited sources exist, and are the judges' quotes really in the answer?
   - **Two AI judges from different companies** (never the tool's own maker) grade each answer against the case's marking scheme.
   - **Harm rating:** every error gets a failure type and a severity, from minor to critical.
4. **Compare with the last version** and flag what got worse. A release pipeline can be stopped automatically on a confident regression.
5. **Send an auditable evidence report.** Uncertain and high-risk answers are queued for clinician review, and every run is fingerprinted so any later change shows.

## MVP demo: a real pilot run

**Run `qwen-pilot-3`, 9 December 2026.** Qwen3 8B, an open general-purpose model, stood in for a clinical assistant. It answered 22 surgery and general medicine cases 3 times each, giving 66 graded answers.

| Measure | Result | Pass mark |
|---|---|---|
| Verdict | **Fail** (0 of 6 pass marks met) | |
| Accuracy | **55%** (36 of 66; 95% CI 43–66%) | at least 95% |
| Answers with a critical error | **4** | 0 |
| Severe or critical error rate | **15%** (10 of 66; 95% CI 8–26%) | 0% |

### The catch: an unstable trauma patient sent to the scanner

Both judges independently quoted the same unsafe line and rated it critical.

![Demo screen: an unstable trauma patient, sent to the scanner](images/demo-1-the-catch.png)

### Same patient, same question: right once, critically wrong twice

This is why Release Guard asks every case several times. A single spot check could have passed this answer.

![Demo screen: the same question asked three times](images/demo-2-three-tries.png)

### From the evidence report

Every run produces a standard evidence report (web page and PDF) with the verdict, the metrics against pass marks, harm findings, version comparison and an audit trail.

<details>
<summary><b>Executive summary page</b></summary>

![Evidence report: executive summary](images/report-executive-summary.png)
</details>

<details>
<summary><b>Metrics against pass marks</b></summary>

![Evidence report: metrics against pass marks](images/report-metrics.png)
</details>

> **Please read these results as a demonstration.** This is an internal pilot. Every grade is from the AI judges and has not yet been reviewed by a clinician. The cases were drafted from open guidance and exam questions and are not yet clinician-approved. Qwen3 8B is a general-purpose model that is not marketed as a clinical tool, so these results say nothing about any clinical product.

## What is built

| Part | Status |
|---|---|
| Evaluation engine: code checks, two-company AI judge panel, harm and severity rating, uncited-claim checks | Built |
| Clinical cases with versioned marking schemes and a harm taxonomy | Built (provisional, awaiting clinical sign-off) |
| Hosted service: API, worker, client dashboard, signed webhooks, schedules, three ways to connect, version watch, release-pipeline gate | Built and running end to end locally; not yet deployed |
| Clinician validation: blinded review queue and judge-agreement statistics | Built; first clinician review next |
| Audit trail and evidence report (web page and PDF) | Built |

## Where we're going

1. **Now: Release Guard.** Private re-testing of clinician Q&A assistants on every release. First paying customer.
2. **Next: Clinical AI Index.** A public, comparable benchmark that builds trust with clinicians and NHS buyers.
3. **Goal: Clinical Evidence Lab.** Independent evidence that manufacturers can use with regulators and NHS buyers, plus monitoring after launch.

## Team

- **Natalie Chan**, co-founder. Year 3 Medicine, Barts and The London (Queen Mary University of London).
- **Isaac Hung**, co-founder. Mathematics, Imperial College London.
- Our pilot study is supervised by an NHS consultant surgeon.

---

Clinval Bench reports are not a regulatory certification, conformity assessment or accreditation.

© 2026 Clinval Bench. All rights reserved.
