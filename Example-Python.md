# Example: Python

This page demonstrates a Crodox grammar definition for **Python** (`.py`) files.

> **Work in progress:** This grammar is not complete. It is a starting point meant to be extended and adapted to your project.

> **Tip:** You can generate this definition automatically using the [Template Generator](https://github.com/crodox-app/Wiki/wiki/Template-Generator):
> ```
> python crodox_template_generator.py python
> ```

---

## Full Definition

```
<~"FROM".py~>

    <*comment_line*> # -->> \n <*>
    <*comment_block*> <| """ -->> """ <||> ''' -->> ''' |> <*>

    <*()*> ( <---> ) <*>
    <*[]*> [ <---> ] <*>
    <*{}*> { <---> } <*>

    <:import:>
        import <<name:up>> <| as <<name:up>> <||> |> \n
    <:>

    <:from_import:>
        from <<"FROM">> import <| <<name:up>> <||> ( <? <<name:up>> <| , <||> |> ?> ) |> \n
    <:>

    <:decorator:>
        @ <<'name'>> <| ( <? <| <<'name'>> <||> ' <<'name'>> ' <||> " <<'name'>> " <||> <<name>> |> <| , <||> |> ?> ) <||> |> \n
    <:>

    <:variable:>
        <<name>> <| : <<'name'>> <||> |> = -->> \n
    <:>

    <:parameter:>
        <<name>> <| : <<'name'>> <||> |> <| = -->> <| , <||> ) |> <||> <| , <||> ) |> |>
    <:>

    <:function:>
        <| async <||> |> def <<name:up>> ( <? <-{parameter}-> ?> ) -->> :
    <:>

    <:class:>
        class <<name:up>> <| ( <? <<'name'>> <| , <||> |> ?> ) <||> |> :
    <:>

    <:return:>
        return -->> \n
    <:>

    <:raise:>
        raise <<'name'>> ( -->> ) \n
    <:>

    <:if:>
        if -->> :
    <:>

    <:elif:>
        elif -->> :
    <:>

    <:else:>
        else :
    <:>

    <:for:>
        for <<name>> in -->> :
    <:>

    <:while:>
        while -->> :
    <:>

    <:try:>
        try :
    <:>

    <:except:>
        except <| <<'name'>> <| as <<name>> <||> |> <||> |> :
    <:>

    <:finally:>
        finally :
    <:>

    <:with:>
        with -->> as <<name>> :
    <:>

    <:assert:>
        assert -->> \n
    <:>

    <:pass:>
        pass \n
    <:>

<~>
```

---

## Breakdown

### Structural Objects (Hidden)

| Object | Description |
|---|---|
| `comment_line` | Single-line comments (`# ... \n`) using [Jump](https://github.com/crodox-app/Wiki/wiki/Jump-Instructions) |
| `comment_block` | Docstrings / block comments (`""" ... """` or `''' ... '''`) |
| `()`, `[]`, `{}` | Structural delimiters for grouping, lists, and dicts |

### Import Objects

| Object | Description |
|---|---|
| `import` | `import module` with optional `as alias` - uses [`:up` scope](https://github.com/crodox-app/Wiki/wiki/Variables-Up) so the name is visible to all siblings |
| `from_import` | `from module import name` - uses [path variable](https://github.com/crodox-app/Wiki/wiki/Variables-Path) `<<"FROM">>` for cross-file dependency |

### Decorators

| Object | Description |
|---|---|
| `decorator` | `@name(args)` - uses [reference variable](https://github.com/crodox-app/Wiki/wiki/Variables-Reference) `<<'name'>>` to link to the decorator definition without overwriting |

### Functions & Classes

| Object | Description |
|---|---|
| `parameter` | Function parameter with optional type annotation and default value - used as a [Reference](https://github.com/crodox-app/Wiki/wiki/References) inside `function` |
| `function` | `def name(params):` with optional `async` and return type annotation. Uses [`:up` scope](https://github.com/crodox-app/Wiki/wiki/Variables-Up) and [typed sub-body](https://github.com/crodox-app/Wiki/wiki/Sub-bodies) `<-{parameter}->` for params |
| `class` | `class Name(bases):` with optional inheritance list. Uses `<-function->` [typed sub-body](https://github.com/crodox-app/Wiki/wiki/Sub-bodies) so methods depend on the class but not vice versa |

### Variables & Assignments

| Object | Description |
|---|---|
| `variable` | `name = value` with optional type annotation (`: Type`) |

### Control Flow

| Object | Description |
|---|---|
| `if` / `elif` / `else` | Conditional blocks |
| `for` | For loop - captures the loop variable `<<name>>` |
| `while` | While loop |
| `try` / `except` / `finally` | Exception handling - `except` captures the exception type and optional alias |
| `with` | Context manager - captures the alias `<<name>>` |
| `return` | Return statement |
| `raise` | Raise statement - references the exception class |
| `assert` | Assert statement |
| `pass` | Pass placeholder |

### Key Patterns Used

- **No braces:** Python uses `:` + indentation instead of `{ }`, so sub-bodies use `: <--->` to capture indented blocks
- **[`:up` scope](https://github.com/crodox-app/Wiki/wiki/Variables-Up):** Used for imports, functions, and classes so they are visible to all siblings (matching Python's module-level scoping)
- **[References](https://github.com/crodox-app/Wiki/wiki/References):** `<-{parameter}->` keeps parameters as variable contributors to the function, not as child nodes
- **[Or Statements](https://github.com/crodox-app/Wiki/wiki/Or-Statements):** Used for `async`/sync, optional type annotations, and string quote styles
- **[Jump](https://github.com/crodox-app/Wiki/wiki/Jump-Instructions):** Used for comments and expression skipping (`-->> \n`)
