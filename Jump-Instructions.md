# Jump Instructions

The jump instruction skips all tokens until a **concrete target token** is found. Useful when the content between delimiters is irrelevant to the grammar.

---

## Syntax

```
-->> stopToken
```

> **Rule:** The target must be a **concrete literal** — e.g., `\n`, `)`, `;`, `BEGIN`, `*/`.
>
> The syntax `-->> <| a <||> b |>` is supported — the jump stops at whichever alternative is found first. However, the or-statement **must not** contain an empty branch, since the jump needs a concrete token to stop at.

---

## Examples

| Pattern | Matches |
|---------|---------|
| `// -->> \n` | Single-line comment: from `//` to end of line |
| `/* -->> */` | Block comment: from `/*` to `*/` |
| `( -->> )` | Parenthesized content: skip to closing `)` |
| `' -->> '` | String literal: from `'` to `'` |

### Single-line comment

```
<*comment_line*> // -->> \n <*>
```

### Multi-line comment

```
<*comment_block*> /* -->> */ <*>
```

---

> **Next:** [Variables](Variables) — Capturing tokens and controlling scope.
