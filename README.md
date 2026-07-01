# Customer Intelligence Agent

> A GenAI-powered agentic system that integrates Salesforce CRM, Adobe Analytics behavioral data, and a proprietary product database to surface high-propensity sales opportunities from digital engagement signals — before they hit the pipeline.

**Built at GE Vernova · Powered by Claude AI · No client data included in this repository**

---

## The Problem

B2B sales teams at industrial companies operate with a fundamental asymmetry: the digital team sees intent signals (what pages prospects visit, what datasheets they download, how long they spend on product configurators) while the sales team sees CRM activity (calls, emails, quotes). These two streams rarely talk to each other in real time.

The result: high-propensity accounts go unworked. Low-propensity accounts get expensive sales attention. Opportunities are reactive, not proactive.

---

## What This Agent Does

The Customer Intelligence Agent runs on a scheduled trigger and performs the following steps:

1. **Pulls digital engagement signals** from Adobe Analytics — page depth, product-specific sessions, return visit frequency, PDF/datasheet downloads, configurator interactions
2. **Joins against Salesforce CRM** — account ownership, last contact date, open opportunity stage, account tier
3. **Queries the proprietary product database** — maps visited product pages to SKUs, margins, and sales cycle complexity
4. **Scores accounts** using a composite propensity model (rules-based layer + LLM reasoning layer)
5. **Generates natural-language briefings** — for each flagged account: why it was flagged, what the prospect was looking at, what the recommended next action is, and which sales rep owns it
6. **Pushes alerts** to Salesforce as tasks and to a Slack channel for the relevant regional sales manager

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SCHEDULED TRIGGER (daily)                    │
└─────────────────────────────┬───────────────────────────────────────┘
                              │
          ┌───────────────────┼────────────────────┐
          ▼                   ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐
│  Adobe Analytics│  │  Salesforce CRM │  │  Product Database│
│  (Reporting API)│  │  (REST API)     │  │  (Internal SQL)  │
│                 │  │                 │  │                  │
│ • Session data  │  │ • Account data  │  │ • SKU mapping    │
│ • Page events   │  │ • Contact log   │  │ • Category flags │
│ • Download log  │  │ • Oppty stage   │  │ • Margin tiers   │
└────────┬────────┘  └────────┬────────┘  └───────┬──────────┘
         │                    │                    │
         └───────────────┬────┘────────────────────┘
                         ▼
              ┌─────────────────────┐
              │   DATA FUSION LAYER │
              │   (Python / pandas) │
              │                     │
              │ • Account-level join │
              │ • Feature engineering│
              │ • Recency / freq /  │
              │   depth scoring     │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │  PROPENSITY ENGINE  │
              │                     │
              │ Layer 1: Rules      │
              │  (threshold filters)│
              │                     │
              │ Layer 2: LLM Reason │
              │  (Claude API)       │
              │  Prompt: account    │
              │  context + signals  │
              │  → score + rationale│
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │  BRIEFING GENERATOR │
              │  (Claude API)       │
              │                     │
              │ Produces per-account│
              │ narrative: what the │
              │ prospect did, why it│
              │ matters, next action│
              └──────────┬──────────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
  ┌───────────────────┐   ┌─────────────────────┐
  │  Salesforce Tasks │   │  Slack Alert        │
  │  (auto-created    │   │  (regional sales    │
  │   for rep)        │   │   manager channel)  │
  └───────────────────┘   └─────────────────────┘
```

---

## Key Design Decisions

**Why two LLM layers?**
The rules layer handles high-confidence, low-latency filtering (accounts with zero recent activity are dropped before the LLM ever sees them). The LLM layer handles nuanced reasoning — e.g., an account that visited a legacy product page *and* an upgrade path page in the same session is meaningfully different from one that only hit the homepage.

**Why not a pure ML model?**
The account universe in B2B industrial is small (thousands, not millions). A classical propensity model would require labeled training data we don't have at volume. The hybrid rules + LLM approach gives us interpretable, auditable outputs from day one, with zero training lag.

**Why Claude specifically?**
Claude's long context window handles the full account history in a single prompt. The structured output reliability (JSON mode) is critical for downstream Salesforce writes. The reasoning transparency helps sales reps trust the output.

---

## Sample Output (anonymized)

```
ACCOUNT: [REDACTED INDUSTRIAL CO] — Tier 1 Account
OWNER: [Sales Rep Name]
PROPENSITY SCORE: 87/100

SIGNAL SUMMARY:
  • 4 sessions in the last 7 days (vs. 0.3 avg for this segment)
  • Downloaded the [PRODUCT LINE] technical datasheet twice
  • Spent 14 min on the configurator — no quote submitted
  • Last CRM contact: 23 days ago (opportunity stage: Qualification)

RECOMMENDED ACTION:
  Follow up with a pre-configured quote based on the configurator
  inputs. Reference the technical specs from the datasheet. Timing
  is favorable — engagement is peaking before the quarter close.
```

---

## Stack

| Layer | Technology |
|---|---|
| Data extraction | Python (`requests`, `adobeio-python-client`) |
| CRM integration | Salesforce REST API (`simple_salesforce`) |
| Data processing | `pandas`, `numpy` |
| LLM reasoning | Anthropic Claude API (`claude-sonnet-4-6`) |
| Output delivery | Salesforce Tasks API, Slack Webhooks |
| Orchestration | Internal scheduler (cron-based) |

---

## Status

Active in production at GE Vernova Grid Solutions. This repository contains the architecture documentation only — no client data, no proprietary schemas, no credentials.

---

*Built by [Akitav Tewari](https://github.com/Akitav-Tewari)*
