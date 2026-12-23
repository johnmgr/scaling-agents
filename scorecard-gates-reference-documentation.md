# Scorecard Gates Documentation: Declarative vs. Custom Engine Agents

This reference document explains how the 3-Gate assessment logic inside **`Copilot Studio Agent Scaling Scorecard.html`** operates for both **M365 Declarative Agents** and **Copilot Studio Custom Engine Agents**, structured for meeting documentation and governance reviews.

---

## 1. Architecture Toggle & Default Governance Mapping

At the top of the scorecard, selecting the **Agent Architecture** sets the platform ownership boundary and automatically selects the recommended starting **Governance Profile** *(which reviewers can still override if an agent's blast radius warrants a stricter or lighter track)*:

| Architecture Selection | What Microsoft Manages | What Your Team Governs | Auto-Selected Default Profile |
| :--- | :--- | :--- | :--- |
| **Declarative Agent** *(M365 Copilot)* | Orchestration layer, foundation models, hosting, and baseline security / RAI guardrails. | Instructions, Knowledge sources, Actions/Plugins, and Ownership. | **Simple / Low Governance** |
| **Custom Engine Agent** *(Copilot Studio)* | Underlying cloud platform & optional connectors. | Selectable GPT models, custom workflows, MCP servers, event triggers, ALM, evals, and credit spend. | **Medium / Standard Governance** |

---

## 2. Gate 1: Hard Disqualifiers (Pass / Fail Override)

Gate 1 acts as a **mandatory binary security and governance gate**. All four checks must be marked **PASS (4/4)**. If **any single check** is marked **FAIL**, Gate 1 immediately overrides the Gate 2 numeric score and forces a **Blocked by Gate 1** outcome in Gate 3.

### How Gate 1 Requirements Adapt by Profile

| Hard Disqualifier | Low Governance *(Default for Declarative)* | Standard Governance *(Default for Custom Engine)* | High Governance *(Complex / Autonomous)* |
| :--- | :--- | :--- | :--- |
| **1. Identity Isolation** | Inherits existing M365 / SharePoint permissions (no shared maker tokens). | Authenticate with Microsoft / end-user identity enforced (no maker OAuth). | Strict Entra ID / scoped service identity + caller propagation verified. |
| **2. Environment Hygiene** | Lightweight team or personal workspace allowed (no strict ALM required). | Dedicated `Dev` and `Prod` environments with managed solutions. | Full `Dev → Test → Prod` ALM pipeline with PR reviews & rollback. |
| **3. DLP & Connector Compliance** | Uses approved internal knowledge sources only; no external HTTP connectors. | Passes Power Platform Data Policy; approved Business connectors only. | Strict DLP allowlist, Purview audit logging & zero unapproved endpoints. |
| **4. Named Accountability** | Designated team contact assigned for content freshness. | Named Business Owner assigned to review transcripts and maintenance. | Both Business Owner and Platform/Security Owner assigned with on-call runbook. |

---

## 3. Gate 2: The 5-Dimension Weighted Scorecard (0–100 Points)

Gate 2 scores each agent from **`0` to `5`** across five dimensions. Each dimension's point contribution is calculated using:

$$
\text{Points} = \left(\frac{\text{Score}}{5}\right) \times \text{Weight\%}
$$

The sum of all five weights always equals **100 points**.

### Dimension Weights by Governance Profile

| Dimension | Low Governance *(Declarative Default)* | Standard Governance *(Custom Engine Default)* | High Governance *(Complex / Autonomous)* |
| :--- | :---: | :---: | :---: |
| **1. Demand & Reusability** | **40%** | **25%** | **10%** |
| **2. Evaluation & Reliability** | **20%** | **25%** | **30%** |
| **3. Architectural Hygiene** | **15%** | **20%** | **15%** |
| **4. Risk & Authority Boundary** | **5%** | **15%** | **30%** |
| **5. Cost & Credit Predictability** | **20%** | **15%** | **15%** |
| **Total Max Score** | **100 pts** | **100 pts** | **100 pts** |

* **Why the weights shift:** For read-only **Declarative Agents**, Microsoft already manages the orchestration and model, so the score emphasizes **Demand & Reusability (40%)** and **Cost (20%)** over **Risk (5%)**. For **Custom Engine Agents** with workflows, model choice, or external writes, weight shifts sharply toward **Evaluation & Reliability (25–30%)** and **Risk & Authority Boundary (15–30%)**.

### Evaluation Threshold Guidance (Displayed Inside Gate 2)

| Profile | Expected Test / Evaluation Standard |
| :--- | :--- |
| **Low Governance (Declarative)** | 10–15 prompt quick check (citation accuracy $\ge 85\%$). |
| **Standard Governance (Custom Engine)** | 30–50 case test set covering happy paths, edge cases & permissions ($\ge 90\%$). |
| **High Governance (Complex)** | 50–100+ case CI/CD eval set incl. `429`/`500` failures, prompt injection & $100\%$ auth pass. |

### Shared 0–5 Scoring Rubric Across Dimensions

| Dimension | 0–2 (Low / Not Ready) | 3–4 (Mid / Conditional) | 5 (High / Scale-Ready) |
| :--- | :--- | :--- | :--- |
| **1. Demand & Reusability** | Used only by the maker for personal style/drafts. | 2–3 peers requested copies or shadow forks. | Solves a standardized, repeatable team workflow for 5+ users. |
| **2. Evaluation & Reliability** | Tested only via ad-hoc chat prompts. | Tested on 10-question quick set; 75–89% pass rate. | Reproducible full test set (up to 100 cases) with $\ge 90\%$ pass rate under target user identity. |
| **3. Architectural Hygiene** | One giant prompt with overlapping tools; mixes judgment & fixed approvals. | Distinct tools, but some brittle prompt-based sequences. | Fixed sequences offloaded to Workflows; distinct tools/MCP servers; split along security/domain boundaries. |
| **4. Risk & Authority Boundary** | Mutates records or sends external emails with no approval. | Read + draft-only writes with manual confirmation. | Scoped least-privilege actions; human-in-the-loop gate for high-impact writes. |
| **5. Cost & Credit Predictability** | Heavy reasoning model used for simple lookups; unestimated spend. | Modeled at pilot volume only. | Modeled across low/med/high volume with Copilot credit cap configured. |

---

## 4. Gate 3: Classification & Decision Thresholds

Gate 3 combines **Gate 1 Pass/Fail** with the **Gate 2 numeric total** to produce the final scaling verdict, required action checklist, and top 3 improvement opportunities *(sorted by lowest score first, breaking ties by highest dimension weight)*.

| Outcome | Low Governance *(Declarative)* | Standard Governance *(Custom Engine)* | High Governance *(Complex)* |
| :--- | :---: | :---: | :---: |
| **Blocked by Gate 1** | Any Gate 1 check = `Fail` | Any Gate 1 check = `Fail` | Any Gate 1 check = `Fail` |
| **Tier 1 (Promote)** | **70–100** *(Fast-Track)* | **80–100** *(Promote to Team)* | **85–100** *(Promote w/ Security Sign-Off)* |
| **Tier 2 (Refactor & Pilot)** | **50–69** | **55–79** | **60–84** |
| **Tier 3 (Keep Personal / Retire)** | **< 50** | **< 55** | **< 60** |

### Required Actions by Outcome

* **Blocked by Gate 1:** Resolve every failed hard disqualifier for the active profile and re-run Gate 3 once Gate 1 shows **PASS (4/4)**.
* **Tier 1 — Low Governance (Declarative):** Fast-track self-service publish to the target SharePoint site or Teams channel, set a quarterly content-freshness reminder, and share a feedback link.
* **Tier 1 — Standard Governance (Custom Engine):** Package and promote via ALM solution to `Prod`, publish to the target Teams / M365 Copilot group, enable Application Insights telemetry and credit cap alerts, and schedule quarterly evaluations.
* **Tier 1 — High Governance (Complex):** Obtain formal Security & Platform Owner sign-off, verify CI/CD eval suite (100% auth/safety pass) and active DLQ/kill-switch, enable Purview audit logging and Sentinel alerts, and run monthly post-release evaluations.
* **Tier 2 (Refactor & Pilot):** Run a controlled 2–4 week pilot with 3–5 representative team members, address the top improvement opportunities surfaced in Gate 3, meet the active eval threshold, and re-score to reach Tier 1.
* **Tier 3 (Keep Personal / Retire):** Keep scoped to personal productivity or retire if unused; avoid allocating shared team governance or IT support budget.