# Variables

Variables in Crodox capture tokens from parsed source code and participate in the dependency resolution system.

## Variable Declaration Forms

| Syntax | Description |
|--------|-------------|
| `<< variable >>` | Standard variable (default `:following` scope) |
| `<< "path" >>` | File path reference |
| `<< 'variable' >>` | Reference variable (creates dependency, no overwrite) |
| `<< VARIABLE >>` | Uppercase variable (overwrites, no dependency) |
| `<< variable:hook >>` | Hook scope |
| `<< variable:global >>` | Global scope |
| `<< variable:up >>` | Up scope |
| `<< variable:siblings >>` | Siblings scope |
| `<< variable:down >>` | Down scope |
| `<< variable:following >>` | Following scope (default) |

## Detailed Pages

- [Path Variables `<<"path">>`](Variables-Path)
- [Reference Variables `<<'name'>>`](Variables-Reference)
- [Uppercase Variables `<<NAME>>`](Variables-Uppercase)
- [Scoping: `:following`](Variables-Following)
- [Scoping: `:up`](Variables-Up)
- [Scoping: `:down`](Variables-Down)
- [Scoping: `:siblings`](Variables-Siblings)
- [Scoping: `:global`](Variables-Global)
- [Scoping: `:hook`](Variables-Hook)
