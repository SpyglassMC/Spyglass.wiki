# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether there should be a trailing comma after the last number in NBT lists or not.

- (boolean)

# Examples

## Default

```json
{
    "nbtListTrailingComma": false
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d,]}
```

## True

```json
{
    "nbtListTrailingComma": true
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d,]}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Pos: [0.0d, 0.0d, 0.0d]}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
