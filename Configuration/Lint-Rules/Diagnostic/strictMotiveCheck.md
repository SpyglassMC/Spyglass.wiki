# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

Show diagnostics for painting motives that don't exist in the registry.

- (`"always"`): show diagnostics for all unknown IDs
- (`"only-default-namespace"`): only show diagnostics for unknown IDs that are under the default namespace (`minecraft`).

# Examples

## Default

```json
{
    "strictMotiveCheck": ["warning", "only-default-namespace"]
}
```

## Disabled

```json
{
    "strictMotiveCheck": null
}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
