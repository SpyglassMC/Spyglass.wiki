# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether there should be a trailing comma after the last key-value pair in NBT compounds or not.

- (boolean)

# Examples

## Default

```json
{
    "nbtCompoundTrailingComma": false
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b,}
```

## True

```json
{
    "nbtCompoundTrailingComma": true
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b,}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
