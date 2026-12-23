# Copilot Agent Scaling Framework

An interactive governance and assessment toolkit for scaling **Microsoft 365 Declarative Agents** and **Copilot Studio Custom Engine Agents** from individual prototypes to governed team usage.

---

## What Is Inside

| File | Description |
| :--- | :--- |
| **`index.html`** | GitHub Pages entry point that redirects to the interactive scorecard. |
| **`Copilot Studio Agent Scaling Scorecard.html`** | Self-contained 3-Gate interactive scorecard with **Declarative vs. Custom Engine** architecture toggle, **Low / Standard / High** governance profiles, live scoring, sample presets, and Markdown report export. |
| **`scorecard-gates-reference-documentation.md`** | Meeting-ready reference explaining how Gate 1 (Hard Disqualifiers), Gate 2 (Weighted Rubric), and Gate 3 (Tier Thresholds) work for both agent types. |
| **`copilot-agent-scaling---roadmap-risk-effort-impact-plan.md`** | 12-week rollout roadmap (with owners, KPIs, and shadow-fork fallback path), 5×5 Risk Matrix (`Probability × Impact`), and Effort-Impact prioritization matrix. |
| **`prototype-explanation---lim-et-al-2008-framework.md`** | Breakdown of the scorecard prototype across Appearance, Data, Functionality, Interactivity, and Spatial Structure (after Lim, Stolterman & Tenenberg, 2008). |

---

## Quick Start (Local)

1. Download or clone this repository.
2. Double-click **`Copilot Studio Agent Scaling Scorecard.html`** to open the interactive scorecard in any modern web browser—no build step, server, or external dependencies required.

---

## Publish Live with GitHub Pages

To get a shareable URL you can link inside Microsoft Word documents, Teams channels, or slide decks:

1. Upload all files to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select **`main`** and **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, open the scorecard at: `https://johnmgr.github.io/scaling-agents/`. The root `index.html` redirects to the scorecard. GitHub Pages must be enabled for this URL to serve the page.

---

## License & Usage

Adapt the weights, Gate 1 requirements, and Tier thresholds in `Copilot Studio Agent Scaling Scorecard.html` to match your organization's Power Platform DLP and Center of Excellence (CoE) policies. Remove any client-specific names or internal URLs before making a repository public.