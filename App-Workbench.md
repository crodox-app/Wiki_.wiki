# Workbench

The **Workbench** tab lists all your workbenches. A workbench connects a [Template](App-Template) to a GitHub repository and produces a pull request.

```mermaid
flowchart LR
    A[Select Repo] --> B[Select Template]
    B --> C[Create Workbench]
    C --> D[Parsing]
    D --> E[Browse & Select]
    E --> F[PR into GitHub]
```

---

## Creating a Workbench

1. Switch to the **Workbench** tab
2. Enter a name in the text field at the bottom (e.g., `pythontest0106`)
3. Click **create**

Crodox parses the linked repository using the selected [Template](App-Template). The header shows the **Repository** and **Project ID** for the active workbench.

---

## Browsing Results

Once parsing completes, the workbench view shows two panels:

| Panel | Content |
|-------|---------|
| **Left - File tree** | Parsed files and folders, expanded into their grammar objects (e.g., `comment_block`, `import`, `parameter`). Each node has a **checkbox** for selection. |
| **Right - Detail view** | Content of the selected file or object. Shows the actual code matched by the grammar. |

- Expand folders and files to see the parsed structure down to individual grammar objects
- Use the **toggle** in the top right to switch views
- **Check** files or objects to select them for a pull request

---

## Creating a Pull Request

After selecting files and objects with the checkboxes:

- Crodox uses the [Dependency Structure](Dependency-Structure) to ensure the PR is coherent
- The PR is pushed to your linked GitHub repository

---

> **See also:** [Template](App-Template) - Write grammar definitions · [GitHub Integration](App-GitHub) - Link your account
