![AI Sales Research Assistant (Multi-Agent)](signalbrief.svg)

<p align="center"><strong>Khandoker Nasrin Ismet Ara</strong> · Per Scholas · AI Prompt Engineering</p>
<p align="center"><a href="#quick-start">Run locally</a> &nbsp; · &nbsp; <a href="outputs/report_corporate_target_com_20261210_1346_rebuilt.md">Read a sample brief</a> &nbsp; · &nbsp; <a href="docs/TECHNICAL_DOCUMENTATION.md">Technical guide</a> &nbsp; · &nbsp; <a href="https://nasrin-sales-research.streamlit.app">Original live demo</a></p>

## What should I ask in the first meeting?

The **AI Sales Research Assistant (Multi-Agent)** helps a sales rep prepare for a conversation with a new account. Enter a product, prospect website, category, competitor URLs, value proposition and buyer role. The app turns public research into a downloadable brief with source IDs and discovery questions.

**An example from the Target brief** · A 2021 announcement described Target’s choice of Teradata Vantage on AWS. That tells us what Target chose at the time. A good opening question would be *“How has your analytics platform changed since that rollout?”*

| Account | Read the brief | Inspect the research |
| --- | --- | --- |
| Target | [Reviewed brief](outputs/report_corporate_target_com_20261210_1346_rebuilt.md) | [Evidence view](docs/screenshots/05_target_evidence_tab.jpg) |
| Capital One | [Reviewed brief](outputs/report_www_capitalone_com_20261210_1411_reviewed.md) | [Claim review](docs/screenshots/13_capitalone_claims_tab.jpg) |

The hosted demo and screenshots show the [original CAP 931 project](https://github.com/ismet60/Khandoker_Nasrin_Ismet_Ara_CAP_931). Run this edition locally to see the redesigned interface.

## Quick start

Install [uv](https://docs.astral.sh/uv/) and Git, then run these commands.

```shell
git clone https://github.com/ismet60/ai-sales-research-assistant-multi-agent.git
cd ai-sales-research-assistant-multi-agent
uv sync
uv run python -m streamlit run app.py
```

Open [localhost:8501](http://localhost:8501). Keep **Offline demo** selected, leave the form empty and click **Generate sales report**. The fictional example runs without an API key. Open the evidence and claims tabs to see why a claim might need review.

## How the research works

```mermaid
flowchart TD
    A[Validate six inputs] --> B[Strategy research] & C[Technology research] & D[Competitor research]
    B & C & D --> E[Check claims against sources]
    E --> F[Draft the account brief]
    F --> G[Review evidence and export]
```

The verifier compares key terms and quotations with retrieved text. A match can still refer to the wrong company or an outdated product. Check dates, names and source links before using a claim in a meeting.

## Live mode setup

```shell
cp .env.example .env
```

Edit `.env`:

```dotenv
GROQ_API_KEY=your_key_from_console.groq.com/keys
GROQ_MODEL=openai/gpt-oss-20b
TAVILY_API_KEY=            # optional; empty = DuckDuckGo search
SEC_USER_AGENT=Your Name your.email@example.com
```

```shell
uv run python test_connection.py      # checks chat + tool calling
uv run python -m streamlit run app.py  # choose "Live research"
```

Command-line run without the UI (saves the report and an evidence pack in `outputs/`):

```shell
uv run python -m nasrin_ismet_capstone.evaluate run eval/account_1.json
```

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

## Tests and evaluation

```shell
uv run python -m unittest discover -s tests -v
```

The 41 offline tests cover input validation, SSRF blocking, HTML extraction, stable
source IDs, tool failures, budgets, verifier accept/review/reject, invented sources and leaders,
citation clean-up, report sections, .docx export, and a **full live-pipeline integration test** that
runs the real LangChain agent graphs with a scripted model and mocked web pages.

Model and prompt comparison on the **same evidence**:

```shell
uv run python -m nasrin_ismet_capstone.evaluate run eval/account_1.json
uv run python -m nasrin_ismet_capstone.evaluate compare outputs/evidence_<name>.json \
    --models openai/gpt-oss-20b openai/gpt-oss-120b
```

`compare` runs the constrained writer prompt on each model plus the baseline prompt
("Tell me about this company") and saves a scored table in `outputs/experiments_<time>.md`.
Test accounts are in `eval/`: a normal account, a second industry, and a missing-data case.

## Project layout

```text
ai-sales-research-assistant-multi-agent/
├── app.py                         Streamlit UI
├── test_connection.py             Groq chat + tool-calling check
├── eval/                          Test-account inputs
├── outputs/                       Generated reports, evidence packs, experiments (git-ignored except demo)
├── docs/
│   ├── TECHNICAL_DOCUMENTATION.md Draft for the Per Scholas template
│   └── LEARNER_CHECKLIST.md
├── src/nasrin_ismet_capstone/
│   ├── models.py                  Inputs + JSON hand-off contract (Pydantic)
│   ├── safety.py                  URL / SSRF checks
│   ├── tools.py                   Evidence store, web_search, fetch_page, sec_filings
│   ├── prompts.py                 Specialist, writer and baseline prompts
│   ├── agents.py                  LangChain agent definitions
│   ├── verify.py                  Deterministic verification
│   ├── report.py                  Sections, Sources table, .docx export
│   ├── workflow.py                Controller + offline demo
│   ├── evaluate.py                CLI runs and experiments
│   └── config.py                  Groq configuration
└── tests/test_mvp.py
```

## Known limitations

* Sites that need JavaScript or block bots return little text; the agent is told to try other sources.
* The verifier checks that sources **support** claims by key-term overlap and quotes; it cannot
  prove a claim is true. A human must review the brief before a meeting.
* DuckDuckGo search can be rate-limited; a Tavily key gives more reliable results.
* SEC filings cover US public companies only; private companies show "not a SEC filer".

## References

[GroqCloud docs](https://console.groq.com/docs/overview) ·
[Groq models](https://console.groq.com/docs/models) ·
[LangChain agents](https://docs.langchain.com/oss/python/langchain/agents) ·
[LangChain Groq](https://docs.langchain.com/oss/python/integrations/chat/groq) ·
[SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) ·
[Streamlit docs](https://docs.streamlit.io/) · [uv](https://docs.astral.sh/uv/)
