# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether or not to omit the suffix of NBT double numbers if possible.

- (boolean)

# Examples

## Default

```json
{
    "nbtDoubleOmitSuffix": false
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0}
```

## True

```json
{
    "nbtDoubleOmitSuffix": true
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {damage: 2.0d}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
