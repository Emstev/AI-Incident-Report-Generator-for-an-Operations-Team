# 🚨 AI Incident Report Generator for an Operations Team

**Paste a raw CloudWatch alarm and get a ticket-ready incident report in seconds, in the same format every time.**

Built on **Amazon Bedrock** with **prompt engineering**, **Bedrock Prompt Management** (versioned prompts), **Amazon Nova Lite**, automated **prompt evaluation in Python**, a cost estimate in **AWS Pricing Calculator**, and an **Incident Desk** web page for the on-call team.

> A [Cloudboosta](https://cloudboosta.co.uk) hands-on lab, built as a production-style portfolio project. Region: **eu-west-2 (London)**.

![Incident Desk web page](docs/screenshots/01-incident-desk.png)

---

## Table of contents

1. [The problem](#-the-problem)
2. [The solution](#-the-solution)
3. [Architecture](#%EF%B8%8F-architecture)
4. [Prompt engineering: three versions](#-prompt-engineering-three-versions)
5. [Results: which prompt won](#-results-which-prompt-won)
6. [Cost estimate](#-cost-estimate)
7. [Tech stack](#%EF%B8%8F-tech-stack)
8. [Repository structure](#-repository-structure)
9. [Prerequisites](#-prerequisites)
10. [Setup guide](#-setup-guide)
11. [Safety controls](#%EF%B8%8F-safety-controls)
12. [Troubleshooting](#-troubleshooting)
13. [Clean up](#-clean-up)
14. [Lessons learned](#-lessons-learned)

---

## The problem

It's 09:14 on a Monday. The on-call engineer's phone lights up: **`orders-api-5xx-high`**.

Before anyone can fix anything, someone has to read the alarm, the log lines and the deploy history, decide how serious it is, and write an incident report for the team channel and the ticket. The operations team at **Pebblecart**, an online retailer, does this dozens of times a week, and every report comes out different:

| Problem | Effect |
|---|---|
| Some reports miss the customer impact | The team can't tell who is affected |
| Some reports guess the severity | Incidents get the wrong priority |
| Some reports run to three paragraphs | Slow to read during an incident |
| No fixed structure | The ticketing system can't read them automatically |

---

## The solution

An incident report generator that turns raw alarm text into a report with **the same eight fields every time**:

| Field | Example |
|---|---|
| `title` | Sessions table throttling due to high read requests |
| `severity` | `SEV1` · `SEV2` · `SEV3` · `SEV4` |
| `summary` | One or two plain sentences |
| `impact` | Who is affected and how |
| `likely_cause` | Based only on facts in the alarm |
| `evidence` | Lines quoted from the alarm |
| `next_steps` | A numbered action list |
| `confidence` | `low` · `medium` · `high` |

The output is **JSON validated against a schema**, so a ticketing system can read it without anyone retyping it.

---

## Architecture

![Architecture diagram](docs/architecture.png)

### Components

| # | Component | Role |
|---|---|---|
| 1 | **Bedrock Prompt Management** `incident-report` | One saved prompt with three **immutable numbered versions**. `{{alarm}}` is a variable that the alarm text fills in |
| 2 | **Amazon Nova Lite** | Reads the alarm and writes the report as JSON (temperature 0.2, max 1,000 tokens) |
| 3 | **`alarms.json`** | Five realistic sample alarms, each with a known correct severity, used for scoring |
| 4 | **`compare_versions.py`** | Runs every version on every alarm and scores valid JSON, correct severity, tokens and time |
| 5 | **`report.py`** | Calls **one published version** for one alarm, the way a real application would |
| 6 | **AWS Pricing Calculator** | Turns the measured token counts into a monthly cost per version |
| 7 | **Incident Desk** (S3 + CloudFront + API Gateway + Lambda) | Web page where on-call engineers paste an alarm and read, copy or download the report |

### How a request flows

1. The engineer pastes an alarm into **Incident Desk**, served by **CloudFront** from a private **S3** bucket.
2. The page sends it to an **API Gateway HTTP API**, with a passcode header, CORS restricted to the CloudFront domain, and throttling.
3. **Lambda** checks the passcode, rejects anything that doesn't look like an alarm, then fetches the chosen **prompt version** from Prompt Management.
4. Lambda calls Bedrock **Converse** with the prompt ARN and fills `{{alarm}}` with the pasted text.
5. **Nova Lite** returns the report. Lambda **validates it against the JSON schema** and sends it back with the evidence.

> 💡 **Plain English:** the code calls a *named version* of the prompt, not hard-coded text. The team can improve the prompt and publish a new version **without changing or redeploying any code**.

---

## Prompt engineering: three versions

| Version | Technique | What it does |
|---|---|---|
| **v1** | **Zero-shot** | Instructions and the severity scale only |
| **v2** | **Few-shot** | Same instructions, plus two complete example reports |
| **v3** | **Chain-of-thought reasoning** | The model thinks step by step inside `<thinking>` tags (what failed, since when, who is affected, what the logs and recent changes point to), then returns the report inside `<report>` tags |

All three share the same rules:
- a defined **severity scale**, from SEV1 (customer-facing service down or data loss) to SEV4 (no customer impact)
- **use only facts from the alert**, and write `"unknown"` when something is missing
- return **JSON with exactly these keys**

![Prompt versions in Bedrock Prompt Management](docs/screenshots/05-prompt-versions.png)

---

## Results: which prompt won

`compare_versions.py` ran all **3 versions × 5 alarms** and scored them in code:

| Version | Valid JSON | Correct severity | Avg input tokens | Avg output tokens | Avg time |
|---|---|---|---|---|---|
| v1 zero-shot | 5/5 | 3–4/5 | 380 | ~370 | 1.5–1.6 s |
| v2 few-shot | 5/5 | 3/5 | 999 | ~330 | 1.5 s |
| **v3 reasoning** | **5/5** | **✅ 5/5** | 421 | ~550 | 2.2 s |

![Version comparison](docs/screenshots/02-compare-versions.png)

### What this showed

- **Every version produced valid JSON**, so format alone isn't enough to choose between them.
- **v3 reasoning was the only version to get every severity right**, and it did so in both test runs.
- **Few-shot (v2) cost the most input tokens**, because the two example reports are sent every time, and it wasn't more accurate.
- v3 is about 0.6 s slower and writes more output tokens. For an on-call team, a correct severity is worth far more than 0.6 seconds.

> **Decision:** use **v3 (reasoning)** for the on-call team. The evidence came from scoring, not from guessing.

---

## 💷 Cost estimate

Each version was priced in **AWS Pricing Calculator** (Amazon Bedrock, Nova Lite, on-demand, in-region, Europe (London)) using its **measured token counts**.

**Assumed usage:** 1 report per minute × 60 minutes × 1 hour a day × 30 days = **1,800 reports a month**.

| Version | Monthly cost |
|---|---|
| v1 zero-shot | $0.28 |
| v2 few-shot | $0.34 |
| **v3 reasoning** | **$0.43** |
| All three together | $1.05 a month ($12.60 a year) |

![AWS Pricing Calculator estimate](docs/screenshots/03-pricing-estimate.png)

> **Plain English:** the most accurate version costs about **43 cents a month** for 1,800 reports, so accuracy is cheap here.

---

## Tech stack

| Category | Services and tools |
|---|---|
| **Generative AI** | Amazon Bedrock, Bedrock Prompt Management, Amazon Nova Lite, Converse API |
| **Prompt engineering** | Zero-shot, few-shot, chain-of-thought reasoning, prompt variables, prompt versioning |
| **Evaluation** | Python, `jsonschema` validation, severity accuracy, token and latency measurement |
| **Web** | Amazon S3, Amazon CloudFront, Amazon API Gateway (HTTP API), AWS Lambda |
| **Cost** | AWS Pricing Calculator |
| **Tooling** | AWS CloudShell, AWS CLI v2, boto3 |
| **Region** | eu-west-2 (London) |

---

## Repository structure

```
.
├── README.md
├── incident-lab/
│   ├── alarms.json             # 5 sample alarms (A1–A5), each with its correct severity
│   ├── compare_versions.py     # Scores all versions on all alarms
│   └── report.py               # Generates one report from one chosen version
├── web/
│   ├── index.html              # Incident Desk page
│   └── lambda_function.py      # API backend: passcode, alarm check, Bedrock call, schema validation
└── docs/
    ├── architecture.png
    └── screenshots/
```

---

## Prerequisites

| Requirement | Notes |
|---|---|
| AWS account | Access to Amazon Bedrock in **eu-west-2** |
| Model access | **Amazon Nova Lite** enabled in the Bedrock console |
| AWS CloudShell | Includes the AWS CLI, Python 3 and boto3 |
| Python package | `pip3 install --quiet jsonschema` |

---

## Setup guide

### Task 1: Create the prompt and its zero-shot version
1. Open **Amazon Bedrock → Prompt Management → Create prompt**, and name it `incident-report`.
2. Write the zero-shot user message with the severity scale, the JSON keys and the `{{alarm}}` variable.
3. Configure **Nova Lite** with temperature `0.2`, top P `0.9` and max tokens `1000`.
4. Select **Create version** to publish **Version 1**.

### Task 2: Publish the few-shot and reasoning versions
1. Edit the draft to add **two example reports**, then **Create version** (v2).
2. Edit again to add the **step-by-step `<thinking>` / `<report>` instructions**, then **Create version** (v3).

✅ **Checkpoint:** the prompt shows **3 versions**.

### Task 3: Score every version in code
```bash
mkdir -p ~/incident-lab && cd ~/incident-lab
pip3 install --quiet jsonschema
# Add alarms.json, compare_versions.py and report.py from this repo

PROMPT_ID=$(aws bedrock-agent list-prompts --region eu-west-2 \
  --query "promptSummaries[?contains(name,'incident-report')].id | [0]" --output text)
echo "PROMPT_ID = $PROMPT_ID"

python3 compare_versions.py "$PROMPT_ID"
```
✅ **Checkpoint:** a scoring table for v1, v2 and v3.

### Task 4: Generate a report from the chosen version
```bash
python3 report.py "$PROMPT_ID" 3 A4     # version 3, alarm A4
```
How `report.py` works:
```python
prompt_arn = agent.get_prompt(promptIdentifier=prompt_id, promptVersion=version)["arn"]
resp = runtime.converse(modelId=prompt_arn, promptVariables={"alarm": {"text": alarm}})
validate(report, SCHEMA)   # never pass on a report that breaks the format
```

### Task 5: Estimate the monthly cost
In **AWS Pricing Calculator**, add **Amazon Bedrock** once per version: Europe (London), Nova Lite, on-demand, using that version's average input and output tokens. Then save and share the estimate.

### Task 6: Deploy the Incident Desk web page
| Step | What to configure |
|---|---|
| S3 + CloudFront | Private bucket for `index.html`, served through CloudFront with Origin Access Control |
| Lambda | `lambda_function.py`, with the prompt ID, chosen version and passcode in environment variables |
| API Gateway | HTTP API with CORS allowing only the CloudFront domain, methods `POST`, and headers `content-type, x-passcode` |
| Throttling | Burst limit **5**, rate limit **2** requests per second |

```bash
aws apigatewayv2 create-api --name incident-web-api --protocol-type HTTP --target "$FN_ARN" \
  --cors-configuration "AllowOrigins=https://$CF_DOMAIN,AllowMethods=POST,AllowHeaders=content-type,x-passcode" \
  --region eu-west-2

aws apigatewayv2 update-stage --api-id "$API_ID" --stage-name '$default' \
  --default-route-settings ThrottlingBurstLimit=5,ThrottlingRateLimit=2 --region eu-west-2
```

✅ **Checkpoint: test the API**
```bash
# Wrong passcode should be refused
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: wrong-guess" \
  -d '{"question":"ALARM: sessions-table-throttled ..."}'
# → {"error": "Wrong passcode."}

# Correct passcode returns a report with evidence
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: $PASSCODE" \
  -d '{"question":"ALARM: sessions-table-throttled ..."}' | jq .
```

---

## Safety controls

| Control | What it prevents |
|---|---|
| **Passcode header** | Strangers using the API |
| **CORS restricted to the CloudFront domain** | Other websites calling the API from a browser |
| **API throttling** (5 burst, 2 per second) | Runaway cost or abuse |
| **1,500-character input limit** | Very large, expensive prompts |
| **Alarm check** | Off-topic requests. *"Write me a poem about cats"* gets **"No report written"** |
| **JSON schema validation** | Broken or incomplete reports reaching the ticket system |
| **"Use only facts from the alert"** rule | Invented causes. Missing facts become `"unknown"` |
| **Reports stay in the browser tab** | No incident data is stored server-side |
| **"AI draft. Check it before you act."** | Keeps a human in the loop |

![Off-topic request refused](docs/screenshots/04-off-topic-refused.png)

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `STOP: prompt not found` | Check the prompt name is exactly `incident-report` and the region is `eu-west-2` |
| `AccessDeniedException` from Bedrock | Enable **Nova Lite** under Bedrock → **Model access** |
| `ValidationError` from `jsonschema` | The model broke the format. The report is rejected by design. Check the prompt's JSON instructions |
| Browser shows a CORS error | `AllowOrigins` must exactly match `https://<your-cloudfront-domain>` |
| `{"error": "Wrong passcode."}` | Check the passcode set on the page matches the Lambda's environment variable |
| `429 Too Many Requests` | API throttling is working. Wait a second and retry |

---

## Clean up

1. Delete the **CloudFront distribution** (disable it first, then delete).
2. Empty and delete the **S3 bucket**.
3. Delete the **API Gateway API**, the **Lambda function** and its **IAM role**.
4. Delete the **`incident-report` prompt** in Bedrock Prompt Management.
5. Delete the Lambda's **CloudWatch log group**.
6. Remove the local folder: `rm -rf ~/incident-lab`.

---

## Lessons learned

- **Measure prompts, don't guess.** Valid JSON was 5/5 for every version. Only automated severity scoring showed v3 was the clear winner.
- **More examples aren't always better.** Few-shot used about 2.6× the input tokens of zero-shot with no accuracy gain.
- **Reasoning pays off for judgement calls.** Making the model think through *what failed, since when, and who is affected* fixed severity mistakes.
- **Version prompts like code.** Immutable versions in Prompt Management let the prompt improve without a code release.
- **Validate AI output before it goes anywhere.** A schema check turns a "usually right" model into a dependable component.
- **Cost is part of the design.** Pricing each version from real token counts showed the best version costs about $0.43 a month.

---

## 👤 Author

**Emmanuel Ekwonu**: Cloud / DevOps / SRE Engineer · Cloudboosta Academy


[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/Emstev)

⭐ If this project helped you, consider giving it a star.
