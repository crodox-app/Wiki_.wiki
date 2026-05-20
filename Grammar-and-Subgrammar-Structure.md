# Grammar & Subgrammar Structure

Crodox uses a file-based grammar structure where files can include subgrammars to compose complex language definitions.

## File Composition

Files can nest subgrammars using the file syntax. Each subgrammar inherits objects from its parent scope and adds its own definitions.

### Example

```
<~"FROM1".xy~>
    <*objectA*> objectA <*>
    <*objectB*> objectB <*>

    <~"FROM2".service.xy~>
         <*objectC*> objectC <*>
         <*objectD*> objectD <*>
    <~>

    <*objectE*> objectE <*>

    <~"FROM3".module.xy~>
         <*objectF*> objectF <*>
         <*objectG*> objectG <*>
    <~>
<~>
```

### Resulting Visibility

| File | Visible Objects |
|------|----------------|
| `File.xy` | objectA, objectB, objectE |
| `File.service.xy` | objectA, objectB, objectC, objectD, objectE |
| `File.module.xy` | objectA, objectB, objectE, objectF, objectG |

Objects defined at the top level of a file are visible in all subgrammars. Objects defined within a subgrammar are only visible within that subgrammar's scope.
