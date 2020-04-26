# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Whether to quote string arguments or not.

- (`false`): only quotes when necessary.
- (`true`): always quotes.

# Examples

## Default

```json
{
    "nbtStringQuote": ["warning", true]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: ["foo"]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["crazy tag"]}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: [foo]}
```

## False

```json
{
    "nbtStringQuote": ["warning", false]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: [foo]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["crazy tag"]}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: ["foo"]}
```

## Disabled

```json
{
    "nbtStringQuote": null
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Tags: [foo]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["foo"]}
summon minecraft:armor_stand ~ ~ ~ {Tags: ["crazy tag"]}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
