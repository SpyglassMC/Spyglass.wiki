# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Whether to use boolean literals to represent boolean-like NBT bytes or not.

- (`false`): always use numbers to represent byte values.
- (`true`): use `true` and `false` to represent `1b` and `0b` in boolean-like byte values, respectively.

# Examples

## Default

```json
{
    "nbtBoolean": ["warning", false]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:cat ~ ~ ~ {CollarColor: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: true}
summon minecraft:cat ~ ~ ~ {CollarColor: true}
```

## True

```json
{
    "nbtBoolean": ["warning", true]
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: true}
summon minecraft:cat ~ ~ ~ {CollarColor: 1b}
```

### 👎 Bad
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:cat ~ ~ ~ {CollarColor: true}
```

## Disabled

```json
{
    "nbtBoolean": null
}
```

### 👍 Good
```mcfunction
summon minecraft:armor_stand ~ ~ ~ {Invisible: 1b}
summon minecraft:armor_stand ~ ~ ~ {Invisible: true}
summon minecraft:cat ~ ~ ~ {CollarColor: 1b}
summon minecraft:cat ~ ~ ~ {CollarColor: true}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
