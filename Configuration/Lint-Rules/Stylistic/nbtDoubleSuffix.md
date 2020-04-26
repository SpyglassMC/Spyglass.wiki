# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce the suffix of NBT double tags.

- (`"d"`)
- (`"D"`)

# Examples

## Default

```json
{
    "nbtDoubleSuffix": "d"
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0D}
```

## D

```json
{
    "nbtDoubleSuffix": "D"
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0D}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
