# Prototype Explanation: Copilot Studio Agent Scaling Scorecard

This document explains the updated **Copilot Studio Agent Scaling Scorecard** (`Copilot Studio Agent Scaling Scorecard.html`)—including the **Agent Architecture toggle** (*Declarative Agent* vs. *Custom Engine Agent*)—using the five dimensions for making a prototype.

---

## 1. Appearance *(What it looks like · a screen, a form, a page)*

The prototype is a single-page web application resembling a modern enterprise review form. It uses a light neutral background, rounded white cards, crisp system typography, and color-coded status indicators:

* **Blue / Indigo:** Primary actions, sliders, and the *Custom Engine / High Governance* profile states.
* **Green:** Passed Gate 1 checks and *Tier 1: Promote* readiness.
* **Amber:** *Tier 2: Refactor & Pilot* warnings and mid-range rubric scores.
* **Red:** Failed Gate 1 checks and *Blocked* promotion alerts.
* **Slate / Gray:** Neutral metadata and *Tier 3: Keep Personal / Retire* states.

The interface shows what the actual tool would look like as a self-contained browser page without relying on external frameworks or image assets.

---

## 2. Data *(What information goes in and comes out · the fields of a form, a list)*

* **Information going in (Inputs):**
  * **Agent Architecture:** Binary selection (`Declarative Agent` or `Custom Engine Agent`).
  * **Governance Profile:** `Simple / Low Governance`, `Medium / Standard Governance`, or `Complex / High Governance`.
  * **Optional Metadata Fields:** `Agent Name` (text), `Business Owner` (text), and `Environment` (`Dev`, `Test`, `Prod`, `Default`).
  * **Gate 1 Hard Disqualifiers (4 binary Pass/Fail fields):** *Identity Isolation*, *Environment Hygiene*, *DLP & Connector Compliance*, and *Named Accountability*.
  * **Gate 2 Dimension Scores (5 integer fields, `0`–`5`):** *Demand & Reusability*, *Evaluation & Reliability*, *Architectural Hygiene*, *Risk & Authority Boundary*, and *Cost & Credit Predictability*.
* **Information coming out (Outputs):**
  * **Architecture Ownership Note:** Dynamic summary explaining what Microsoft manages vs. what the team owns.
  * **Gate 1 Status Badge & Alert:** `PASS (4/4)` or `BLOCKED (x/4)` plus a warning banner when any check fails.
  * **Weighted Score & Tier Verdict:** A `0`–`100` numeric total and a classification (*Tier 1*, *Tier 2*, *Tier 3*, or *Blocked*).
  * **Breakdown List:** Horizontal progress bars showing earned points vs. maximum weight for each dimension.
  * **Actionable Lists:** A *Required Action Checklist* and the top 3 *Improvement Opportunities*.
  * **Exported Text:** A copy-ready **Markdown Summary Report** containing all inputs, architecture selection, scores, and verdict.

---

## 3. Functionality *(What it does · a check, a routing rule, a calculation)*

The prototype runs four core pieces of logic live in the browser:

1. **Architecture Routing Rule:** Toggling between *Declarative Agent* and *Custom Engine Agent* updates the architectural note and automatically switches the default Governance Profile (`Low` for Declarative, `Medium` for Custom Engine).
2. **Dynamic Profile Re-Weighting:** Selecting a Governance Profile changes all four Gate 1 descriptions, the percentage weights for all five Gate 2 dimensions, the evaluation threshold guidance, and the Tier 1/2/3 score cutoffs.
3. **Hard-Gate Check (Override Rule):** If any single Gate 1 item is marked `Fail`, the prototype overrides the numeric score and forces a **Blocked by Gate 1** outcome.
4. **Weighted Calculation & Prioritization:** Computes each dimension as `(Score / 5) × Weight%`, sums them to a `0`–`100` score, and sorts the lowest-scoring dimensions (breaking ties by highest weight) to surface the top improvement tips.

---

## 4. Interactivity *(How a person uses it, step by step · clicks, a dialogue, a call script)*

A reviewer uses the prototype through a straightforward sequence of clicks and drags:

1. **Choose a starting point:** Click a sample preset (*Tier 1 Ready*, *Tier 2 Refactor*, *Tier 3 Personal*) or *Reset* in the header toolbar.
2. **Toggle the architecture:** Click **Declarative Agent** or **Custom Engine Agent** to set the platform boundary.
3. **Confirm the risk track:** Click one of the three **Governance Profile** cards in *Step 0*.
4. **Enter agent details:** Type the optional Agent Name, Business Owner, and pick the Environment.
5. **Check Gate 1:** Click `Pass` or `Fail` on each of the four hard disqualifier cards and watch the status badge/alert respond immediately.
6. **Score Gate 2:** Drag each `0`–`5` slider while reading the live rubric box beneath it and watching the radial gauge and breakdown bars animate.
7. **Export the decision:** Click **Copy Summary Report** to copy the formatted Markdown brief to the clipboard (confirmed by a pop-up toast).

---

## 5. Spatial Structure *(How the parts are arranged and linked · the order of the screens)*

The prototype keeps everything on **one linked screen** organized in a top-to-bottom, left-to-right flow:

* **Top Horizontal Band (Context & Controls):**
  1. *Header Bar:* Title and quick-load sample buttons.
  2. *Agent Architecture Toggle:* Establishes Declarative vs. Custom Engine scope.
  3. *Step 0 Governance Profile Selector:* Three side-by-side cards that configure the rules below.
* **Two-Column Main Workspace (Collapses to 1 column on smaller screens):**
  * **Left Column (Input Sequence):** Stacked strictly in review order—*Metadata* → *Gate 1 (Disqualifiers)* → *Gate 2 (Weighted Sliders)*.
  * **Right Column (Sticky Output Panel):** Fixed in view (`position: sticky`) as the user scrolls, visually linking every change on the left to the **Gate 3 Radial Gauge**, **Tier Banner**, **Breakdown Bars**, **Action Checklist**, **Improvement Tips**, and **Copy Summary Report** button.