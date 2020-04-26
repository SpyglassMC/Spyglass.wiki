# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce the suffix of NBT float tags.

- (`"f"`)
- (`"F"`)

# Examples

## Default

```json
{
    "nbtFloatSuffix": "f"
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0f}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0F}
```

## F

```json
{
    "nbtFloatSuffix": "F"
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0F}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {FallDistance: 2.0f}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
