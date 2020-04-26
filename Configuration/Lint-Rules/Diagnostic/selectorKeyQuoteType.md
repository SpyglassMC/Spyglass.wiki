# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Enforce the type of entity selector key quotation marks.

- (`"always single"`): always uses single quotation marks (`'`).
- (`"always double"`): always uses double quotation marks (`"`).
- (`"prefer single"`): always uses single quotation marks (`'`) unless there are single quotation marks in the string. Well, this works exactly the same as `"always single"` in this case.
- (`"prefer double"`): always uses double quotation marks (`"`) unless there are double quotation marks in the string. Well, this works exactly the same as `"always double"` in this case.

# Examples

## Default

```json
{
    "selectorKeyQuoteType": null
}
```

### 👍 Good
```mcfunction
kill @a["tag"=foo]
kill @a['tag'=foo]
```

## Always Double

```json
{
    "selectorKeyQuoteType": ["warning", "always double"]
}
```

### 👍 Good
```mcfunction
kill @a["tag"=foo]
```

### 👎 Bad
```mcfunction
kill @a['tag'=foo]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
