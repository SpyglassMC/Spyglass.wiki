# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing after semicolons in NBT arrays. No matter what the setting is, spaces after the semicolon are always removed if the array is empty.

- (object) Root.
    - `after`: (number) the number of spaces after the semicolon.

# Examples

## Default

```json
{
    "nbtArraySemicolonSpacing": { "after": 1 }
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;0, 1, 2, 3]}
```

## Dense

```json
{
    "nbtArraySemicolonSpacing": { "after": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;0, 1, 2, 3]}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
