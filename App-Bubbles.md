# Bubbles

**Bubbles** are workspaces that connect a grammar template to a GitHub repository. They are the core unit for parsing, browsing, querying, and slicing your codebase.

---

## Creating a Bubble

1. Switch to the **Bubbles** tab
2. Enter a name (e.g., `Angular`)
3. Click **create**

> **Note:** Creation may take a few seconds. Performance will improve in the release version.

---

## Parsing

After creating a Bubble, Crodox parses the linked repository using your [Template](App-Template).

| Status | Indicator |
|--------|-----------|
| Parsing | Hourglass icon with **"Parsing... (started HH:MM:SS)"** in yellow |
| Finished | Checkmark with **"Finished at HH:MM:SS"** in green |

---

## Browsing Results

Once parsing completes:

1. **Select a repository** from the dropdown at the top
2. **Browse parsed files** — each file is listed with a checkbox
3. **Inspect details** — click a file to view its parsed structure in the right panel
4. Use the **toggle** in the top right to switch views

---

## Querying

At the bottom of the results view, use the [Query Language](Query-Language) to search and filter the parsed dependency tree.

---

## Slicing into Pull Requests

Bubbles allow you to slice the parsed repository into separate **pull requests**:

- Select files and objects to group into logical units
- Each PR represents a self-contained change set based on the dependency structure
- The dependency graph ensures PRs are coherent and don't break cross-file relationships

---

## Deleting a Bubble

1. Switch to the **Bubbles** tab
2. Enter the bubble name
3. Click **delete**

---

> **See also:** [Template](App-Template) — Write grammar definitions · [GitHub Integration](App-GitHub) — Link your account
