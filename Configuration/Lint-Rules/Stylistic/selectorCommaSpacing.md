# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing around commas in entity selectors. No matter what the settings are, spaces after trailing commas are always removed.

- (object) Root.
    - `before`: (number) the number of spaces before the comma.
    - `after`: (number) the number of spaces after the comma.

# Examples

## Default

```json
{
    "selectorCommaSpacing": { "before": 0, "after": 1 }
}
```

### 👍 Good
```mcfunction
kill @e[type=!minecraft:player, tag=foo]
```

### 👎 Bad
```mcfunction
kill @e[type=!minecraft:player,tag=foo]
kill @e[type=!minecraft:player ,tag=foo]
kill @e[type=!minecraft:player , tag=foo]
```

## Dense

```json
{
    "selectorCommaSpacing": { "before": 0, "after": 0 }
}
```

### 👍 Good
```mcfunction
kill @e[type=!minecraft:player,tag=foo]
```

### 👎 Bad
```mcfunction
kill @e[type=!minecraft:player, tag=foo]
kill @e[type=!minecraft:player ,tag=foo]
kill @e[type=!minecraft:player , tag=foo]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
