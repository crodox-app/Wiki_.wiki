# Example: C#

This page demonstrates a Crodox grammar definition for **C#** projects, covering `.cs` files with classes, structs, enums, fields, methods, and common control flow patterns.

> **Work in progress:** This grammar is not complete. It is a starting point meant to be extended and adapted to your project.

---

## Full Definition

```
<~"FILE".cs~>

    <:bracing1:> { <---> } <:>
    <:bracing2:> ( <---> ) <:>
    <:bracing3:> [ <---> ] <:>

    <:string1:> <| $ <||> |> ' -->> ' <:>
    <:string2:> <| $ <||> |> " -->> " <:>
    <:string3:> <| $ <||> |> ' -->> ' <:>

    <:using_systemA:> using System <? . <<'namespace'>> ?> ; <:>
    <:using_systemB:> using Microsoft <? . <<'namespace'>> ?> ; <:>
    <:using_statement:> using <| <<namespace:@:dot>> ; <||> ( <---> ) { <---> } |> <:>

    <:namespace:> namespace <<namespace:#:dot>> ; <:>
    <:comment_line:> // -->> \n <:>
    <:comment_block:> /* -->> */ <:>

    <:def:>
        <| string <||> int <||> <<'name'>> |>
        <| < <---> > <||> |>
        <<'name'>> <| ( <---> ) <||> |> <| , <||> ; <||> |>
    <:>

    <:statment:>
        <<'name'>> = <<'name'>> <| ; <||> |>
    <:>

    <:struct:>
        <| private <||> public |>
        <? <| readonly <||> partial <||> ref |> ?>
        struct <<name:up>> { <---> }
    <:>

    <:class_ext:>
        <? [ <---> ] ?>
        <| private <||> public |>
        <? <| protected <||> internal <||> file <||> unsafe <||> static <||> partial <||> abstract <||> sealed <||> readonly <||> ref |> ?>
        <| class <||> record <||> interface |>
        <| struct <||> |>
        <<name:up>>
        <? <| readonly <||> struct |> ?>
        <| < <---> > <||> |>
        <| <||> ( <---> ) |>
        <| : <? <<name:§:dot>> <| < <---> > <||> |> <| , <||> |> ?> <||> |>
        <?
            where <<name:§:dot>> : <? <| class <||> struct <||> new <||> <<name:§:dot>> |> <| ( <---> ) <||> |> <|, <||> |> ?>
        ?>
        <| { <-comment_line, comment_block, field_ext, enum_definition, indexer, generics_1-> } <||> ; |>
    <:>

    <:enum_definition:>
        <| public <||> protected <||> internal <||> private <||> |>
        <| partial <||> |>
        <| abstract <||> |>
        <| sealed <||> |>
        enum <<name:up>> { <? <<'name'>> <| , <||> |> ?> }
    <:>

    <:indexer:>
        public
        <| int <||> string <||> bool <||> double |>
        <| [ <| <? , ?> <||> |> ] <||> |>
        this [
            <? <| int <||> string <||> bool <||> double <||> long |> <<name:§:dot>> <| , <||> |> ?>
        ] {
            get { <---> }
            <| set { <---> } <||> |>
        }
    <:>

    <:ref:>
        <| await <||> |>
        <<name:§:dot>>
        <| < <---> > <||> |>
        <| ( <---> ) <? . <<'name'>> <| < <---> > <||> |> <| ( <---> ) <||> |> ?> <||> |>
        <| <||> switch { <---> } |>
        <| , <||> ; <||> \n <||> |>
    <:>

    <:generics_1:>
        <| [ <---> ] <||> |>
        <| public <||> private |> <| <<name:§:dot>> <||> |> <<'name'>> ( <---> )
        <| <||> \n |>
        { <---> }
    <:>

    <:generics_2:>
        <| public <||> private <||> |>
        <| <<name:§:dot>> <||> |> <<name:up>> <| ( <---> ) <||> |> <| ; <||> \n |>
    <:>

    <:var:>
        <| await <||> |>
        <| using <||> |>
        <| var <||> const <||> <<name:§:dot>> <||> |>
        <<'name'>> <| ( <---> ) <||> |> = <| new <||> |> <-{bracing1, bracing2, bracing3, string1, string2, string3, ref}-> <| ; <||> \n <||> |>
    <:>

    <:field_ext:>
        <? [ <---> ] ?>
        <| private <||> public |>
        <? <| internal <||> protected <||> static <||> abstract <||> ref <||> readonly <||> volatile <||> const <||> required <||> virtual <||> override <||> sealed <||> new <||> async <||> partial |> ?>
        <| int <||> string <||> bool <||> double <||> void <||> <<name:§:dot>> |>
        <| < <---> > <||> |>
        <| ? <||> |>
        <| [ <| <? , ?> <||> |> ] <||> |>
        <<name:up>>
        <| <||> ( <---> ) |>
        <| <||> { <-comment_line, comment_block, field_ext, enum_definition, indexer-> } |>
        <| <| = <||> => |> <-{bracing1, bracing2, bracing3, string1, string2, string3, ref, var}-> <||> ; <||> |>
    <:>

    <:throw:>
        throw <| <||> new |> <-{var, ref}->
    <:>

    <:if:>
        if ( <---> ) <-{var}->
    <:>

    <:switch:>
        switch ( <---> )
        {
            <? case <-{string1, string2, string3}-> :
                <--->
            ?>
            default :
                <--->
        }
    <:>

    <:return:>
        return <-{var, ref}->
    <:>

    <:try:>
        try { <---> } catch ( <---> ) { <---> }
    <:>

<~>
```

---

## Breakdown

### File Definition

| Element | Description |
|---|---|
| `<~"FILE".cs~>` | Matches all `.cs` files. The path variable `"FILE"` enables cross-file linking. |

### Structural Helpers

| Object | Type | Description |
|---|---|---|
| `bracing1` | Visible | Matches `{ ... }` blocks |
| `bracing2` | Visible | Matches `( ... )` parentheses |
| `bracing3` | Visible | Matches `[ ... ]` brackets |
| `string1` | Visible | Single-quoted strings, with optional `$` interpolation prefix |
| `string2` | Visible | Double-quoted strings, with optional `$` interpolation prefix |
| `string3` | Visible | Single-quoted strings (alternate) |
| `comment_line` | Visible | Single-line comment `//` using [Jump](Jump-Instructions) |
| `comment_block` | Visible | Block comment `/* */` using [Jump](Jump-Instructions) |

### Using and Namespace

| Object | Description |
|---|---|
| `using_systemA` | `using System.X.Y;` - references System namespaces via `<<'namespace'>>` |
| `using_systemB` | `using Microsoft.X.Y;` - references Microsoft namespaces |
| `using_statement` | General `using` - either a namespace import with `<<namespace:@:dot>>` or a `using (...)` resource disposal block |
| `namespace` | File-scoped namespace declaration with `<<namespace:#:dot>>` |

### Type Definitions

| Object | Description |
|---|---|
| `class_ext` | Classes, records, interfaces, and structs with full modifier support (access, static, abstract, sealed, partial, etc.), generics, inheritance, and `where` constraints. Body allows comments, fields, enums, indexers, and methods. |
| `struct` | Simple struct definition with access modifier and optional `readonly`/`partial`/`ref` |
| `enum_definition` | Enum with access modifiers and repeated enum members via `<<'name'>>` |

### Members

| Object | Description |
|---|---|
| `field_ext` | Fields, properties, and methods - supports attributes `[...]`, all C# modifiers, generic return types, nullable `?`, array `[]`, body `{ }`, and initializer `= ...` or expression body `=> ...` |
| `generics_1` | Public/private methods with optional attributes and body `{ ... }` |
| `generics_2` | Short member declarations (auto-properties, method signatures) |
| `indexer` | Indexer property `this[...]` with get/set accessors |

### Expressions and Statements

| Object | Description |
|---|---|
| `def` | Simple definitions - type + name with optional generics and parameters |
| `statment` | Assignment `name = name` |
| `ref` | Method calls and member access chains with optional `await`, generics, fluent calls, and `switch` expressions |
| `var` | Variable declarations with `var`/`const`/typed, optional `await`/`using`, `new`, and structured [reference sub-body](Sub-bodies) `<-{...}->` |

### Control Flow

| Object | Description |
|---|---|
| `if` | If statement with condition and variable sub-body |
| `switch` | Switch statement with repeated `case` branches (matching strings) and `default` |
| `try` | Try/catch block |
| `throw` | Throw statement with optional `new` |
| `return` | Return statement with variable or reference sub-body |

---

## Key Techniques

| Technique | Used In | Description |
|---|---|---|
| [Reference sub-body](Sub-bodies) `<-{...}->` | `var`, `field_ext`, `return`, `throw` | Limits which object types can appear inside the sub-body |
| [One-sided sub-body](Sub-bodies) `<-A,B->` | `class_ext`, `field_ext` | Only specific named types are allowed as children |
| [Or statement](Or-Statements) with empty branch | `class_ext`, `field_ext` | Makes modifiers and parts optional |
| [Repeat](Repeat-Statements) `<? ?>` | `using_systemA`, `enum_definition`, `class_ext` | Repeats dotted names, enum members, generic constraints |
| [Jump](Jump-Instructions) `-->>` | `string1`, `string2`, `string3`, `comment_line`, `comment_block` | Skips over string and comment content |
| [Dot separator](Variables) `:dot`, `:§:dot` | `namespace`, `using_statement`, `ref`, `field_ext` | Captures dotted names like `System.Collections.Generic` |
| [`:up` scope](Variables-Up) | `class_ext`, `struct`, `enum_definition`, `field_ext`, `generics_2` | Makes names visible to parent and older siblings |
| [Reference variable](Variables-Reference) `<<'name'>>` | `using_systemA`, `using_systemB`, `def`, `ref`, `var` | Creates dependency without overwriting |

---

> **See also:** [Angular Example](Example-Angular) - [Python Example](Example-Python) - [T-SQL Example](Example-TSQL) - [Syntax Overview](Syntax-Overview)
