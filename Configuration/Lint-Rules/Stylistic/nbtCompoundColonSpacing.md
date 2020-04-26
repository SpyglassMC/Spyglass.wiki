# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing around colons in NBT compounds.

- (object) Root.
    - `before`: (number) the number of spaces before the colon.
    - `after`: (number) the number of spaces after the colon.

# Examples

## Default

```json
{
    "nbtCompoundColonSpacing": { "before": 0, "after": 1 }
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible:1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible : 1b}
```

## Dense

```json
{
    "nbtCompoundColonSpacing": { "before": 0, "after": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible:1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible : 1b}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
