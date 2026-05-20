# Grammar & Subgrammar Structure

Crodox uses a file-based grammar structure where files can include subgrammars to compose complex language definitions.

---

## File Composition

```mermaid
graph TD
    MAIN["<b>File.xy</b><br/>&lt;~ &quot;FROM1&quot;.xy ~&gt;"]
    MAIN --> OA["objectA"]
    MAIN --> OB["objectB"]
    MAIN --> SERVICE["<b>File.service.xy</b><br/>&lt;~ &quot;FROM2&quot;.service.xy ~&gt;"]
    MAIN --> OE["objectE"]
    MAIN --> MODULE["<b>File.module.xy</b><br/>&lt;~ &quot;FROM3&quot;.module.xy ~&gt;"]

    SERVICE --> OC["objectC"]
    SERVICE --> OD["objectD"]

    MODULE --> OF["objectF"]
    MODULE --> OG["objectG"]

    style MAIN fill:#4a90d9,color:#fff
    style SERVICE fill:#7b68ee,color:#fff
    style MODULE fill:#7b68ee,color:#fff
```

---

## How It Works

Files can nest subgrammars using the file syntax. Each subgrammar **inherits** objects from its parent scope and adds its own definitions.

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

> **Rule:** Objects defined at the top level are visible in **all** subgrammars. Objects defined within a subgrammar are only visible within **that** subgrammar's scope.

---

> **See also:** [Dependency Structure](Dependency-Structure) — How objects form dependency trees.
