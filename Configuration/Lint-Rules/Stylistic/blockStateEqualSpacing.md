# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing around equal signs in block states.

- (object) Root.
    - `before`: (number) the number of spaces before the equal sign.
    - `after`: (number) the number of spaces after the equal sign.

# Examples

## Default

```json
{
    "blockStateEqualSpacing": { "before": 0, "after": 0 }
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face= ceiling]
setblock ~ ~ ~ minecraft:stone_button[face =ceiling]
setblock ~ ~ ~ minecraft:stone_button[face = ceiling]
```

## Spacious

```json
{
    "blockStateEqualSpacing": { "before": 1, "after": 1 }
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face = ceiling]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling]
setblock ~ ~ ~ minecraft:stone_button[face= ceiling]
setblock ~ ~ ~ minecraft:stone_button[face =ceiling]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
