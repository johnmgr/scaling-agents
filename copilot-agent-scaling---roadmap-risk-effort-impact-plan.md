# Copilot Agent Scaling Framework: Roadmap, 5×5 Risk Matrix & Effort-Impact Plan

This deliverable operationalizes the **3-Gate Copilot Scaling Assessment Framework** (`Copilot Studio Agent Scaling Scorecard.html`) across **M365 Declarative Agents** and **Copilot Studio Custom Engine Agents**, structured for executive and Center of Excellence (CoE) review.

---

## 1. Implementation Roadmap (12-Week Rollout)

### Phased Timeline, Deliverables, Milestones & Owners

| Phase | Timeline | Key Deliverables | Milestone Gate | Phase Owner | Primary KPIs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Foundation & Governance Baseline** | Weeks 1–2 | • Environment routing enabled in Power Platform admin center<br>• Baseline DLP policy (Business vs. Blocked connectors)<br>• Agreed **3-Gate Scorecard** (`Declarative` vs. `Custom Engine` toggle)<br>• Named CoE intake process | **M1:** Zero new unrouted agents created in Default environment | **Platform / IT Admin** *(with Security Lead)* | • `100%` of new maker sandboxes routed out of Default<br>• Baseline DLP policy active across `100%` of Copilot environments |
| **Phase 2: Discovery & Triage Sweep** | Weeks 3–4 | • Inventory export from Agent Registry / Power Platform admin center<br>• Gate 1 Pass/Fail audit of top 10–15 active personal agents<br>• Classification into **Declarative** (Low/Standard) vs. **Custom Engine** (Standard/High) | **M2:** Initial backlog triaged and scored (`Tier 1 / 2 / 3`) | **CoE Lead / Solution Architect** | • `100%` of agents with $\ge 3$ active users scored in Gate 1<br>• Number of maker-owned OAuth tokens flagged and scheduled for remediation |
| **Phase 3: Pilot Wave & Eval Setup** | Weeks 5–8 | • 2–3 **Tier 2** pilot agents refactored (end-user auth, Workflows/MCP split)<br>• Golden test sets built (`15` prompts for Declarative, `30–50` cases for Custom Engine)<br>• Pay-as-you-go Copilot credit caps & Application Insights telemetry enabled | **M3:** First pilot cohort passes Gate 1 (`4/4`) and meets Gate 2 Tier 1 bar | **Workflow / Business Owners** *(coached by CoE)* | • Eval pass rate $\ge 85\%$ (Declarative) / $\ge 90\%$ (Custom Engine)<br>• `0` critical permission-bleed findings under restricted test accounts<br>• Credit variance within $\pm 15\%$ of estimate |
| **Phase 4: Team Rollout & Continuous Governance** | Weeks 9–12 | • Tier 1 agents promoted via `Dev → Test → Prod` ALM (or fast-tracked for read-only Declarative)<br>• Published to Teams / M365 Copilot Chat scoped to Entra ID groups<br>• Quarterly review cadence & retirement triggers activated | **M4:** First governed wave live with active audit logging & ownership | **Business Sponsors & CoE Lead** | • Mean time to approve read-only Declarative agent `< 3 days`<br>• `100%` of Prod team agents have named owner + backup<br>• Monthly cost per active user tracked & within budget |

### Alternative Path: Most Worrying Scenario ("Shadow Fork & Sprawl")

* **The Scenario:** Business teams find the Gate 1/Gate 2 review too slow or bureaucratic, so makers bypass the CoE by copy-pasting prompts into personal unapproved agents or sharing `Default` environment links informally ("shadow forks").
* **Trigger Indicator:** Active personal agents with $\ge 3$ users grow by $> 20\%$ in a month *while* formal CoE intake submissions stall.
* **Alternative Path (Fast-Track Split):**
  1. **Immediately decouple Read-Only Declarative Agents** from the full IT review—convert Gate 1 into an automated self-attestation form (3-minute check on SharePoint permissions + named owner) so low-risk wins ship in `< 24 hours`.
  2. **Re-focus CoE capacity exclusively** on Action-Enabled Declarative and Custom Engine agents (where real write/OAuth/cost risk lives).
  3. **Run bi-weekly "Office Hours"** to help makers turn popular personal prototypes into official shared templates instead of blocking them.

---

## 2. 5×5 Risk Matrix (Probability × Impact)

Following the standard **5×5 risk matrix** methodology, each risk is scored by multiplying **Probability (1–5)** by **Impact (1–5)**:

$$
\text{Risk Score} = \text{Probability} \times \text{Impact} \quad (\text{Range: } 1\text{–}25)
$$

### Axis Definitions

| Score | Probability (Likelihood) | Impact (Consequence for Team Scaling) |
| :---: | :--- | :--- |
| **1** | **Rare** ($\le 5\%$ annual likelihood) | **Insignificant** — Minor cosmetic issue; no data or budget impact. |
| **2** | **Unlikely** ($6\text{–}20\%$) | **Minor** — Localized friction; easy manual workaround. |
| **3** | **Possible** ($21\text{–}50\%$) | **Significant** — Noticeable quality/schedule drop or rework needed. |
| **4** | **Likely** ($51\text{–}80\%$) | **Major** — Broad team disruption, unbudgeted spend, or governance bypass. |
| **5** | **Almost Certain** ($> 80\%$) | **Severe** — Unauthorized data exposure, compliance breach, or halted rollout. |

### 5×5 Scoring Grid (With Mapped Copilot Risks)

| Probability $\downarrow$ / Impact $\rightarrow$ | **1 Insignificant** | **2 Minor** | **3 Significant** | **4 Major** | **5 Severe** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 Almost Certain** | `5` Adequate | `10` Tolerable | `15` Tolerable | `20` Unacceptable | `25` Unacceptable |
| **4 Likely** | `4` Acceptable | `8` Adequate | `12` Tolerable<br>**\[R2, R3, R6\]** | `16` Tolerable | `20` Unacceptable |
| **3 Possible** | `3` Acceptable | `6` Adequate | `9` Adequate | `12` Tolerable<br>**\[R4, R7\]** | `15` Tolerable<br>**\[R1, R5\]** |
| **2 Unlikely** | `2` Acceptable | `4` Acceptable | `6` Adequate | `8` Adequate | `10` Tolerable |
| **1 Rare** | `1` Acceptable | `2` Acceptable | `3` Acceptable | `4` Acceptable | `5` Adequate |

### Risk Score Bands

| Score Band | Level | Color | Action Standard |
| :---: | :--- | :--- | :--- |
| **1–4** | **Acceptable** | 🟢 Green | Risk acceptance usually applies; maintain existing baseline controls. |
| **5–9** | **Adequate** | 🟡 Yellow | Monitor trends and incident data; review periodically. |
| **10–16** | **Tolerable** | 🟠 Orange | Review soon and implement administrative or technical controls. |
| **17–25** | **Unacceptable** | 🔴 Red | Stop the activity; take immediate corrective and preventive action. |

### Detailed Risk Register (R1–R7)

| ID | Category | Risk Description | Prob. (1–5) | Impact (1–5) | Score | Band | Strategy | Mitigation / Control Plan |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **R1** | **Technical** | **Permission Bleed ("Confused Deputy"):** A shared agent uses maker-owned credentials or broad connectors, exposing restricted data. | **3** *(Possible)* | **5** *(Severe)* | **15** | 🟠 Tolerable | **Reduce** | Enforce end-user Entra ID / OAuth auth in Power Platform DLP. Require Gate 1 **Identity Isolation** check and restricted-user test before Prod. |
| **R5** | **Legal / Compliance** | **Data Oversharing & PII Leakage:** Directly uploaded files or overshared SharePoint folders expose confidential records across the team. | **3** *(Possible)* | **5** *(Severe)* | **15** | 🟠 Tolerable | **Reduce** | Audit directly uploaded files, verify SharePoint permissions, enforce Microsoft Purview labels, and block unapproved external web connectors. |
| **R2** | **Technical** | **Silent Model / Prompt Drift:** A vendor GPT model update or casual prompt edit degrades tool-calling or accuracy without throwing an error. | **4** *(Likely)* | **3** *(Significant)* | **12** | 🟠 Tolerable | **Reduce** | Maintain versioned golden test sets (`15–50+` cases). Re-run Agent Evaluations after any prompt, connector, or model change. |
| **R3** | **Organizational** | **Orphaned Agents:** The original builder changes roles or leaves, leaving an unmaintained team agent with stale SharePoint knowledge. | **4** *(Likely)* | **3** *(Significant)* | **12** | 🟠 Tolerable | **Reduce** | Mandate both a **Primary Business Owner** and a **Backup Sponsor** in Gate 1 and schedule quarterly Agent Registry reviews. |
| **R6** | **Time / Schedule** | **ALM & Eval Bottlenecks:** Setting up full `Dev → Test → Prod` pipelines and 50-case test sets delays pilot launches by several weeks. | **4** *(Likely)* | **3** *(Significant)* | **12** | 🟠 Tolerable | **Watch** | Track pilot cycle time weekly. Start pilots in *suggest-only / draft mode* with 10–15 core test cases while expanding the full golden set in parallel. |
| **R4** | **Organizational** | **Governance Fatigue / Shadow AI:** Teams bypass the CoE because the scorecard feels too heavy for simple Q&A bots. | **3** *(Possible)* | **4** *(Major)* | **12** | 🟠 Tolerable | **Reduce** | Use the **Declarative vs. Custom Engine toggle** to keep Low Governance fast-tracked (`< 3 days`). Reserve heavy ALM/eval gates for High Governance agents. |
| **R7** | **Financial** | **Copilot Credit Spike at Scale:** Heavy reasoning models, loops, or autonomous triggers exhaust monthly pay-as-you-go Copilot credits unexpectedly. | **3** *(Possible)* | **4** *(Major)* | **12** | 🟠 Tolerable | **Reduce** | Configure hard credit caps and billing alerts in the Power Platform admin center prior to rollout. Right-size models per task. |

---

## 3. Effort-Impact Matrix

Actions are plotted by **Implementation Effort** (time, tooling, and coordination required) versus **Scaling Impact** (risk reduction, reliability, and adoption velocity), followed by the recommended execution order.

### Matrix Overview

|  | **Low Effort (Quick Wins / Fill-Ins)** | **High Effort (Major Projects / Low Priority)** |
| :--- | :--- | :--- |
| **High Impact** | **🚀 Quadrant 1: Quick Wins (Do First)**<br>1. Enable **Environment Routing** & baseline DLP policy<br>2. Adopt **Declarative vs. Custom Engine** scorecard triage<br>3. Enforce **End-User Auth** & **Named Owner** (Gate 1)<br>4. Set **Copilot credit caps & alerts** | **🏗️ Quadrant 2: Strategic Builds (Do Second)**<br>5. Build golden **Agent Evaluation** test sets (`30–50+` cases)<br>6. Refactor brittle prompts into **Workflows / MCP servers**<br>7. Establish `Dev → Test → Prod` **ALM pipelines**<br>8. Integrate **Application Insights / Purview / Sentinel** |
| **Low Impact** | **📝 Quadrant 3: Operational Fill-Ins (Do Third)**<br>9. Publish one-page maker "Prompt Hygiene" tip sheet<br>10. Schedule quarterly Agent Registry cleanup sweep | **⏸️ Quadrant 4: Defer / Avoid (Don't Do Now)**<br>11. Build custom CI/CD eval harnesses for simple Read-Only Declarative agents<br>12. Over-engineer multi-agent splitting before hitting real security boundaries |

### Recommended Execution Order

1. **First — Stop the Bleeding (Weeks 1–2 | Quick Wins):**
   * Enable **Environment Routing** and **Power Platform DLP** baseline.
   * Set **pay-as-you-go Copilot credit caps**.
   * Mandate **Gate 1** (*Named Owner*, *End-User Auth*, *Knowledge Audit*) on every agent shared with $\ge 3$ users using the **3-Gate Scorecard**.
2. **Second — Separate Fast-Track from Heavy Lift (Weeks 3–4 | Triage):**
   * Use the **Declarative vs. Custom Engine** toggle to fast-track low-risk Read-Only Declarative agents (clearing the backlog quickly and preventing shadow forks).
   * Isolate Action-Enabled and Custom Engine agents into the **Tier 2 Pilot** queue.
3. **Third — Harden What Scales (Weeks 5–8 | Strategic Builds):**
   * Create golden **Agent Evaluation** test sets for your Tier 2 Custom Engine pilots.
   * Move deterministic approvals/writes out of prompts into **Workflows** or **scoped MCP servers**, and connect **Application Insights / Purview** logging.
4. **Fourth — Sustain & Automate (Weeks 9–12 | Operational Fill-Ins):**
   * Formalize `Dev → Test → Prod` ALM promotion for High Governance agents.
   * Distribute the maker tip sheet and lock in the quarterly Agent Registry review cadence.