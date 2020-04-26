# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Enforce the type of NBT string quotation marks.

- (`"always single"`): always uses single quotation marks (`'`).
- (`"always double"`): always uses double quotation marks (`"`).
- (`"prefer single"`): always uses single quotation marks (`'`) unless there are single quotation marks in the string.
- (`"prefer double"`): always uses double quotation marks (`"`) unless there are double quotation marks in the string.

# Examples

## Default

```json
{
    "nbtStringQuoteType": ["warning", "prefer double"]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {CustomName: "123"}
summon minecraft:armor_stand ~ ~ ~ {CustomName: '"foo"'}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {CustomName: '123'}
summon minecraft:armor_stand ~ ~ ~ {CustomName: "\"foo\""}
```

## Always Double

```json
{
    "nbtStringQuoteType": ["warning", "always double"]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {CustomName: "123"}
summon minecraft:armor_stand ~ ~ ~ {CustomName: "\"foo\""}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {CustomName: '123'}
summon minecraft:armor_stand ~ ~ ~ {CustomName: '"foo"'}
```

## Disabled

```json
{
    "nbtStringQuoteType": null
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {CustomName: "123"}
summon minecraft:armor_stand ~ ~ ~ {CustomName: "\"foo\""}
summon minecraft:armor_stand ~ ~ ~ {CustomName: '123'}
summon minecraft:armor_stand ~ ~ ~ {CustomName: '"foo"'}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
