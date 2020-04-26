# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing inside the curly brackets of NBT compounds.

- (object) Root.
    - `inside`: (number) the number of spaces inside _each_ bracket.
    - `zeroValue`: (number) Optional. The number of spaces inside _each_ bracket if the NBT compound is empty (`{}`). The same number as `inside` will be used if this is not specified.
    - `oneValue`: (number) Optional. The number of spaces inside _each_ bracket if the NBT compound has exact one value. The same number as `inside` will be used if this is not specified.

# Examples

## Default

```json
{
    "nbtCompoundBracketSpacing": { "inside": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {}
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ { }
summon minecraft:armor_stand ~ ~ ~ { Invisible: 1b }
```

## Spacious

```json
{
    "nbtCompoundBracketSpacing": { "inside": 1, "zeroValue": 0 }
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {}
summon minecraft:armor_stand ~ ~ ~ { Invisible: 1b }
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ { }
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
