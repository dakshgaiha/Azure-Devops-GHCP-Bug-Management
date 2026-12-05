## 1. Prerequisites

| Item | Requirement |
|---|---|
| Visual Studio | 2022 **17.14 or later** recommended (agent mode and MCP support need a recent build) |
| Workloads | .NET desktop development, plus the **Dynamics 365 Finance and Operations developer tools** on the dev VM |
| Copilot license | GitHub Copilot Business/Enterprise (via your GitHub org) or an individual plan |
| Azure DevOps | Org and project access (Basic license or higher) with permission to contribute to the repo |
| Node.js | v18+ (only if you use the Azure DevOps MCP server) |

## 5. Optional: Azure DevOps MCP server (work items inside Copilot Chat)

This lets Copilot agent mode read and update bugs directly.

Create `.mcp.json` in your solution folder (or `%USERPROFILE%\.mcp.json` for all solutions):

```json
{
  "inputs": [
    {
      "id": "ado_org",
      "type": "promptString",
      "description": "Azure DevOps organization name (e.g. contoso)"
    }
  ],
  "servers": {
    "azure-devops": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp", "${input:ado_org}"]
    }
  }
}
```

Then:

1. Reopen the solution; in Copilot Chat switch to **Agent** mode.
2. Click the **tools** icon and confirm the `azure-devops` tools appear.
3. Authenticate when prompted (browser sign-in with your Entra account).
4. Test with: *"List the active bugs assigned to me in project `<ProjectName>`."*
