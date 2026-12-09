# GitHub Copilot Instructions: Create Child Task Work Items for an Incident in Azure DevOps

## Overview

When an Incident work item is created or identified in Azure DevOps, automatically create the following child Task work items linked to it. These tasks represent the standard correction and review pipeline that must be completed for every incident.

---

## Child Tasks to Create

For every Incident, create 5 child work items of type **Task** with the following titles, in order:

| Order | Task Title |
|---|---|
| 1 | Functional Design Document|
| 2 | Technical Design Document|
| 3 | Implementation |
| 4 | Unit Testing|
| 5 | UAT|

---

## Instructions for Copilot

### Trigger Condition

- Trigger this workflow when a user asks to create child tasks for an Incident or when an Incident work item ID is provided.

### Step-by-Step Actions

1. Accept the Incident Work Item ID from the user (e.g., `#1`).
2. For each task in the list above, call the Azure DevOps REST API (or use the `az boards work-item create` CLI) to:
   - Create a new work item of type **Task**
   - Set the title to the corresponding task name from the table above
   - Set the parent link to the provided Incident work item ID using relation type `System.LinkTypes.Hierarchy-Reverse`
   - Set the initial state to **To Do**
3. Confirm creation by returning the newly created work item IDs and titles to the user.

---

## Azure DevOps REST API Reference

### Create a Work Item

```
PATCH https://dev.azure.com/{organization}/{project}/_apis/wit/workitems/$Task?api-version=7.1
```

**Request Body (JSON Patch):**

```json
[
  {
    "op": "add",
    "path": "/fields/System.Title",
    "value": "Functional Design"
  },
  {
    "op": "add",
    "path": "/fields/System.State",
    "value": "To Do"
  },
  {
    "op": "add",
    "path": "/relations/-",
    "value": {
      "rel": "System.LinkTypes.Hierarchy-Reverse",
      "url": "https://dev.azure.com/{organization}/{project}/_apis/wit/workItems/{incidentId}",
      "attributes": {
        "comment": "Child task of Incident #{incidentId}"
      }
    }
  }
]
```

Repeat this request for each of the 5 tasks, substituting the appropriate title each time.

---

## Azure CLI Alternative

```bash
# Set variables
ORG="https://dev.azure.com/{organization}"
PROJECT="{project}"
INCIDENT_ID="{incidentId}"

# Task titles
TASKS=(
  "Functional Design Document"
  "Technical Design"
  "Implementation"
  "Unit Testing"
  "UAT"
)

# Create each child task
for TITLE in "${TASKS[@]}"; do
  az boards work-item create \
    --title "$TITLE" \
    --type "Task" \
    --project "$PROJECT" \
    --org "$ORG" \
    --discussion "Child task created for Incident #$INCIDENT_ID"

  # Note: Link to parent separately using the work-item relation add command
  # after capturing the newly created work item ID from the above command output
done
```

---

## Validation Rules

- All 5 child tasks must be created for every Incident; none are optional.
- Each task must be linked to the parent Incident using the `Hierarchy-Reverse` relation (child-to-parent link).
- Initial state for all tasks must be **To Do**.
- Do not duplicate tasks if they already exist as children of the Incident.

---

## Example Output Confirmation

After creation, Copilot should confirm with a summary like:

```
✅ Successfully created 5 child Tasks for Incident #170200:

  - #170275 Functional Design Document  → To Do
  - #170276 Technical Design Document   → To Do
  - #170277 Implementation  → To Do
  - #170278 Unit Testing   → To Do
  - #170279 UAT   → To Do
```

---

## Notes

- Replace `{organization}`, `{project}`, and `{incidentId}` with actual values at runtime.
- This instruction set is intended for use with GitHub Copilot agent mode or a Copilot Extension with Azure DevOps integration.
