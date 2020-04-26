# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce the suffix of NBT long tags.

- (`"l"`)
- (`"L"`)

# Examples

## Default

```json
{
    "nbtLongSuffix": "L"
}
```

### 👍 Good
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1L}
```

### 👎 Bad
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1l}
```

## l

```json
{
    "nbtLongSuffix": "l"
}
```

### 👍 Good
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1l}
```

### 👎 Bad
```mcfunction
summon minecraft:zombie ~ ~ ~ {DeathLootTableSeed: 1L}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
