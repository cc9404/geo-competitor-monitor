# GEO Competitor Monitor — Agentic Marketing Automation

An **11-node n8n & Anthropic Claude workflow** that monitors pricing pages and **Generative Engine Optimization (GEO)** readiness across **Claude, ChatGPT, and Cursor**—normalizing weekly benchmarks into a relational Google Sheets schema and automatically drafting `FAQPage` JSON-LD schema alerts via Gmail when `GEO_Score < 7`.

![n8n End-to-End Workflow Overview](./assets/workflow_overview.png)

> 📄 **Case Study Deck:** [`View the 10-Slide Portfolio Deck (PDF)`](./docs/GEO%20Competitor%20Monitor_%20Agentic%20Marketing%20Automation.pdf)
>
> ⚙️ **Importable Workflow:** [`workflow/GEO_Competitor_Monitor.json`](./workflow/GEO_Competitor_Monitor.json)

---

## Why This Project Exists

Traditional pricing audits rely on manual copy-pasting and miss what **AI search crawlers** (ChatGPT, Perplexity, Google AI Overview) actually read:

1. **Periodic lag:** Manual checks miss silent tier or usage-limit changes.
2. **Hidden FAQ answers:** Accordion toggles and client-side JavaScript hide critical pricing clarifications from plain-HTML crawlers.
3. **No deployable output:** Standard dashboards flag low scores without generating fix-ready code.

**Goal:** Automate weekly extraction, scoring, and schema drafting so marketers spend time on **pricing judgment**, not repetitive page checks.

---

## Architecture & Execution Flow

Every **Monday at 9:00 AM**, the pipeline executes four deterministic stages across 11 nodes:

| Stage | Nodes | What It Does |
| :--- | :--- | :--- |
| **01 / Fetch** | `Weekly Trigger` → `Target URLs List` → `Fetch Competitor Page` → `Clean HTML & Extract Text` | Loads 3 pricing URLs, fetches raw HTML (mirroring AI crawler vision), strips `<script>`, `<style>`, and `<svg>` tags via Regex, and caps payload at **15,000 chars** to control token spend. |
| **02 / Analyze** | `Claude: GEO & Pricing Analyst` (`claude-haiku-5-5`) | Enforces strict JSON output containing `core_tiers`, `geo_score` (1–10), `priority`, `executive_summary`, and exactly **3 `action_items`**. |
| **03 / Store** | `Parse Competitor Summary` → `Save to Competitors Sheet` & `Split Action Items (1-to-3)` → `Save to Action_Items Sheet` | Parallel **1-to-Many normalization** writing 3 brand snapshot rows to `Competitors` and 9 granular tasks (`Schema`, `Pricing_Table`, `FAQ`, `Content`) to `Action_Items`. |
| **04 / Act** | `GEO Score < 7?` → `Claude: Draft FAQ Schema` → `Send Low-Score Alert` | Only triggers when `GEO_Score < 7`: drafts a ready-to-paste `<script type="application/ld+json">` (`FAQPage` schema with 3 Q&As) and emails the full alert via Gmail. |

---

## Live Benchmark Results (Captured 2026-12-26)

| Competitor | Market Role | Pricing URL | GEO Score | Priority | Key AI-Search Gap |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Claude** | Enterprise reasoning | `anthropic.com/pricing` | **6 / 10** | High | Qualitative limits (`5x`, `10x Pro usage`) and no visible FAQ block. |
| **ChatGPT** | Consumer AI standard | `openai.com/chatgpt/pricing/` | **5 / 10** | High | Vague terms (`Limited`, `Expanded`), undefined product names, missing Business/Enterprise prices. |
| **Cursor** | AI developer IDE | `cursor.com/pricing` | **5 / 10** | High | Vague multipliers (`4x/15x/50x Plus`) and truncated 36-row feature table. |

*(Alert threshold: `GEO_Score < 7` — all three triggered automated low-score alerts.)*

---

## Data Schema (Google Sheets)

### 1. `Competitors` Tab (1 Row per Brand)
Cross-company benchmark snapshot storing `Run_Date`, `Competitor`, `URL`, `Core_Tiers`, `GEO_Score`, `Priority`, and `Executive_Summary`.

![Competitors Tab](./assets/sheet_competitors.png)

### 2. `Action_Items` Tab (1-to-3 Normalized Split)
Flattens each brand's 3 recommendations into trackable rows (`Run_Date`, `Competitor`, `Action_Type`, `Opportunity`, `Estimated_Impact`, `Owner`, `Status`).

![Action_Items Tab](./assets/sheet_action_items.png)

### 3. `Targets` Tab
Reference list of monitored competitor names and pricing URLs.

![Targets Tab](./assets/sheet_targets.png)

---

## Automated Gmail Alerts & JSON-LD Output

When a competitor scores below **7/10**, the workflow dispatches an email containing the executive summary and a **ready-to-paste `FAQPage` JSON-LD block**:

- **Claude (`6/10`)**
  ![Claude GEO Alert](./assets/alert_claude.png)
- **ChatGPT (`6/10` test alert)**
  ![ChatGPT GEO Alert](./assets/alert_chatgpt.png)
- **Cursor (`5/10`)**
  ![Cursor GEO Alert](./assets/alert_cursor.png)

---

## Tech Stack

- **Orchestration:** n8n (Schedule Trigger, Code JS, HTTP Request, IF node)
- **LLM:** Anthropic Claude (`claude-haiku-5-5`) via LangChain n8n node
- **Storage:** Google Sheets (`Competitors`, `Action_Items`, `Targets`)
- **Alerting:** Gmail OAuth2
- **SEO / GEO:** Structured `FAQPage` JSON-LD Schema

---

## Known Limitations & V2 Roadmap

- **Fix 01 — Geolocation Pricing Drift:** OpenAI's pricing returned **SEK** currency due to the cloud runner's IP region. V2 will add US proxy headers (`Accept-Language` / regional routing) to normalize currency to USD.
- **Fix 02 — Diff-Based Alerting:** Compare weekly snapshots against the previous run and trigger Gmail alerts **only when `GEO_Score` or pricing tiers change**, eliminating redundant notifications.

---

## How to Run Locally

1. Import [`workflow/GEO_Competitor_Monitor.json`](./workflow/GEO_Competitor_Monitor.json) into your n8n instance.
2. Connect your **Anthropic API**, **Google Sheets OAuth2**, and **Gmail OAuth2** credentials.
3. Create a Google Sheet with three tabs (`Competitors`, `Action_Items`, `Targets`) and update the document ID in the two Google Sheets nodes.
4. Click **Execute Workflow** to run a manual test, or activate the Monday 9:00 AM trigger.

---

## Author

**Ethan Chou** — MS in Integrated Marketing (Marketing Analytics), New York University  
[Portfolio](https://cc9404.github.io) · [LinkedIn](https://www.linkedin.com/in/chun-yang-ethan-c-8ba158365/) · [Email](mailto:cc9404@nyu.edu)
