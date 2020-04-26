# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether there should be a trailing comma after the last key-value pair in block states or not.

- (boolean)

# Examples

## Default

```json
{
    "blockStateTrailingComma": false
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,]
```

## True

```json
{
    "blockStateTrailingComma": true
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
