# Template

The **Template** tab is where you write and manage your Crodox grammar definition.

---

## Overview

| Element | Description |
|---------|-------------|
| **Project** | Name of the current project |
| **Repository** | Linked GitHub repository |
| **Editor** | Text area for the grammar definition |
| **export** | Export the current template as a `.crodox` file |
| **import** | Import a `.crodox` file into the editor |
| **save** | Save and validate the template |

---

## Writing a Template

You have three options to get a grammar definition into the editor:

| Method | Description |
|--------|-------------|
| **Paste from wiki** | Copy an example from the wiki ([Angular](./Example-Angular.md), [Python](./Example-Python.md), [T-SQL](./Example-TSQL.md)) |
| **Import** | Click **import** to load a `.crodox` file from disk |
| **Write from scratch** | Write your grammar using the [Syntax Overview](./Syntax-Overview.md) |

> **Tip:** Use the [Template Generator](./Template-Generator.md) to generate a starter template for your language.

---

## Saving and Validation

When you click **save**, the parser validates your grammar:

- **Valid** - The template is saved. You can now use it in a [Workbench](./App-Workbench.md) to parse repositories.
- **Error** - The parser rejects the template. Check the [Troubleshooting](./Getting-Started.md#troubleshooting) section for common fixes.

---

## Export / Import

- **export** - Downloads the current template as a `.crodox` file for sharing or backup
- **import** - Loads a `.crodox` file into the editor, replacing the current content

---

> **See also:** [Workbench](./App-Workbench.md) - Parse repositories with your template · [Syntax Overview](./Syntax-Overview.md) - Grammar element reference
