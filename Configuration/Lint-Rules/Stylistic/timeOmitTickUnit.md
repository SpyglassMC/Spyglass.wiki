# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Whether or not to omit the tick units of time arguments.

- (boolean)

# Examples

## Default

```json
{
    "timeOmitTickUnit": false
}
```

### 👍 Good
```mcfunction
schedule function spgoding:test 1t
```

### 👎 Bad
```mcfunction
schedule function spgoding:test 1
```

## True

```json
{
    "timeOmitTickUnit": true
}
```

### 👍 Good
```mcfunction
schedule function spgoding:test 1
```

### 👎 Bad
```mcfunction
schedule function spgoding:test 1t
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
