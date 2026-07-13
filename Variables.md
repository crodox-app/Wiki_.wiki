# Variables

Variables capture tokens from parsed source code and are the foundation of Crodox's dependency resolution system. How a variable is declared determines its type, scope, and behavior.

---

## Scoping Model

```mermaid
graph TB
    GLOBAL["🌐 :global<br/>Visible everywhere"]

    UP["⬆️ :up<br/>Parent objects"]
    SIBLINGS["↔️ :siblings<br/>All siblings"]
    FOLLOWING["➡️ :following<br/>Following siblings<br/><i>(default)</i>"]
    DOWN["⬇️ :down<br/>Child objects"]
    HOOK["🪝 :hook<br/>Hooked object"]

    CURRENT(("Current<br/>Object"))

    CURRENT --> UP
    CURRENT --> DOWN
    CURRENT --> SIBLINGS
    CURRENT --> FOLLOWING
    CURRENT --> GLOBAL
    CURRENT --> HOOK

    style CURRENT fill:#e67e22,color:#fff
    style FOLLOWING fill:#27ae60,color:#fff
    style GLOBAL fill:#4a90d9,color:#fff
```

---

## Variable Types

| Syntax | Type | Creates Dependency | Overwrites |
|--------|------|--------------------|-----------|
| `<< var >>` | Standard | ✅ | ✅ |
| `<< "path" >>` | Path | - | - |
| `<< 'var' >>` | Reference | ✅ | ❌ |
| `<< VAR >>` | Uppercase | ❌ | ✅ |

---

## Scope Reference

| Scope | Direction | Description |
|-------|-----------|-------------|
| [`:following`](https://github.com/crodox-app/Wiki/wiki/Variables-Following) | Forward | Visible to siblings that come **after** this object *(default)* |
| [`:up`](https://github.com/crodox-app/Wiki/wiki/Variables-Up) | Upward | Visible to **parent** objects |
| [`:down`](https://github.com/crodox-app/Wiki/wiki/Variables-Down) | Downward | Visible to **child** objects |
| [`:siblings`](https://github.com/crodox-app/Wiki/wiki/Variables-Siblings) | Lateral | Visible to **all** siblings (before and after) |
| [`:global`](https://github.com/crodox-app/Wiki/wiki/Variables-Global) | Everywhere | Visible to **all** objects in the grammar |
| [`:hook`](https://github.com/crodox-app/Wiki/wiki/Variables-Hook) | Targeted | Visible to a specifically **hooked** object |

---

## Detailed Pages

**Types:**
- [Path Variables `<<"path">>`](https://github.com/crodox-app/Wiki/wiki/Variables-Path)
- [Reference Variables `<<'name'>>`](https://github.com/crodox-app/Wiki/wiki/Variables-Reference)
- [Uppercase Variables `<<NAME>>`](https://github.com/crodox-app/Wiki/wiki/Variables-Uppercase)
- [Variable Declarations](https://github.com/crodox-app/Wiki/wiki/Variable-Declarations)

**Scoping:**
- [`:following`](https://github.com/crodox-app/Wiki/wiki/Variables-Following) · [`:up`](https://github.com/crodox-app/Wiki/wiki/Variables-Up) · [`:down`](https://github.com/crodox-app/Wiki/wiki/Variables-Down) · [`:siblings`](https://github.com/crodox-app/Wiki/wiki/Variables-Siblings) · [`:global`](https://github.com/crodox-app/Wiki/wiki/Variables-Global) · [`:hook`](https://github.com/crodox-app/Wiki/wiki/Variables-Hook)

---

> **Next:** [Variable Declarations](https://github.com/crodox-app/Wiki/wiki/Variable-Declarations) - How variables are declared in grammar definitions.
