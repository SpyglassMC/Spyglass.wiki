# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Whether to quote string arguments or not.

- (`false`): only quotes when necessary.
- (`true`): always quotes.

# Examples

## Default

```json
{
    "stringQuote": null
}
```

### 👍 Good
```mcfunction
datapack enable vanilla
datapack enable "vanilla"
datapack enable "file/xxx.zip"
```

## False

```json
{
    "stringQuote": ["warning", false]
}
```

### 👍 Good
```mcfunction
datapack enable vanilla
datapack enable "file/xxx.zip"
```

### 👎 Bad
```mcfunction
datapack enable "vanilla"
```

## True

```json
{
    "stringQuote": ["warning", true]
}
```

### 👍 Good
```mcfunction
datapack enable "vanilla"
datapack enable "file/xxx.zip"
```

### 👎 Bad
```mcfunction
datapack enable vanilla
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
