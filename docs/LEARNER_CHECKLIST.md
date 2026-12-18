# Practice lab | Would you say this in a meeting?

[Return to the setup guide](../README.md#quick-start) · [Technical notes](TECHNICAL_DOCUMENTATION.md)

Use this worksheet with the offline demo and the saved reports. You can complete Parts 1–3 without a provider account. Copy the tables into your notes before opening the answer keys.

## 1. Audit Example Corp

- [ ] Generate the offline report. In **Claims & verification**, locate each statement below.
- [ ] Find the matching row in **Evidence (sources)**. If the ID is missing, record that.
- [ ] Decide what you could safely say to a buyer. Then compare your answer with the verifier’s reason.

| Statement | Source ID | Keep, qualify or remove? | Why? |
| --- | --- | --- | --- |
| Example Corp plans to modernize its data platform. | | | |
| The company is hiring for cloud data skills. | | | |
| Example Corp signed a contract with Vendor A. | | | |

<details>
<summary>Check your decisions</summary>

**S01 · Keep** the modernization plan as an announced intention. Completion would need separate evidence.

**S02 · Qualify** the hiring signal. A job listing tells you which skills the company wants. Ask which tools the team actually uses.

**S99 · Remove** the contract claim. The demo includes only S01 through S03. The rejected sentence appears under gaps so you can audit the decision.

</details>

## 2. Prepare a Target discovery question

Read the [reviewed Target brief](../outputs/report_corporate_target_com_20261210_1346_rebuilt.md). Search for **Teradata** and trace the citation to the [matching evidence pack](../outputs/evidence_corporate_target_com_20261210_1346.json). For a large JSON file, download it and search in VS Code.

- [ ] Record the publisher, publication year, organization and exact action described.
- [ ] Rewrite “Target currently runs all analytics on Teradata” using only the supported details.
- [ ] Turn the uncertainty into one open question.

<details>
<summary>See a sample meeting note</summary>

A 2021 announcement described Target’s choice of Teradata Vantage on AWS. The announcement leaves the current scope open. Ask, “Which analytics workloads have moved since that rollout, and what drove those decisions?”

</details>

## 3. Review a financial claim

Open the [Capital One brief](../outputs/report_www_capitalone_com_20261210_1411_reviewed.md) and its [evidence pack](../outputs/evidence_www_capitalone_com_20261210_1411.json). Find the $500 million claim. Identify who published it and look for a dated primary source that confirms the amount, purpose and period. If you cannot confirm all three, omit the amount from your pitch.

| Claim | Source and date | Exact supporting passage | Decision and reason | Revised wording |
| --- | --- | --- | --- | --- |
| | | | | |

**Finish line** — export a brief, save the audit table and write one question that could change your recommendation.

## 4. Optional writer experiment

Follow [Step 6](../README.md#step-6-compare-models-and-prompts). Calls may incur charges. Use the same evidence file each time. Save each run in a separate folder before repeating because filenames have minute precision.

| Run | Model and prompt | Sections / 6 | Supported claims / checked | Seconds | Input tokens | Output tokens | Cost |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

- [ ] Compare the two constrained runs to isolate the model change. Compare the two 20B runs to isolate the prompt change.
- [ ] Repeat each configuration at least three times if your budget permits. Record failures and report the median and range of successful runs.
- [ ] Have a second reader independently check each factual claim against its source before revealing the model name. Resolve disagreements using the quoted evidence.
- [ ] Use provider usage records for separate input and output counts. Mark unavailable measurements as unknown. The comparison table reports total tokens only.
- [ ] For prices per million tokens, calculate `(input tokens × input rate + output tokens × output rate) / 1,000,000`. Record the price date and list any search charges separately.

Write a two-sentence recommendation that names your strongest result and one uncertainty that could change your choice.
