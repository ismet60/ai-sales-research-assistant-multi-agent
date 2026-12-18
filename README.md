![AI Sales Research Assistant (Multi-Agent)](signalbrief.svg)

<p align="center"><strong>Khandoker Nasrin Ismet Ara</strong> · Per Scholas · AI Prompt Engineering</p>
<p align="center"><a href="#quick-start">Run locally</a> &nbsp; · &nbsp; <a href="outputs/report_corporate_target_com_20261210_1346_rebuilt.md">Read a sample brief</a> &nbsp; · &nbsp; <a href="docs/TECHNICAL_DOCUMENTATION.md">Technical guide</a> &nbsp; · &nbsp; <a href="https://nasrin-sales-research.streamlit.app">Original live demo</a></p>

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_app-E44444?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-Groq-106659?style=flat-square)
![Offline demo](https://img.shields.io/badge/Offline_demo-No_API_key-147967?style=flat-square)

# AI Sales Research Assistant (Multi-Agent)

**What would you ask Target’s data team in a first meeting?** A 2021 announcement described Target’s choice of Teradata Vantage on AWS. Before assuming the same setup is still in place, ask *“Which workloads have moved since that rollout, and what drove those decisions?”*

In this lab you’ll generate a six-section sales brief, trace a claim to its source and turn uncertainty into a discovery question. Start with the fictional demo or explore the two reviewed accounts directly on GitHub.

| Account | Meeting brief | Evidence pack | What to check |
| --- | --- | --- | --- |
| Target | [Read the brief](outputs/report_corporate_target_com_20261210_1346_rebuilt.md) | [Source data](outputs/evidence_corporate_target_com_20261210_1346.json) | [Dates and company names](docs/screenshots/05_target_evidence_tab.jpg) |
| Capital One | [Read the brief](outputs/report_www_capitalone_com_20261210_1411_reviewed.md) | [Source data](outputs/evidence_www_capitalone_com_20261210_1411.json) | [Financial claims](docs/screenshots/13_capitalone_claims_tab.jpg) |

The hosted demo and screenshots come from the [original CAP 931 submission](https://github.com/ismet60/Khandoker_Nasrin_Ismet_Ara_CAP_931). Run this edition locally for the redesigned interface.

## What you will learn

| Path | What you will do | What you need |
| --- | --- | --- |
| [Review a report](docs/LEARNER_CHECKLIST.md) | Check a historical claim and a financial figure | Browser only |
| [Run the demo](#quick-start) | Generate a brief, inspect rejected claims and export to Word | Python and uv |
| [Research an account](#step-4-set-up-live-research) | Supply six inputs and collect public sources | Internet and Groq key |
| [Compare writers](#step-6-compare-models-and-prompts) | Change one variable while holding evidence fixed | Groq model access |

## Quick start

### Step 1. Get the project

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and [Git](https://git-scm.com/downloads). In [VS Code](https://code.visualstudio.com/), select **Terminal → New Terminal**. Run each line once.

```shell
git clone https://github.com/ismet60/ai-sales-research-assistant-multi-agent.git
cd ai-sales-research-assistant-multi-agent
```

**Without Git** — select **Code → Download ZIP**, extract it, then use **File → Open Folder** in VS Code. Choose the folder containing `app.py` and `pyproject.toml`. Open a terminal there.

### Step 2. Launch Streamlit

The project supports Python 3.11–3.13. These commands use 3.12 even if your system defaults to a newer version. Initial installation needs internet access.

```shell
uv python install 3.12
uv sync --python 3.12
uv run python -m streamlit run app.py
```

Open the **Local URL** printed in the terminal, usually [localhost:8501](http://localhost:8501). Keep the terminal running. Use **Ctrl+C** to stop the server before entering more commands.

### Step 3. Generate your first brief

1. Keep **Offline demo** selected. Leave the form empty and click **Generate sales report**.
2. Open **Sales report**. Find the six numbered sections for Example Corp. Look under **Gaps and limitations** for a rejected contract claim.
3. In **Evidence (sources)**, find the three fictional records. Compare them with the three rows in **Claims & verification**. Which source would you need to confirm the Vendor A contract?
4. Open **Agent trace**. The demo uses fixed examples, so you should see no live tool calls.
5. Download the Markdown or Word report. Use the [practice worksheet and answer key](docs/LEARNER_CHECKLIST.md) to check your reasoning.

**Check your installation** by running the offline tests from the same folder.

```shell
uv run python -m unittest discover -s tests -v
```

Expect **41 tests** and **OK** for this version. The integration test uses scripted model responses and simulated web pages.

## Step 4. Set up live research

> Live calls may incur charges. Use public information only. Keep keys in your local `.env` and review generated files before committing them. Git can track reports and evidence packs in `outputs/`.

Copy `.env.example` once. Skip this step if you already have a working `.env`.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**Git Bash, macOS or Linux**

```bash
cp .env.example .env
```

Open `.env` in VS Code. Enter your [Groq key](https://console.groq.com/keys) and a tool-capable model available to your account. Set your SEC contact details for filing requests. Leave Tavily blank to use DuckDuckGo.

```dotenv
GROQ_API_KEY=replace_with_your_key
GROQ_MODEL=openai/gpt-oss-20b
TAVILY_API_KEY=
SEC_USER_AGENT=Your Name your.email@example.com
```

Run `uv run python test_connection.py`. Look for **Chat OK** and **Tool calling OK** before restarting Streamlit with `uv run python -m streamlit run app.py`.

## Step 5. Research Target

Choose **Live research** and copy the [sample inputs](eval/account_1.json) below. DataNova is an example sales scenario. Treat the seller’s promises as claims to investigate.

| Field | Example |
| --- | --- |
| Product name | DataNova Cloud Data Platform |
| Prospect company URL | https://corporate.target.com |
| Product category | Cloud data platform for analytics and AI |
| Competitor URLs, one per line | https://www.snowflake.com<br>https://www.databricks.com |
| Value proposition | Unify store, supply-chain and digital data in one governed cloud platform so analysts get trusted reports in minutes instead of days. |
| Target customer | Chief Data Officer / VP of Data and Analytics |

Click **Generate sales report**. Review warnings and open the cited pages. Confirm the organization, date and wording before keeping a claim. Download the report and the live **evidence pack (.json)** together. Repeat with [Capital One](eval/account_2.json) to explore another industry.

**Terminal alternative** — the following command starts a new live run and saves the report and evidence under `outputs/`. Skip it if you already used the form and want to avoid another call.

```shell
uv run python -m nasrin_ismet_capstone.evaluate run eval/account_1.json
```

## Step 6. Compare models and prompts

Reuse the saved Target evidence so changing web results cannot affect the comparison. This command makes three writer calls and requires access to both models.

```shell
uv run python -m nasrin_ismet_capstone.evaluate compare outputs/target_120b.json --models openai/gpt-oss-20b openai/gpt-oss-120b
```

Open the newest `experiments_*.md` summary and individual `experiment_*.md` drafts in `outputs/`. Compare your results with this **December 10, 2026** writer experiment.

| Model | Prompt | Sections | Citations | Total tokens | Seconds |
| --- | --- | ---: | ---: | ---: | ---: |
| GPT-OSS 20B | Constrained | 6/6 | 4 | 2,369 | 2.6 |
| GPT-OSS 120B | Constrained | 6/6 | 4 | 1,590 | 1.8 |
| GPT-OSS 20B | Baseline | 0/6 | 0 | 1,780 | 1.6 |

The constrained 120B writer used **779 fewer tokens (32.9%)** in this comparison. Both constrained drafts covered all six sections. One run per setting cannot establish consistent savings or factual accuracy. Use the [experiment worksheet](docs/LEARNER_CHECKLIST.md) to repeat runs, check claims independently and calculate costs from separate input and output counts.

## How the research works

```mermaid
flowchart TD
    A[Validate six inputs] --> B[Strategy research] & C[Competitor research] & D[Leadership research]
    B & C & D --> E[Screen claims against evidence]
    E --> F[Write the account brief]
    F --> G[Review sources and export]
```

The diagram shows responsibilities. The controller runs specialists in sequence. A quotation or keyword match can still refer to a different company. Check whether the passage supports the full claim.

<details>
<summary>View an example from the original Target run</summary>

![Target evidence table in the original Streamlit app](docs/screenshots/05_target_evidence_tab.jpg)

</details>

## Data sources and evidence rules

| Source | Tool | Notes |
|---|---|---|
| Prospect website, newsroom, careers, leadership pages | `fetch_page` | HTML and PDF text extraction |
| Web search | `web_search` | Tavily if `TAVILY_API_KEY` is set, otherwise DuckDuckGo |
| SEC EDGAR (10-K, 10-Q, 8-K, proxy) | `sec_filings` | Free official API; US public companies only |
| Competitor pages | `fetch_page` | Context about the competitor, not proof of a relationship |

* Every retrieved item gets a stable ID with URL, title, publication date (if the page states one),
  retrieval date, excerpt and stored text. IDs are created by Python, never by the model.
* A job posting mentioning a tool is a **signal** of requested skills, not proof of a purchase.
* Missing competitors are reported as "not found in reviewed sources", never "does not use".

## Security and boundaries

* **Read-only:** no emails, posts or external actions.
* **SSRF protection** (`safety.py`): only public http(s) hosts on ports 80/443; private, loopback,
  link-local and cloud-metadata addresses are blocked, checked again on every redirect.
* **Limits:** 15 s timeout, 5 MB download cap, 3 redirects, per-report search/fetch budgets.
* **Untrusted content:** page text is wrapped in `BEGIN/END UNTRUSTED PAGE TEXT` markers and every
  prompt says to treat it as data. Form fields with injection or unrelated requests are rejected.
* **Secrets:** only in `.env` (git-ignored). Raw provider errors are not shown in the UI.
* **Privacy:** no confidential customer data; the leadership agent excludes personal contact details.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Terminal cannot find uv or Git | Reopen VS Code after installation. Check `uv --version` and `git --version`. |
| Missing app or project file | Open the extracted folder containing both `app.py` and `pyproject.toml`. |
| Unsupported Python version | Repeat Step 2 with Python 3.12. |
| Browser does not open | Copy the exact Local URL from the running terminal. |
| Report still shows Example Corp | Select Live research and complete all six fields. |
| Missing key or tool warning | Check the filename is `.env`, verify model access and repeat the connection test. |
| Rate limit or empty sources | Wait for the provider’s retry window. Use a saved report meanwhile and record coverage gaps. |
| No JSON download | Evidence pack downloads appear only after a live run. |

## Project files

| Start here | Purpose |
| --- | --- |
| [app.py](app.py) · [Dependencies](pyproject.toml) | Interface and Python environment |
| [Workflow](src/nasrin_ismet_capstone/workflow.py) · [Prompts](src/nasrin_ismet_capstone/prompts.py) | Follow the agent sequence and inspect the instructions |
| [Tools](src/nasrin_ismet_capstone/tools.py) · [Verifier](src/nasrin_ismet_capstone/verify.py) | Trace retrieval and claim decisions |
| [Evaluation](src/nasrin_ismet_capstone/evaluate.py) · [Tests](tests/test_mvp.py) | Reproduce comparisons and inspect regression cases |
| [Technical documentation](docs/TECHNICAL_DOCUMENTATION.md) · [Worksheet](docs/LEARNER_CHECKLIST.md) | Study the original experiments and record your own results |

## References

[GroqCloud docs](https://console.groq.com/docs/overview) ·
[Groq models](https://console.groq.com/docs/models) ·
[LangChain agents](https://docs.langchain.com/oss/python/langchain/agents) ·
[LangChain Groq](https://docs.langchain.com/oss/python/integrations/chat/groq) ·
[SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) ·
[Streamlit docs](https://docs.streamlit.io/) · [uv](https://docs.astral.sh/uv/)
