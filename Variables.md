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
| [`:following`](./Variables-Following.md) | Forward | Visible to siblings that come **after** this object *(default)* |
| [`:up`](./Variables-Up.md) | Upward | Visible to **parent** objects |
| [`:down`](./Variables-Down.md) | Downward | Visible to **child** objects |
| [`:siblings`](./Variables-Siblings.md) | Lateral | Visible to **all** siblings (before and after) |
| [`:global`](./Variables-Global.md) | Everywhere | Visible to **all** objects in the grammar |
| [`:hook`](./Variables-Hook.md) | Targeted | Visible to a specifically **hooked** object |

---

## Detailed Pages

**Types:**
- [Path Variables `<<"path">>`](./Variables-Path.md)
- [Reference Variables `<<'name'>>`](./Variables-Reference.md)
- [Uppercase Variables `<<NAME>>`](./Variables-Uppercase.md)
- [Variable Declarations](./Variable-Declarations.md)

**Scoping:**
- [`:following`](./Variables-Following.md) · [`:up`](./Variables-Up.md) · [`:down`](./Variables-Down.md) · [`:siblings`](./Variables-Siblings.md) · [`:global`](./Variables-Global.md) · [`:hook`](./Variables-Hook.md)

---

> **Next:** [Variable Declarations](./Variable-Declarations.md) - How variables are declared in grammar definitions.
