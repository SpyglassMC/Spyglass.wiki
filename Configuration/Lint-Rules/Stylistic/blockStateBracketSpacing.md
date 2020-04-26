# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing inside the square brackets of block states.

- (object) Root.
    - `inside`: (number) the number of spaces inside _each_ bracket.
    - `zeroValue`: (number) Optional. The number of spaces inside _each_ bracket if the block state is empty (`[]`). The same number as `inside` will be used if this is not specified.
    - `oneValue`: (number) Optional. The number of spaces inside _each_ bracket if the block state has exact one value. The same number as `inside` will be used if this is not specified.

# Examples

## Default

```json
{
    "blockStateBracketSpacing": { "inside": 0 }
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true ]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true ]
```

## Spacious

```json
{
    "blockStateBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 Good
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true ]
```

### 👎 Bad
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[ ]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true ]
setblock ~ ~ ~ minecraft:stone_button[ face=ceiling,powered=true]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
