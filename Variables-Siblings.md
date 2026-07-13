# Variables: `:siblings` Scope

The `:siblings` scope makes a variable visible **only** for siblings' elements - no downstream visibility.

## Syntax

```
<< name:siblings >>
```

## Example

```javascript
class C1 ( ) {
  aaa();
  {
    aaa();
    aaa();
  }
  aaa();
}
```

### With `:siblings` scope

```
<:sub:> { <-ref,sub-> } <:>
<:ref:>  <<name:siblings>> ( ) ; <:>
```

The `aaa` variable is visible to sibling elements at the same level, but **not** to elements nested inside child blocks.

### Compared to default (`:following`)

```
<:sub:> { <-ref,sub-> } <:>
<:ref:>  <<name>> ( ) ; <:>
```

With default scope, `aaa` would also be visible inside the nested `{ }` block (downstream elements).

---

> **See also:** [`:following`](./Variables-Following.md) · [`:up`](./Variables-Up.md) · [`:down`](./Variables-Down.md) · [`:global`](./Variables-Global.md) · [`:hook`](./Variables-Hook.md)
