# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce the suffix of NBT byte tags.

- (`"b"`)
- (`"B"`)

# Examples

## Default

```json
{
    "nbtByteSuffix": "b"
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1B}
```

## B

```json
{
    "nbtByteSuffix": "B"
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1B}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
