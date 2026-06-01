# Bubbles

The **Bubbles** tab lists all your bubbles. A bubble connects a [Template](App-Template) to a GitHub repository and produces a pull request.

```mermaid
flowchart LR
    A[Select Repo] --> B[Select Template]
    B --> C[Create Bubble]
    C --> D[Parsing]
    D --> E[Browse & Query]
    E --> F[PR into GitHub]
```

---

## Creating a Bubble

1. Switch to the **Bubbles** tab
2. Select a **repository** from your [linked GitHub repos](App-GitHub)
3. Select the **template** to apply
4. Click **create**

Crodox parses the repository using the selected template and creates a bubble entry in the list.

| Status | Indicator |
|--------|-----------|
| Parsing | Hourglass icon with **"Parsing... (started HH:MM:SS)"** in yellow |
| Finished | Checkmark with **"Finished at HH:MM:SS"** in green |

---

## Browsing Results

Once parsing completes, click a bubble to inspect the results:

- **Browse parsed files** — each file is listed with a checkbox
- **Inspect details** — click a file to view its parsed structure in the right panel
- Use the **toggle** in the top right to switch views

---

## Querying

At the bottom of the results view, use the [Query Language](Query-Language) to search and filter the parsed dependency tree.

---

## Creating a Pull Request

After reviewing the parsed structure, create a **pull request** directly into your GitHub repository:

- Select the files and objects to include
- Crodox uses the dependency graph to ensure the PR is coherent
- The PR is pushed to your linked GitHub repository

---

## Deleting a Bubble

Click **delete** next to a bubble entry to remove it from the list.

---

> **See also:** [Template](App-Template) — Write grammar definitions · [GitHub Integration](App-GitHub) — Link your account
