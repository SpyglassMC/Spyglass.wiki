# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce the suffix of NBT short tags.

- (`"s"`)
- (`"S"`)

# Examples

## Default

```json
{
    "nbtShortSuffix": "s"
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767s}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767S}
```

## S

```json
{
    "nbtShortSuffix": "S"
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767S}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Fire: 32767s}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
