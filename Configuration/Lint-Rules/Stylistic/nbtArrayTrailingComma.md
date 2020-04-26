# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether there should be a trailing comma after the last number in NBT arrays or not.

- (boolean)

# Examples

## Default

```json
{
    "nbtArrayTrailingComma": false
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3,]}
```

## True

```json
{
    "nbtArrayTrailingComma": true
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3,]}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
