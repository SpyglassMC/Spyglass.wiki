# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Whether to quote keys in NBT paths or not.

- (`false`): only quotes when necessary.
- (`true`): always quotes.

# Examples

## Default

```json
{
    "nbtPathQuote": null
}
```

### 👍 Good
```mcfunction
data get entity @s Invisible
data get entity @s "Invisible"
data get entity @s "this is crazy"
```

## False

```json
{
    "nbtPathQuote": ["warning", false]
}
```

### 👍 Good
```mcfunction
data get entity @s Invisible
data get entity @s "this is crazy"
```

### 👎 Bad
```mcfunction
data get entity @s "Invisible"
```

## True

```json
{
    "nbtPathQuote": ["warning", true]
}
```

### 👍 Good
```mcfunction
data get entity @s "Invisible"
data get entity @s "this is crazy"
```

### 👎 Bad
```mcfunction
data get entity @s Invisible
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
