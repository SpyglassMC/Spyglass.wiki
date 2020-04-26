# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether there should be a trailing comma after the last key-value pair in entity selectors or not.

- (boolean)

# Examples

## Default

```json
{
    "selectorTrailingComma": false
}
```

### 👍 Good
```mcfunction
kill @e[type=!minecraft:player,tag=foo]
```

### 👎 Bad
```mcfunction
kill @e[type=!minecraft:player,tag=foo,]
```

## True

```json
{
    "selectorTrailingComma": true
}
```

### 👍 Good
```mcfunction
kill @e[type=!minecraft:player,tag=foo,]
```

### 👎 Bad
```mcfunction
kill @e[type=!minecraft:player,tag=foo]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
