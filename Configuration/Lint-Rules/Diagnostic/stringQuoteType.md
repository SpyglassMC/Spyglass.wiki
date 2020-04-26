# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Enforce the type of string argument quotation marks.

- (`"always single"`): always uses single quotation marks (`'`).
- (`"always double"`): always uses double quotation marks (`"`).
- (`"prefer single"`): always uses single quotation marks (`'`) unless there are single quotation marks in the string.
- (`"prefer double"`): always uses double quotation marks (`"`) unless there are double quotation marks in the string.

# Examples

## Default

```json
{
    "stringQuoteType": ["warning", "prefer double"]
}
```

### 👍 Good
```mcfunction
datapack enable "file/xxx.zip"
datapack enable "file/xxx'ooo.zip"
datapack enable 'file/xxx"ooo.zip'
```

### 👎 Bad
```mcfunction
datapack enable 'file/xxx.zip'
datapack enable 'file/xxx\'ooo.zip'
datapack enable "file/xxx\"ooo.zip"
```

## Always Double

```json
{
    "stringQuoteType": ["warning", "always double"]
}
```

### 👍 Good
```mcfunction
datapack enable "file/xxx.zip"
datapack enable "file/xxx'ooo.zip"
datapack enable "file/xxx\"ooo.zip"
```

### 👎 Bad
```mcfunction
datapack enable 'file/xxx.zip'
datapack enable 'file/xxx\'ooo.zip'
datapack enable 'file/xxx"ooo.zip'
```

## Disabled

```json
{
    "stringQuoteType": null
}
```

### 👍 Good
```mcfunction
datapack enable "file/xxx.zip"
datapack enable 'file/xxx.zip'
datapack enable "file/xxx'ooo.zip"
datapack enable 'file/xxx\'ooo.zip'
datapack enable "file/xxx\"ooo.zip"
datapack enable 'file/xxx"ooo.zip'
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
