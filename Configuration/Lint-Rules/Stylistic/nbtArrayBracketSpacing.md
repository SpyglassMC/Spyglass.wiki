# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing inside the square brackets of NBT arrays.

- (object) Root.
    - `inside`: (number) the number of spaces inside _each_ bracket.
    - `zeroValue`: (number) Optional. The number of spaces inside _each_ bracket if the NBT array is empty (`[X;]`). The same number as `inside` will be used if this is not specified.
    - `oneValue`: (number) Optional. The number of spaces inside _each_ bracket if the NBT array has exact one value. The same number as `inside` will be used if this is not specified.

# Examples

## Default

```json
{
    "nbtArrayBracketSpacing": { "inside": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; ]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3 ]}
```

## Spacious

```json
{
    "nbtArrayBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I;]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3 ]}
```

### 👎 Bad
```mcfunction
summon minecraft:arrow ~ ~ ~ {Owner: [I; ]}
summon minecraft:arrow ~ ~ ~ {Owner: [I; 0, 1, 2, 3]}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
