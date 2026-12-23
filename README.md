# Copilot Agent Scaling Framework

This repository contains a browser-only governance toolkit for assessing whether Microsoft 365 Declarative Agents and Copilot Studio Custom Engine Agents are ready to scale.

## Start the scorecard

Open the **[interactive scorecard](Copilot%20Studio%20Agent%20Scaling%20Scorecard.html)** directly in a modern browser. It is a self-contained page: no package install, build step, local server, or external dependency is required.

The page provides:

- a Declarative Agent / Custom Engine Agent architecture toggle;
- Low, Standard, and High governance profiles;
- Gate 1 pass/fail checks, Gate 2 weighted scores, and Gate 3 tier results;
- sample presets and a copyable Markdown summary report.

## Repository files

| File | Purpose |
| --- | --- |
| `index.html` | Redirects the GitHub Pages root to the interactive scorecard |
| `Copilot Studio Agent Scaling Scorecard.html` | Interactive 3-Gate scorecard |
| `scorecard-gates-reference-documentation.md` | Gate rules, weights, thresholds, and required actions |
| `copilot-agent-scaling---roadmap-risk-effort-impact-plan.md` | 12-week rollout roadmap, risk matrix, and effort-impact plan |
| `prototype-explanation---lim-et-al-2008-framework.md` | Prototype explanation using the Lim, Stolterman, and Tenenberg framework |
| `repository-readme.md` | Detailed repository overview and publishing notes |

## Publish with GitHub Pages

GitHub Pages serves `index.html` from the repository root, which redirects visitors to the scorecard:

1. Push the repository to GitHub.
2. Open **Settings -> Pages**.
3. Select **Deploy from a branch**, choose `main`, and select `/ (root)`.
4. Open `https://<your-username>.github.io/<your-repo-name>/`.
