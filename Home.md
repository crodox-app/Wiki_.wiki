# Crodox Documentation

**Changing Software Development for Good — Simplifying the Complex**

Welcome to the official Crodox documentation. Crodox is a grammar definition tool that lets you describe how source code is structured — files, objects, variables, and their relationships — so it can be parsed, queried, and understood.

---

## How It Works

```mermaid
graph LR
    subgraph "Grammar Definition"
        FILE["<b>File</b><br/><code>&lt;~ file.xy ~&gt;</code>"]
        VOBJ["<b>Visible Object</b><br/><code>&lt;: name :&gt;</code>"]
        HOBJ["<b>Hidden Object</b><br/><code>&lt;* name *&gt;</code>"]
        FILE --> VOBJ
        FILE --> HOBJ
    end

    subgraph "Inside Objects"
        VAR["<b>Variable</b><br/><code>&lt;&lt; var &gt;&gt;</code>"]
        SUB["<b>Sub-body</b><br/><code>&lt;---&gt;</code>"]
        REF["<b>Reference</b><br/><code>&lt;-{ref}-&gt;</code>"]
        OR["<b>Or Statement</b><br/><code>&lt;| a &lt;||&gt; b |&gt;</code>"]
        REP["<b>Repeat</b><br/><code>&lt;? ... ?&gt;</code>"]
        JUMP["<b>Jump</b><br/><code>--&gt;&gt; target</code>"]
    end

    VOBJ --> VAR
    VOBJ --> SUB
    VOBJ --> REF
    VOBJ --> OR
    VOBJ --> REP
    VOBJ --> JUMP

    subgraph "Output"
        TREE["Dependency<br/>Tree"]
        QUERY["Query<br/>Language"]
    end

    VAR --> TREE
    TREE --> QUERY

    style FILE fill:#4a90d9,color:#fff
    style VOBJ fill:#7b68ee,color:#fff
    style HOBJ fill:#888,color:#fff
    style VAR fill:#e67e22,color:#fff
    style TREE fill:#27ae60,color:#fff
    style QUERY fill:#27ae60,color:#fff
```

---

## Quick Start

| Step | Topic | Description |
|:----:|-------|-------------|
| 1 | [Getting Started](Getting-Started) | Sign in, link GitHub, create your first template |
| 2 | [Syntax Overview](Syntax-Overview) | All grammar elements at a glance |
| 3 | [Objects](Objects) | Visible `<: :>` and hidden `<* *>` building blocks |
| 4 | [Sub-bodies](Sub-bodies) | Nesting child objects inside parents |
| 5 | [References](References) | Reusing objects without nesting |
| 6 | [Variables](Variables) | Capturing tokens and controlling scope |
| 7 | [Query Language](Query-Language) | Querying the dependency tree |

---

## Full Reference

### Core Concepts

| Page | Description |
|------|-------------|
| [Syntax Overview](Syntax-Overview) | Complete syntax reference table |
| [Objects](Objects) | Visible vs. hidden objects |
| [Sub-bodies](Sub-bodies) | `<--->` child object nesting |
| [References](References) | `<-{ref}->` object substitution |
| [Or Statements](Or-Statements) | `<\| a <\|\|> b \|>` alternatives |
| [Repeat Statements](Repeat-Statements) | `<? ... ?>` repeating patterns |
| [Jump Instructions](Jump-Instructions) | `-->>` skip to target |

### Grammar Structure

| Page | Description |
|------|-------------|
| [Grammar & Subgrammar Structure](Grammar-and-Subgrammar-Structure) | File composition and subgrammar nesting |
| [Dependency Structure](Dependency-Structure) | How objects form dependency trees |

### Variables & Scoping

| Page | Description |
|------|-------------|
| [Variables Overview](Variables) | All variable types and scoping rules |
| [Declarations](Variable-Declarations) | How variables are declared |
| [Path `<<"path">>`](Variables-Path) | File path references |
| [Reference `<<'name'>>`](Variables-Reference) | Dependency-creating references |
| [Uppercase `<<NAME>>`](Variables-Uppercase) | Overwrite variables |
| [Scope: `:following`](Variables-Following) | Default forward scope |
| [Scope: `:up`](Variables-Up) | Parent scope |
| [Scope: `:down`](Variables-Down) | Child scope |
| [Scope: `:siblings`](Variables-Siblings) | Sibling scope |
| [Scope: `:global`](Variables-Global) | Global scope |
| [Scope: `:hook`](Variables-Hook) | Hook scope |

### Advanced

| Page | Description |
|------|-------------|
| [Query Language](Query-Language) | Querying parsed dependency trees |

### Examples

| Language | Description |
|----------|-------------|
| [Angular](Example-Angular) | Multi-file grammar (`.ts`, `.html`, `.css`, `.module.ts`, `.service.ts`, `.component.ts`) |
| [Python](Example-Python) | Single-file grammar with indentation-based scoping |
| [T-SQL](Example-TSQL) | SQL grammar with `BEGIN ... END` sub-bodies |

### Tools

| Tool | Description |
|------|-------------|
| [Template Generator](Template-Generator) | Python CLI to generate starter Crodox definitions |

---

<sub>Crodox Software GmbH · An der Mauer 4, 73479 Ellwangen, Germany · [www.crodox.com](http://www.crodox.com)</sub>
