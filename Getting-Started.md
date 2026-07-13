# Getting Started

This guide walks you through setting up Crodox and creating your first grammar template.

---

## Step 1 - Sign In

![Login Screen](https://raw.githubusercontent.com/wiki/crodox-app/Wiki/images/login.png)

1. Open the Crodox app at your organization's URL
2. Enter your **email address** and click **Send verification code**
3. Verify with your GitHub Enterprise account (see [Sign-Up](./Sign-Up.md) for details)

---

## Step 2 - Set Up Your Profile

After signing in, you land on the **Github** tab.

1. Enter a **user name** and click **save**
2. Click **Re-link GitHub** to connect your GitHub account
3. Sign in to GitHub Enterprise and **Authorize** the Crodox-DEV app

Once authorized, the page shows "GitHub account linked" with your GitHub username.

---

## Step 3 - Create a Template

Switch to the **Template** tab. This is where you define your Crodox grammar.

You have three options:

| Method | How |
|--------|-----|
| **Paste from wiki** | Copy an example definition (e.g., [Angular](./Example-Angular.md), [Python](./Example-Python.md), [T-SQL](./Example-TSQL.md)) into the text editor |
| **Import** | Click **import** to load a `.crodox` file |
| **Write from scratch** | Write your grammar directly in the editor using the [Syntax Overview](./Syntax-Overview.md) |

Click **save** when done. The parser validates your template:

- **Valid** → The template is saved and ready to use
- **Error** → The parser shows an error message. Refer to the [Syntax Overview](./Syntax-Overview.md) and the grammar documentation to fix it

> **Tip:** Use the [Template Generator](./Template-Generator.md) to generate a starter template for your language.

---

## Step 4 - Create a Workbench

Switch to the **Workbench** tab.

1. Enter a name for your workbench (e.g., `Angular`)
2. Click **create**

The workbench opens with your template linked. You can now select a repository to test against. After saving, Crodox begins **parsing** the repository using your grammar definition.

> **Note:** Creation and parsing may take a few seconds. Performance will improve in the release version.

---

## Step 5 - Browse Parsed Results

After parsing completes (shown as a green **"Finished at ..."** message), the results view opens:

1. **Select a repository** from the dropdown at the top
2. **Browse parsed files** - each file from the repository is listed with a checkbox
3. **Inspect file details** - click on a file to see its parsed structure in the detail panel on the right
4. Use the **toggle** in the top right to switch between views

---

## Step 6 - Query the Structure

At the bottom of the results view, you can **search and query** the parsed dependency tree using the [Query Language](./Query-Language.md).

This lets you filter and find specific objects, dependencies, and relationships across your codebase.

---

## Step 7 - Slice into Pull Requests

Switch to the **Workbench** tab to work with the parsed structure:

- Select files and objects to group into logical units
- Slice the repository into separate **pull requests** based on the dependency structure
- Each PR represents a self-contained change set informed by the dependency graph

---

## App Overview

```mermaid
graph TD
    LOGIN["Sign In<br/><i>Email + Code</i>"] --> PROFILE["Set Up Profile<br/><i>Username + GitHub</i>"]
    PROFILE --> TEMPLATE["Create Template<br/><i>Write / Import / Paste</i>"]
    TEMPLATE --> PARSE["Save & Parse<br/><i>Validates grammar</i>"]
    PARSE -->|"Error"| FIX["Fix Syntax<br/><i>See Troubleshooting</i>"]
    FIX --> TEMPLATE
    PARSE -->|"Valid"| WORKBENCH["Create Workbench<br/><i>Link repository</i>"]
    WORKBENCH --> BROWSE["Browse Results<br/><i>File list + details</i>"]
    BROWSE --> QUERY["Query Structure<br/><i>Search dependency tree</i>"]
    BROWSE --> SLICE["Slice into PRs<br/><i>Group changes</i>"]

    style LOGIN fill:#4a90d9,color:#fff
    style TEMPLATE fill:#7b68ee,color:#fff
    style PARSE fill:#e67e22,color:#fff
    style WORKBENCH fill:#27ae60,color:#fff
    style BROWSE fill:#27ae60,color:#fff
    style QUERY fill:#27ae60,color:#fff
    style SLICE fill:#27ae60,color:#fff
```

---

## What's Next?

- Learn the grammar syntax: [Syntax Overview](./Syntax-Overview.md)
- Understand the building blocks: [Objects](./Objects.md), [Sub-bodies](./Sub-bodies.md), [Variables](./Variables.md)
- See complete examples: [Basics](./Example-Basics.md), [Angular](./Example-Angular.md), [Python](./Example-Python.md), [T-SQL](./Example-TSQL.md)
- Analyse your own repository: [Analysing a Repository](./Analysing-a-Repository.md)
- See a worked analysis: [Repo Analysis](./Repo-Analysis.md)
- Generate starter templates: [Template Generator](./Template-Generator.md)

---

## Troubleshooting

### Common Syntax Errors

If the parser rejects your template, check for these common mistakes:

| Error | Cause | Fix |
|-------|-------|-----|
| Unclosed element | Missing closing tag (`<:>`, `<*>`, `<~>`, `|>`, `?>`) | Ensure every opening tag has a matching close |
| Empty jump target | `-->>` followed by an or-statement with an empty branch (`<||>`) | Use a concrete literal after `-->>` (e.g., `\n`, `)`, `;`) |
| Invalid jump target | `-->>` not followed by any token | Add a stop token: `-->> \n` |
| Missing variable delimiters | `<< >>` not properly closed | Check that every `<<` has a matching `>>` |
| Empty reference | `<-{}->` with no object names | List at least one object: `<-{name}->` |
| Unclosed or-statement | `<|` without matching `|>` | Add the closing `|>` |
| Unclosed repeat | `<?` without matching `?>` | Add the closing `?>` |

### Parsing Errors

If the template is valid but parsing fails on your repository:

| Symptom | Cause | Fix |
|---------|-------|-----|
| Parsing hangs | Grammar is too broad or has infinite loops | Review [Repeat Statements](./Repeat-Statements.md) - ensure repeats have proper terminators |
| Objects not found | Grammar doesn't match the actual source code | Compare your definition against the real file syntax |
| Wrong dependencies | Variable scoping is incorrect | Review [Variables](./Variables.md) - check `:following`, `:up`, `:down` scopes |
| Files not linked | Path variable name doesn't match file grammar name | Ensure `<~"FROM".ts~>` and `<<"FROM".ts>>` share the same name - see [Path Variables](./Variables-Path.md) |
