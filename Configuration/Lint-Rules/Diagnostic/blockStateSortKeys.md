# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Enforce the values in a block state to be sorted by the keys.

- (`"alphabetically"`): sorted alphabetically, case-insensitively.

# Examples

## Default

```json
{
    "blockStateSortKeys": null
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[powered=true,face=ceiling]
```

## Alphabetically

```json
{
    "blockStateSortKeys": ["warning", "alphabetically"]
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[powered=true,face=ceiling]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
