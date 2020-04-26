# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Whether to quote entity selector keys or not.

- (`false`): never quotes.
- (`true`): always quotes.

# Examples

## Default

```json
{
    "selectorKeyQuote": null
}
```

### 👍 Good
```mcfunction
kill @e[tag=foo]
kill @e["tag"=foo]
```

## False

```json
{
    "selectorKeyQuote": ["warning", false]
}
```

### 👍 Good
```mcfunction
kill @e[tag=foo]
```

### 👎 Bad
```mcfunction
kill @e["tag"=foo]
```

## True

```json
{
    "selectorKeyQuote": ["warning", true]
}
```

### 👍 Good
```mcfunction
kill @e["tag"=foo]
```

### 👎 Bad
```mcfunction
kill @e[tag=foo]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
