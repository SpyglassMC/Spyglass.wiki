# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing around commas in block states. No matter what the settings are, spaces after trailing commas are always removed.

- (object) Root.
    - `before`: (number) the number of spaces before the comma.
    - `after`: (number) the number of spaces after the comma.

# Examples

## Default

```json
{
    "blockStateCommaSpacing": { "before": 0, "after": 1 }
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling, powered=true]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling ,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling , powered=true]
```

## Dense

```json
{
    "blockStateCommaSpacing": { "before": 0, "after": 0 }
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling, powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling ,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling , powered=true]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
