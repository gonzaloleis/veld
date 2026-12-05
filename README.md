<p align="center">
  <img src="docs/media/banner.png" alt="Veld — Finally, an auditor that audits." width="100%">
</p>

<p align="center">
  <b>AI compliance auditing for aerospace security documentation.</b><br>
  Veld reads every document, flags what breaks EASA Part-IS with proof attached, and leaves the final call to a person.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-agents-1C3C3C">
  <img alt="Azure OpenAI" src="https://img.shields.io/badge/Azure%20OpenAI-chat%20%26%20vision-0078D4?logo=microsoftazure&logoColor=white">
  <img alt="Azure AI Document Intelligence" src="https://img.shields.io/badge/Azure%20AI-Document%20Intelligence-0078D4?logo=microsoftazure&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/tests-1249%20passing-2EA44F">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-lightgrey">
</p>

<p align="center">
  <b>IndesIA Hack 2026</b> · Airbus Defence and Space challenge · ETSIT-UPM, Madrid · 25–27 Nov 2026
</p>

---

<p align="center">
  <a href="https://youtu.be/h44tuLqmMTo"><img src="docs/media/teaser.gif" alt="Veld demo" width="85%"></a><br>
  <sub><a href="https://youtu.be/h44tuLqmMTo">▶ Watch the 1-minute demo on YouTube</a></sub>
</p>

## Results

Scored by the organizers on a **hidden test set** — documents Veld had never seen, run once, unattended.

| F1 | Precision | Recall | Correct Part-IS clause | 75 PDFs audited in |
| :---: | :---: | :---: | :---: | :---: |
| **0.843** | **95.9 %** | **75.2 %** | **94 %** | **~5 min** |

> *"One of the most precise solutions in the challenge. It generalizes well."* — organizers' feedback after the hidden test

Airbus's reference for the challenge was F1 ≥ 0.80. 96 of every 100 findings Veld raises are real defects, which is what matters when an auditor has to trust the tool.

## The problem

**EASA Part-IS** (Regulation 2023/203), the European rule for information security in aviation, has applied to design and production organizations since October 2025, and to the rest of the sector since February 2026. Checking that a security documentation set actually complies is still done by hand: hundreds of pages of policies, procedures, specifications and operational records, cross-checked against the regulation, the corporate standard and each other. It is slow and tedious, and errors are easy to miss. A large aerospace company can have around 5,000 of these documents.

The challenge corpus: **75 PDFs (~570 pages, 11 document families)** from *NIMBUS Aerospace*, a fictional drone operator, with defects planted in prose, tables, diagrams and **scanned pages**. Five defect types: *non-compliant, inconsistency, missing coverage, incorrect traceability* and *unverifiable*.

## How it works

Three ideas drive the design:

- **What can be calculated, code calculates.** Deadlines, dates, risk scores and cross-register checks are deterministic Python rules. The LLM never does arithmetic.
- **What needs interpretation, AI reads.** An LLM auditor judges each requirement against the 13 Part-IS points; a vision model reads diagrams.
- **What needs deciding, a person decides.** Nothing is approved in anyone's name. Every finding waits for a human reviewer.

Every finding carries its exact location (`C2L-SEC-025 (§6.4)`, `Table 3 (§5), R-17`), the literal evidence and the clause it breaks. **No citation is trusted until code finds it in the original text.**

```mermaid
flowchart LR
    PDF[("75 PDFs")] --> EX["Extractor<br/>prose, tables, figures, OCR"]
    EX --> HE["Health check<br/>green / amber / red per document"]
    HE --> AU["LLM auditor<br/>Part-IS + corporate standard"]
    AU --> FI["Vision<br/>diagrams vs. text"]
    FI --> RU["Rules engine<br/>deadlines, cross-checks, values"]
    RU --> TR["Traceability<br/>every quote verified in code"]
    TR --> CR["Critic<br/>precision filter"]
    CR -.->|"doubtful findings"| AU
    CR --> HR["Human review<br/>Veld web app"]
    HR --> OUT[("Findings CSV<br/>+ HTML report")]
```

The pipeline is a **LangGraph** graph whose nodes exchange **Pydantic** objects, never free text. Thresholds come from the corporate standard at runtime, so nothing is tied to a specific document. A failing stage is logged and the audit carries on: a valid output is always written.

## Veld, the review app

The web app where an auditor goes through the findings. It was designed for an organization of thousands of users with very different profiles: visual, simple and usable without any training.

| Overview | Finding review |
| :---: | :---: |
| <img src="docs/img/rediseno/despues-inicio.png" alt="Veld overview"> | <img src="docs/img/rediseno/despues-avisos.png" alt="Veld finding review"> |

- **Start where it matters:** findings by type and severity, which documents to look at first, and a Part-IS coverage strip showing which clauses nobody covers.
- **Evidence in context:** the requirement highlighted inside its section of the document, with every quote marked *verified in the original* once code has found it.
- **AI assistant, grounded:** *Explain it simply* and *Draft the fix*, using only the evidence of that finding (Azure OpenAI, Pydantic-validated output).
- **Fast decisions:** approve, correct or reject with the keyboard (A / C / R, U to undo). Each decision is signed and exported as the final deliverable.
- **Health light per document:** if a PDF was hard to read, Veld says so instead of pretending it complies.
- **Light and dark themes**, no external libraries, works offline.

## Built to be trusted

A tool that audits cybersecurity documentation cannot be the weak link. Design measures tested during the hackathon:

- **Prompt injection hidden in PDFs:** detected all **9 of 9** techniques tested (white-on-white text, invisible or tiny text, off-page content, Unicode tricks, metadata and annotations), with no false alarms.
- **CSV formula injection:** cells sanitized before writing.
- **Tamper-evident review log:** each decision chained to the previous one with SHA-256.
- **Review app hardening:** 24 of 24 attacks on the web app blocked. It only answers its own page (host, origin and content-type checks).

These are design measures, not a substitute for an independent penetration test before production.

## Scale and cost

- **~5 min** for the 75 PDFs from a cold start, measured on the hidden test run.
- **~5 h for 5,000 documents** with the current setup (estimate): document by document, 8 parallel LLM calls, and a cache so only what changes is paid for again.
- **≤ €0.10 per document** (estimate).

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # Azure keys; not needed for the demo, the tests or the rules

python -m pytest -q               # 1249 tests, no network or keys needed
python -m src.grafo --demo        # end-to-end pipeline on the bundled fixtures
python -m web.servidor            # Veld at http://127.0.0.1:8000
```

To browse Veld with no setup at all, open `web/index.html` in a browser: it runs on demo data.

The challenge documents belong to the organizers and are **not included**. With them in `datos/`, a full audit is `python -m src.grafo datos/corpus`. The detailed technical guide is in Spanish: [docs/README.es.md](docs/README.es.md).

| Path | What's inside |
| --- | --- |
| `src/agentes/` | Extractor, health check, LLM auditor, vision, rules engine, traceability, critic |
| `src/grafo.py` | LangGraph orchestration and CLI |
| `src/esquemas.py` | Pydantic data contract |
| `web/` | Veld: review app and its standard-library Python server |
| `app.py` | Alternative Streamlit review panel |
| `evaluacion/` | Scoring against the official kit |
| `docs/` | Technical guide, API contract, design decisions and project report (Spanish) |

## Team

Built in three days by five telecommunications engineering students at Universidad Politécnica de Madrid.

| | Role |
| --- | --- |
| **Gonzalo Leis Varela** | Deterministic rules engine and record cross-checks · Veld product and visual design, first version of the web app, AI assistant and frontend–backend API contract · Pitch deck, demo video and the pitch to the Airbus jury |
| **Francisco Martínez Ortiz** | LangGraph orchestration, traceability, critic, human review, Streamlit panel and HTML report · Veld audit workflow · Integration lead |
| **Nicolás Hernández Martín** | Regulation loader and LLM auditor · Veld AI assistant |
| **Hugo Valea** | PDF extraction, tables and OCR · Corporate standard and document list parsing · Supplier declarations, cross-checks and document health |
| **Jose Carlos Tenreiro** | Evaluation with the official kit and figure vision · Security hardening · Frontend–backend integration · Project report |

This repository is a copy of the team's repository, [nicoheernandez/Veld-Reto-Airbus](https://github.com/nicoheernandez/Veld-Reto-Airbus), with its full commit history.

## Acknowledgements

Thanks to the IndesIA Hack 2026 organizers and to the Airbus Defence and Space mentors for the challenge and their feedback. NIMBUS Aerospace and its documents are fictional, created for the challenge. This project is not affiliated with or endorsed by Airbus.

## License

[MIT](LICENSE) © 2026 Veld team – IndesIA Hack 2026
