# Crodox Documentation

**Changing Software Development for Good - Simplifying the Complex**

Welcome to the official Crodox documentation. Crodox is a grammar definition tool that lets you describe how source code is structured - files, objects, variables, and their relationships - so it can be parsed, queried, and understood.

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
| 1 | [Getting Started](./Getting-Started.md) | Sign in, link GitHub, create your first template |
| 2 | [Syntax Overview](./Syntax-Overview.md) | All grammar elements at a glance |
| 3 | [Objects](./Objects.md) | Visible `<: :>` and hidden `<* *>` building blocks |
| 4 | [Sub-bodies](./Sub-bodies.md) | Nesting child objects inside parents |
| 5 | [References](./References.md) | Reusing objects without nesting |
| 6 | [Variables](./Variables.md) | Capturing tokens and controlling scope |
| 7 | [Query Language](./Query-Language.md) | Querying the dependency tree |

---

## Full Reference

### Core Concepts

| Page | Description |
|------|-------------|
| [Syntax Overview](./Syntax-Overview.md) | Complete syntax reference table |
| [Objects](./Objects.md) | Visible vs. hidden objects |
| [Sub-bodies](./Sub-bodies.md) | `<--->` child object nesting |
| [References](./References.md) | `<-{ref}->` object substitution |
| [Or Statements](./Or-Statements.md) | `<\| a <\|\|> b \|>` alternatives |
| [Repeat Statements](./Repeat-Statements.md) | `<? ... ?>` repeating patterns |
| [Jump Instructions](./Jump-Instructions.md) | `-->>` skip to target |

### Grammar Structure

| Page | Description |
|------|-------------|
| [Grammar & Subgrammar Structure](./Grammar-and-Subgrammar-Structure.md) | File composition and subgrammar nesting |
| [Dependency Structure](./Dependency-Structure.md) | How objects form dependency trees |

### Variables & Scoping

| Page | Description |
|------|-------------|
| [Variables Overview](./Variables.md) | All variable types and scoping rules |
| [Declarations](./Variable-Declarations.md) | How variables are declared |
| [Path `<<"path">>`](./Variables-Path.md) | File path references |
| [Reference `<<'name'>>`](./Variables-Reference.md) | Dependency-creating references |
| [Uppercase `<<NAME>>`](./Variables-Uppercase.md) | Overwrite variables |
| [Scope: `:following`](./Variables-Following.md) | Default forward scope |
| [Scope: `:up`](./Variables-Up.md) | Parent scope |
| [Scope: `:down`](./Variables-Down.md) | Child scope |
| [Scope: `:siblings`](./Variables-Siblings.md) | Sibling scope |
| [Scope: `:global`](./Variables-Global.md) | Global scope |
| [Scope: `:hook`](./Variables-Hook.md) | Hook scope |

### Advanced

| Page | Description |
|------|-------------|
| [Query Language](./Query-Language.md) | Querying parsed dependency trees |

### Examples

| Language | Description |
|----------|-------------|
| [Angular](./Example-Angular.md) | Multi-file grammar (`.ts`, `.html`, `.css`, `.module.ts`, `.service.ts`, `.component.ts`) |
| [Python](./Example-Python.md) | Single-file grammar with indentation-based scoping |
| [T-SQL](./Example-TSQL.md) | SQL grammar with `BEGIN ... END` sub-bodies |

### Tools

| Tool | Description |
|------|-------------|
| [Template Generator](./Template-Generator.md) | Python CLI to generate starter Crodox definitions |

---

<sub>Crodox Software GmbH · An der Mauer 4, 73479 Ellwangen, Germany · [www.crodox.com](http://www.crodox.com)</sub>
