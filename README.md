# GitHub Copilot integration with Azure Devops for Bug Management in Dynamics 365 Finance & Operations
> AI-assisted bug triage, root-cause analysis, and fix proposals for D365 F&O using GitHub Copilot.
 ## Overview
This project documents how GitHub Copilot (GHCP) for VS 2022 can be integrated with Azure Devops to manage bugs for
Dynamics 365 Finance & Operations (F&O) implementations. It covers the
reusable prompts,  specific instructions for checking custom and standard objects of Microsoft  that help the team resolve defects
faster and more consistently.
## Objectives
- Reduce time from bug report to triage
- Standardize root-cause analysis for X++ and configuration issues
- Improve fix quality through consistent Copilot context and review practices
- ## Scope
| In scope | Out of scope |
|---|---|
| X++ customizations and extensions | Standard Microsoft code changes |
| Data entities, SSRS reports, workflows | Production data fixes |
| Configuration and security issues | Infrastructure incidents |

```mermaid
flowchart LR
  A[Bug logged] --> B[Copilot triage]
  B --> C[Root-cause analysis]
  C --> D[Fix proposal]
  D --> E[Human review / PR]
  E --> F[Generate Test Cases & close]
```
