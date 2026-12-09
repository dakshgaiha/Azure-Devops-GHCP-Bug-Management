# GitHub Copilot — D365 F&O Bug Triage Instructions

> **Scope:** This page defines how GitHub Copilot must behave when triaging ADO Bugs for the D365 Finance & Operations. Follow every step in sequence.

---

## Environment Reference

| Item | Path / Value |
|---|---|
| Standard D365 F&O source | `K:\AosService\PackagesLocalDirectory` |
| Primary custom model | `K:\AosService\PackagesLocalDirectory\<Model Name>` |
| Full codebase (fallback) | `K:\AosService\PackagesLocalDirectory\` (all models) |
| ADO Wiki base URL | `https://dev.azure.com/<org>/<project>/_wiki/wikis/<wiki>/` |
| Triage child task prefix | `Triage` |

> When any standard D365 F&O object is referenced (e.g. `SalesTable`, `DirPartyTable`, `CustInvoiceJour`), Copilot **must** read its metadata from `K:\AosService\PackagesLocalDirectory` before making any assertion about standard behaviour.

---

## Triage Workflow

```
Step 1 → Read Bug
Step 2 → Analyse Your Model (primary)
Step 3 → Determine Design Details (ADO Wiki)
Step 4 → Update Bug Fields (if design found)
   ↓ no issue in Your Model?
Step 5 → Check Full Codebase (fallback)
Step 6 → Add Discussion Comment + Close Triage task
```

---

## Step 1 — Read the Bug

Retrieve the following fields from the ADO Bug work item before doing anything else.

| ADO Field | What to extract |
|---|---|
| **Title** | One-line symptom |
| **Description** | Full problem statement |
| **Repro Steps** | Exact sequence to reproduce |
| **System Info / Environment** | Version, legal entity, dataset |
| **Attachments / Screenshots** | Visual evidence of the failure |

**Required output before proceeding:** Write a 2–3 sentence plain-language summary of the bug.

---

## Step 2 — Analyse in Your Model (Primary Check)

Search for the root cause **exclusively within `Your Model`** first.

### 2a — Identify Candidate Objects

Based on the description and repro steps, list every object in `Your Model` that may be involved:

- Classes and methods
- Tables and fields
- Forms and data sources
- Data entities
- Extensions (table/form/class extensions, CoC, EventHandlers)

### 2b — Inspect the Code

Look specifically for:

- Logic errors or missing condition guards
- Incorrect field mappings or wrong EDT usage
- Wrong enum values or hardcoded values
- Broken Chain of Command (CoC) — missing `next` call, wrong signature
- EventHandler registrations that fire at the wrong time
- Table extension fields not initialised correctly

### 2c — Cross-Reference Standard Metadata

If a `Your Model` object **extends or overlays** a standard object:

1. Open the base implementation under `K:\AosService\PackagesLocalDirectory`
2. Confirm whether the defect is in the customisation or is inherited from standard
3. Note the **package/model** of the standard object (e.g. `ApplicationSuite`, `Directory`, `Ledger`)

### 2d — State the Finding

Report:

```
Object type   : <Class | Table | Form | DataEntity | Extension>
Object name   : <Full object name>
Method/Field  : <Specific method or field>
Root cause    : <One sentence description of what is wrong>
Standard base : <Base object and model, if applicable>
```

---

## Step 3 — Determine Design Details

Once candidate objects are identified, locate the **ADO Wiki design document** for the feature.

1. Search the wiki using the object name, feature name, or functional area
2. Extract the following from the design document:

| Design Field | Description |
|---|---|
| **Design Details** | Functional identifier for the feature (e.g. `AR-001`) |
| **WorkStream** | Work-stream tag for the project localisation (e.g. `AR_Localisation`) |

> **If the design document cannot be located:**
> Stop and ask the user to provide the wiki link or confirm the feature name. Do not proceed to Step 4 until this is resolved.

---

## Step 4 — Update Bug Fields

If design details were found in Step 3, update the ADO Bug work item:

| ADO Field | Source |
|---|---|
| **Design Details** | Value from design document |
| **Module** | Value from design document |

After updating, confirm with a note such as:

> *Updated `Design Details` to `-AR-001` and `Module` to `AR_Localisation` based on the Sales Invoice posting design document.*

---

## Step 5 — Fallback: Check Full Codebase

**Only enter this step if Step 2 found no issue in `Your Model`.**

Broaden the search to all models under:

```
K:\AosService\PackagesLocalDirectory\
```

Repeat the same analysis as Step 2 across all packages — both standard and custom.

Required output:

- Explicitly state: *"No issue found in Your Model."*
- Name the actual **model/package** where the root cause resides
- Provide the same structured finding as Step 2d

---

## Step 6 — Update the Bug & Close the Triage Task

This step is **mandatory** regardless of which path was taken above.

### 6a — Add Discussion Comment to the Bug (Main Task)

Post the following structured comment in the **Discussion** text box of the Bug work item:

```
**Triage Summary**

**Root Cause Location:**   <Model> → <Object type> → <Object name> → <Method/Field>
**Description of Issue:**  <1–2 sentence explanation of what is wrong and why>
**Design Reference:**       <ADO Wiki link — or "Not found, needs review">
**Design Details:**        <value — or "N/A">
**Module:**           <value — or "N/A">
**Next Recommended Action:**  <Specific fix suggestion or next investigation step>
```

### 6b — Close the Triage Child Task (`Triage`)

1. Find the child task linked to the Bug whose title begins with `Triage`
2. Set **State** → `Closed` (or `Done` per your team process)
3. Add a brief closing note in the task's Discussion box, e.g.:

   > *Triage complete. Root cause and summary posted in parent Bug #\<ID\> discussion. See triage summary comment dated \<date\>.*

---

## General Rules for Copilot

| Rule | Detail |
|---|---|
| **Your Model first** | Always investigate `Your Model` before broadening to the full codebase |
| **No guessing** | Verify every object name against the actual file system path before reporting |
| **Cite specific code** | Always name the class, method, and relevant line context — never generalise |
| **Flag ambiguity early** | If repro steps are insufficient, ask one targeted clarifying question before proceeding |
| **Use D365 terminology** | Use terms: *extension*, *CoC*, *EventHandler*, *EDT*, *Base Enum*, *data entity* |
| **Attribute standard objects** | Always note the model/package for any standard object referenced |
| **No partial updates** | Do not update ADO fields unless the design document is confirmed |

---

## Discussion Comment — Quick Reference Template

Copy this template when posting the triage summary:

```markdown
**Triage Summary**

**Root Cause Location:** [Model] → [Object type] → [Object name] → [Method/Field]
**Description of Issue:** [What is wrong and why — 1–2 sentences]
**Design Reference:** [ADO Wiki URL or "Not found — needs review"]
**Design Details:** [Value or N/A]
**Module:** [Value or N/A]
**Next Recommended Action:** [Fix suggestion or next step]
