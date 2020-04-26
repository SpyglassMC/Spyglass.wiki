# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing around commas in NBT compounds. No matter what the settings are, spaces after trailing commas are always removed.

- (object) Root.
    - `before`: (number) the number of spaces before the comma.
    - `after`: (number) the number of spaces after the comma.

# Examples

## Default

```json
{
    "nbtCompoundCommaSpacing": { "before": 0, "after": 1 }
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b,Marker: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b ,Marker: 1b}
```

## Dense

```json
{
    "nbtCompoundCommaSpacing": { "before": 0, "after": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b,Marker: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b, Marker: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b ,Marker: 1b}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
