# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce spacing around equal signs in entity selectors.

- (object) Root.
    - `before`: (number) the number of spaces before the equal sign.
    - `after`: (number) the number of spaces after the equal sign.

# Examples

## Default

```json
{
    "selectorEqualSpacing": { "before": 0, "after": 0 }
}
```

### 👍 Good
```mcfunction
kill @e[type=!minecraft:player]
```

### 👎 Bad
```mcfunction
kill @e[type= !minecraft:player]
kill @e[type = !minecraft:player]
```

## Spacious

```json
{
    "selectorEqualSpacing": { "before": 1, "after": 1 }
}
```

### 👍 Good
```mcfunction
kill @e[type = !minecraft:player]
```

### 👎 Bad
```mcfunction
kill @e[type=!minecraft:player]
kill @e[type= !minecraft:player]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
