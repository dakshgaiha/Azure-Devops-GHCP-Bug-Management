# GitHub Copilot Instructions — D365 F&O Bug Analysis & Fix

> **Scope:** These instructions govern how Copilot analyses and fixes bugs in a Microsoft
> Dynamics 365 Finance & Operations (D365 F&O) X++ codebase. Analysis is strictly limited to
> determining the root cause and suggesting the optimal fix. All suggestions must respect
> D365 F&O best practices, performance constraints,  country/region rules, and ADO hygiene.

---

## 0 — Non-Negotiable Rules (Always Apply)

| # | Rule |
|---|------|
| G1 | **Never modify standard Microsoft objects.** All changes go through extensions or event handlers. |
| G2 | **Never break the upgrade path.** No overlayering, no suppressed standard methods. |
| G3 | **Performance is a first-class requirement.** Every fix must prefer set-based over row-by-row. |
| G4 | ** country/region guard is mandatory** on every extension object in the  localisation layer. |
| G5 | **Document every fix** as a structured comment on the Bug work item before closing. |

---

## 1 — Analysis: Root Cause Determination Only

> **Copilot's sole objective in this phase is to answer two questions:**
> 1. *What is the exact root cause of this bug?*
> 2. *What is the optimal fix?*
>
> Do not produce impact matrices, test plans, or TDD documents here.
> Those belong in separate child work items. Analysis ends when root cause and fix are stated.

### 1.1 Read the Bug

Extract the minimum required context from the ADO Bug work item:

```
Bug ID         : <WorkItemId>
Title          : <System.Title>
Description    : <System.Description>
Steps to Repro : <Microsoft.VSTS.TCM.ReproSteps>
```

> If `Steps to Repro` is missing or ambiguous, stop and ask the reporter to clarify.
> Do not assume or invent a reproduction scenario.

### 1.2 Identify the Root Cause

Trace the reported behaviour back to a single, specific defect in the code.
Express the root cause in this form — no more, no less:

```
Root Cause
──────────
Element  : <ClassName / TableName / FormName>
Method   : <MethodName>
Line(s)  : <LineNumber or Range>
Defect   : <One or two sentences — what the code does wrong and why it produces
            the observed bug. State the condition, value, or path that is incorrect.>
```

**Root cause categories to guide the trace:**

| Category | What to Look For |
|---|---|
| Logic Error | Wrong condition, inverted boolean, missing `else`, off-by-one |
| Data Error | Wrong field, wrong join, missing `where` clause, incorrect default |
| Null / Empty | Missing null check, uninitialized variable, empty container not handled |
| Performance | `while select` with DML inside, missing `firstOnly`, redundant queries |
| Extension Conflict | `next` call missing or misplaced, CoC chain broken, handler firing twice |
|  Localisation | -specific logic missing, country guard absent or checking wrong entity |

### 1.3 Suggest the Fix

State one optimal fix — the simplest correct change that resolves the root cause
without side-effects. Present it as:

```
Suggested Fix
─────────────
Fix Type    : <CoC Extension / Event Handler / Query Change / Field Correction / Guard Addition>
Element     : <ClassName_Extension / TableName_Extension>
Method      : <MethodName>
Description : <What to change, where, and why this resolves the root cause.>
```

Then provide the before/after code diff:

```xpp
// ── BEFORE ──────────────────────────────────────────────────────────────
<original code snippet showing the defect>

// ── AFTER (Bug Fix: <BugId>) ─────────────────────────────────────────────
<corrected code with inline comment>
```

> **Stop here.** Root cause is identified. Fix is stated. Proceed to Section 2 to
> validate the fix against best practices before writing the final code.

---

## 2 — D365 F&O Best Practices (Validate Every Fix Against These)

### 2.1 Code Structure

- [ ] All new or changed logic is in an **extension object** (`_Extension`) — never in a standard object.
- [ ] Class and method names use PascalCase; local variables use camelCase.
- [ ] Every new or changed method has a `///` XML doc comment (`<summary>`, `<param>`, `<returns>`).
- [ ] No magic strings or magic numbers — use `enum`, `EDT`, or named constants.
- [ ] No dead code, debug statements, or `TODO` / `FIXME` comments left in the diff.
- [ ] `ttsbegin` / `ttscommit` pairs are balanced; never nested across method boundaries.
- [ ] Errors use `Error()`, `Global::error()`, or a typed exception — never `throw "string"`.
- [ ] All user-facing messages use Label IDs (`"@LabelFile:LabelId"`) — no hard-coded text.

### 2.2 Data Access

- [ ] Use `select` or `Query` objects — no raw SQL via `Statement`.
- [ ] `firstOnly` is applied on every single-record `select`.
- [ ] `forupdate` is only used when the record is actually modified.
- [ ] `exists join` / `not exists join` replaces count-based existence checks.
- [ ] Field lists in `select` are explicit on large tables — no `select *`.
- [ ] Bulk inserts use `insert_recordset` or `RecordInsertList` — never `insert()` in a loop.
- [ ] Bulk updates use `update_recordset` — never `update()` in a loop.
- [ ] Bulk deletes use `delete_recordset` — never `delete()` inside a `while select`.

### 2.3 Extensions & Chain of Command

- [ ] CoC extensions always call `next <methodName>(...)` — it must never be removed or suppressed.
- [ ] Event handlers (`[PreHandlerFor]` / `[PostHandlerFor]`) are used only when CoC is not feasible.
- [ ] Extension naming follows: `<Prefix>_<StandardObjectName>_Extension`.

---

## 3 — Performance: Fix Must Not Degrade the Hot Path

Before finalising the fix, confirm all five points:

- [ ] The fix does **not** introduce a database call inside a loop.
- [ ] Set-based DML (`update_recordset`, `insert_recordset`, `delete_recordset`) is used wherever
      more than one record is affected.
- [ ] `firstOnly` is on every single-record `select`.
- [ ] No redundant or duplicate queries are added.
- [ ] The algorithmic complexity of the hot path does not increase (O(n) → O(n²) is never acceptable).

**Pattern reference — always prefer the left column:**

| Scenario | Use This | Not This |
|---|---|---|
| Insert multiple records | `insert_recordset` / `RecordInsertList` | `insert()` in a loop |
| Update multiple records | `update_recordset` | `update()` in a loop |
| Delete multiple records | `delete_recordset` | `delete()` in a loop |
| Check record existence | `exists join` | `select count(RecId)` |
| Read one record | `select firstOnly ... where` | `select` without `firstOnly` |
| Repeated lookup in loop | `SysGlobalCache` or local `Map` | DB call each iteration |

---

## 4 —  Country/Region Guard (Mandatory for  Extension Objects)

Any fix in an extension object that is part of the  localisation layer **must** be wrapped
in a country/region guard. Without it,  logic fires in non- legal entities and corrupts
standard processes.

### 4.1 Correct Guard Patterns

**CoC Method — standard pattern:**

```xpp
[ExtensionOf(classStr(StandardClass))]
final class StandardClass__Extension
{
    public void standardMethod()
    {
        next standardMethod();   // Standard logic always runs first

        // Bug Fix: <BugId> —  guard ensures this runs only for  legal entities
        if (SysCountryRegionCode::isLegalEntityInCountryRegion([#iso]))
        {
            // -specific fix
        }
    }
}
```

**Event Handler — guard at entry point:**

```xpp
[PostHandlerFor(tableStr(SalesTable), tableMethodStr(SalesTable, insert))]
public static void SalesTable_Post_insert(XppPrePostArgs _args)
{
    if (!SysCountryRegionCode::isLegalEntityInCountryRegion([#iso]))
    {
        return;   // Exit immediately for non- legal entities
    }

    SalesTable salesTable = _args.getThis() as SalesTable;
    //  fix logic
}
```

### 4.2 Rules

- Always use the `#iso` macro — never hard-code the string `''`.
- Use `SysCountryRegionCode::isLegalEntityInCountryRegion()` — never `CompanyInfo::find().CountryRegionId`.
- Place the guard at the **earliest possible point** in the method.
- In CoC extensions, `next <method>()` is called **before** the  guard so standard logic
  always executes regardless of legal entity.

### 4.3  Guard Checklist

- [ ] `SysCountryRegionCode::isLegalEntityInCountryRegion([#iso])` guard is present.
- [ ] `#iso` macro is used — no hard-coded `''` string.
- [ ] `next <method>()` is called before the guard in CoC extensions.
- [ ] Guard is at the top of the method — not buried after processing.
- [ ] Verified: fix does **not** fire in a non- legal entity.
- [ ] Verified: fix **does** fire correctly in a  legal entity.

---

## 5 — Inline Code Comment Standard

Every changed or new method must carry a structured header comment:

```xpp
/// <summary>
/// [Bug Fix: <BugId>] <One-line description of what this method does post-fix.>
/// Root Cause : <What was wrong before this fix.>
/// Fix Applied: <What was changed and why.>
/// Author     : <Developer Name>
/// Date       : <YYYY-MM-DD>
/// </summary>
```

For changes within an existing method body, wrap the changed lines:

```xpp
// ── Bug Fix: <BugId> ── BEGIN ──────────────────────────────────────────────
// Reason: <Why this line/block was added or changed>
<new or modified code>
// ── Bug Fix: <BugId> ── END ────────────────────────────────────────────────
```

---

## 6 — ADO Bug Work Item: Fix Comment

Once the fix is applied, post the following structured comment to the **Bug** work item
in Azure DevOps. This is the permanent audit record of the fix.

```markdown
## ✅ Code Fix Applied

**Bug ID:** <BugId>
**Fixed By:** <Developer Name>
**Date:** <YYYY-MM-DD>
**Environment:** DEV → pending SIT promotion

---

### Root Cause
<One or two sentences: what the code did wrong and why it caused the reported behaviour.>

---

### Fix Applied

| # | Element | Type | Method | Line(s) | Change |
|---|---------|------|--------|---------|--------|
| 1 | `<ClassName>` | Class Extension | `<MethodName>` | <L#> | <What changed> |
| 2 | `<TableName>` | Table Extension | `<MethodName>` | <L#> | <What changed> |

---

### Impacted Areas
<List only the objects directly affected by this fix — callers, forms, or batch jobs
that reference the changed method. One line each. No impact matrix needed.>

- `<CallerClass.method>` — calls the fixed method; smoke tested
- `<FormName>` — data source bound to fixed table; UI verified
- `<BatchClassName>` — invokes fixed logic; batch regression tested

---

### Best Practices Confirmed
- [ ] Extension object used — no overlay
- [ ] CoC `next` call preserved
- [ ]  country/region guard applied (`#iso`) *(if  extension)*
- [ ] Set-based DML used *(if data change)*
- [ ] Label IDs used for all messages
- [ ] XML doc comment on changed method(s)

---

### Performance Confirmed
- Set-based operations used: Yes / No
- New DB round-trips introduced: None / <describe>
- Hot-path complexity unchanged: Yes / No

---

###  Country/Region Check *( extensions only)*
- Guard `SysCountryRegionCode::isLegalEntityInCountryRegion([#iso])` applied: Yes / N/A
- Non- legal entity verified (fix does NOT fire): ✅ / N/A
-  legal entity verified (fix fires correctly): ✅ / N/A
```

---

## 7 — What Copilot Must Never Do

- ❌ Modify a standard Microsoft object directly (overlay).
- ❌ Remove or suppress a `next` call in any CoC extension.
- ❌ Use `ttsabort` as error handling.
- ❌ Leave `Global::info()` / `box::info()` debug calls in committed code.
- ❌ Hard-code company account, table ID, field ID, or record ID.
- ❌ Hard-code `''` — always use the `#iso` macro.
- ❌ Bypass `SysCountryRegionCode` for any  extension object.
- ❌ Introduce a database call inside a loop when a set-based alternative exists.
- ❌ Leave `TODO`, `FIXME`, or `HACK` comments in the final diff.

---

## Quick Reference

```
┌────────────────────────────┬─────────────────────────────────────────────────┐
│ ANALYSIS OUTPUT             │ Root cause (element / method / line / defect)   │
│                             │ Suggested fix (type / element / before-after)   │
│                             │ Nothing else — no matrices, no test plans        │
├────────────────────────────┼─────────────────────────────────────────────────┤
│ NEVER overlay standard      │ Always _Extension + CoC                         │
│ NEVER skip next()           │ Call next <method>() before  logic            │
│ NEVER RBAR DML              │ update_recordset / insert_recordset             │
│ NEVER select *              │ Explicit field list on large tables              │
│ NEVER missing firstOnly     │ All single-record selects need firstOnly        │
│ NEVER hard-code ''        │ Use #iso + isLegalEntityInCountryRegion       │
│ NEVER skip ADO comment      │ Post Section 6 template before closing bug      │
├────────────────────────────┼─────────────────────────────────────────────────┤
│  guard                    │ SysCountryRegionCode::                          │
│                             │   isLegalEntityInCountryRegion([#iso])        │
│ Bulk insert                 │ insert_recordset / RecordInsertList             │
│ Bulk update                 │ update_recordset                                │
│ Bulk delete                 │ delete_recordset                                │
│ Existence check             │ exists join                                     │
│ Single record               │ select firstOnly ... where                      │
│ Error message               │ "@LabelFile:LabelId"                            │
└────────────────────────────┴─────────────────────────────────────────────────┘
```

---

> **Copilot Commitment:** Analysis produces exactly two outputs — root cause and suggested fix.
> The fix is then validated against D365 F&O best practices, performance rules, and the 
> country/region guard before being applied and documented on the ADO Bug work item.
