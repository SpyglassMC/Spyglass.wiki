# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

Show diagnostics for storages that haven't been defined in the workspace.

- (`true`)

# Examples

## Default

```json
{
    "strictStorageCheck": null
}
```

## Disabled

```json
{
    "strictStorageCheck": ["warning", true]
}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
