# Wiki-Guided Bug Triage with GitHub Copilot and Azure DevOps

## 1. Summary

GitHub Copilot in Visual Studio 2022 is connected to Azure DevOps (ADO) to triage, analyze, and fix bugs in D365 Finance & Operations (F&O). Early versions of this workflow were token-heavy because Copilot had to search the entire repository to find the objects relevant to each bug.

We solved this by creating a **functional knowledge wiki** in ADO. It maps every functionality to its exact objects (classes, forms, tables, extensions, and so on). Each bug work item references a functionality, so Copilot starts with the right objects instead of searching blindly.

This is a lightweight **Retrieval-Augmented Generation (RAG)** pattern: the wiki is the knowledge base, and the work item's functionality reference is the retrieval key.

---

## 2. Problem

| Issue | Impact |
|---|---|
| Copilot scanned the whole repo to locate objects for a bug | High token consumption per bug |
| No prior knowledge of which objects belong to which functionality | Multiple exploratory prompts before analysis could begin |
| Large F&O codebase with many extensions and similar object names | Risk of analyzing the wrong object and proposing off-target fixes |
| Repeated rediscovery for every bug on the same functionality | The same cost is paid again and again |

---

## 3. Solution

### 3.1 Functional knowledge wiki in Azure DevOps

One wiki page per functionality, documented down to object level:

- Functionality name, ID, and business purpose
- Module (GL, AP, AR, SCM, etc.)
- Objects involved: classes, forms, tables, views, data entities, extensions, event handlers, security artifacts, SSRS reports
- Key methods and the role each object plays
- Dependencies and integrations
- Known pitfalls and past bug patterns

A ready-to-use page template is in [Appendix A](#appendix-a-wiki-page-template).

### 3.2 Bug work item references the functionality

Each Bug/Incident work item carries a reference to the functionality (a custom field, tag, or wiki link).

### 3.3 Copilot reads the wiki first

During triage, Copilot:

1. Reads the bug work item from ADO
2. Follows the functionality reference to the wiki page
3. Loads only the listed objects
4. Performs root-cause analysis and proposes a fix within that scope

`````mermaid
flowchart LR
  A[Bug work item in ADO] --> B[Functionality reference]
  B --> C[Wiki page: object-level details]
  C --> D[Copilot loads only listed objects]
  D --> E[Triage and root-cause analysis]
  E --> F[Fix proposal]
`````

---

## 4. How This Reduces Prompts and Tokens

**Before: exploratory approach**

1. "Find where vendor invoice posting is handled"
2. "Search for classes related to this error"
3. "Check these extensions as well"
4. "Now analyze the root cause"
5. "Propose a fix"

**After: wiki-guided approach**

1. "Triage bug #1234 using its functionality wiki page" (Copilot already knows the objects)
2. "Propose a fix"

| Factor | Without wiki | With wiki |
|---|---|---|
| Repo search scope | Entire repository | Only objects listed on the wiki page |
| Context loaded | Large, mostly irrelevant | Small, targeted |
| Discovery prompts | Several per bug | Zero or one |
| Risk of wrong-object analysis | Higher | Lower |
| Reuse across bugs | None | One wiki page serves every bug on that functionality |

**Why token usage drops**

- Fewer files are read into context, which reduces input tokens.
- Fewer back-and-forth prompts means conversation history is re-sent fewer times.
- Focused context reduces noisy or speculative output, so fewer output tokens are spent.
- Knowledge is written once and reused, so discovery cost is paid once per functionality instead of once per bug.

---

## 5. RAG Perspective

### 5.1 What is RAG?

Retrieval-Augmented Generation (RAG) retrieves relevant knowledge from an external source and adds it to the model's prompt before it generates an answer. This grounds the model in your own data instead of relying on its general training or on a blind search.

### 5.2 How this solution maps to RAG

| RAG component | This solution |
|---|---|
| Knowledge base | ADO wiki with object-level functionality details |
| Retrieval | Copilot follows the functionality reference on the bug to the wiki page |
| Augmentation | Wiki content is loaded into Copilot's context |
| Generation | Copilot produces the triage, root cause, and fix proposal |

### 5.3 How it differs from classic RAG

| Aspect | Classic RAG | This solution |
|---|---|---|
| Retrieval method | Embeddings and vector similarity search | Deterministic key (functionality reference) |
| Knowledge source | Auto-ingested and chunked documents | Human-curated wiki pages |
| Result type | Ranked, approximate matches | Exact match |
| Risk | May retrieve similar but wrong chunks | Fails only if the reference is missing or the wiki is stale |
| Infrastructure | Vector store, embedding pipeline | None beyond the ADO wiki |

A fair description: **"a curated knowledge-base retrieval pattern (RAG without a vector store), where the work item's functionality reference acts as the retrieval key."**

### 5.4 Evolving to full RAG

| Step | Action |
|---|---|
| 1 | Index the wiki (and optionally the code) in **Azure AI Search** with embeddings |
| 2 | Use hybrid retrieval: functionality reference for exact lookup, semantic search as fallback when the reference is missing or the bug spans several functionalities |
| 3 | Expose retrieval to Copilot through an **MCP server** so it happens automatically in agent mode |
| 4 | Auto-refresh the index when the wiki or code changes |
| 5 | Feed resolved bugs back in as "known issues" per functionality |

`````mermaid
flowchart LR
  W[ADO Wiki] --> I[Indexer and embeddings]
  C[Repo metadata] --> I
  I --> S[(Azure AI Search)]
  B[Bug work item] --> Q[Query: functionality ref + bug text]
  Q --> S
  S --> R[Top relevant wiki pages and objects]
  R --> G[Copilot: triage and fix]
`````

---

## 6. Measuring the Benefit

Capture these before and after to quantify the improvement:

| Metric | Baseline | With wiki |
|---|---|---|
| Avg. prompts per bug | | |
| Avg. tokens per bug (input + output) | | |
| Avg. time to triage | | |
| % of fixes landing in the correct object first time | | |
| Reopen rate | | |

---

## 7. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Wiki becomes stale as code changes | Make a wiki update part of the PR checklist; review the wiki each release |
| Functionality reference missing on a bug | Make the field mandatory at triage; fall back to repo search |
| Wiki incomplete or wrong | Treat Copilot findings that contradict the wiki as a signal to correct it |
| Fix touches objects outside the listed scope | Allow Copilot to expand scope when evidence requires it, then update the wiki |
| Sensitive data in wiki pages | Keep the wiki free of customer data, credentials, and PII |

---

## 8. Recommended Copilot Instruction

Add this to `.github/copilot-instructions.md` so the behavior is consistent:

`````markdown
# Bug triage rules
- When given a bug work item, first read its Functionality reference.
- Open the matching ADO wiki page and use its Objects table as the starting scope.
- Only search the wider repo if the wiki page is missing, or the evidence points outside the listed objects.
- State which wiki page was used and list any objects added beyond it.
- After a fix, suggest wiki updates if objects or behavior changed.
`````

---

## 9. Future Enhancements

- Auto-generate or refresh wiki pages from F&O metadata using a pipeline
- Expose the wiki through the ADO MCP server so Copilot retrieves pages directly
- Add embeddings-based search for bugs without a functionality reference
- Track token usage per bug on a dashboard to show ongoing savings

---

## Appendix A: Wiki Page Template

`````markdown
# <Functionality Name>

| Field | Value |
|---|---|
| Functionality ID | FUNC-XXX |
| Module | e.g. Accounts Payable |
| Owner / SME | Name |
| Last reviewed | YYYY-MM-DD |
| Related work items | Features / epics |

## 1. Business Purpose
Short description of what this functionality does and who uses it.

## 2. Process Flow
Step-by-step description of the main flow (entry point, key actions, posting or output).

## 3. Objects

| Type | Object name | Model | Role | Key methods |
|---|---|---|---|---|
| Class | `<Prefix>VendInvoicePostService` | MyModel | Orchestrates posting | `run()`, `validate()` |
| Class extension | `VendInvoiceInfoTable_Extension` | MyModel | Adds custom validation | `validateWrite()` |
| Form | `<Prefix>VendInvoiceEntry` | MyModel | Entry UI | `init()`, `clicked()` |
| Table / extension | `VendInvoiceInfoTable.<Prefix>` | MyModel | Custom fields | |
| Data entity | `<Prefix>VendInvoiceEntity` | MyModel | Integration | |
| Event handler | `<Prefix>VendInvoiceHandler` | MyModel | Subscribes to standard events | |
| Security | `<Prefix>VendInvoiceMaintain` | MyModel | Privilege / duty | |
| Report | `<Prefix>VendInvoiceReport` | MyModel | SSRS output | |

## 4. Standard Objects Extended (Chain of Command / events)

| Standard object | Extension type | Our object |
|---|---|---|
| `VendInvoiceInfoTable` | CoC | `VendInvoiceInfoTable_Extension` |

## 5. Dependencies and Integrations
Upstream and downstream functionalities, external systems, batch jobs, and number sequences.

## 6. Configuration
Parameters, feature flags, and setup that influence behavior.

## 7. Known Issues and Past Bug Patterns

| Bug ID | Symptom | Root cause | Fix location |
|---|---|---|---|
| #1234 | Posting fails with error X | Missing null check | `<Prefix>VendInvoicePostService.validate()` |

## 8. Test Notes
Key test scenarios and where unit tests live.
`````
