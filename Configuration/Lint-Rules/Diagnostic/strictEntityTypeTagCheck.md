# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Show diagnostics for entity type tags that don't exist in neither the current workspace nor the vanilla datapack (if the `env.dependsOnVanilla` config is set to `true`).

- (`true`)

# Examples

## Default

```json
{
    "strictEntityTypeTagCheck": null
}
```

## True

```json
{
    "strictEntityTypeTagCheck": ["warning", true]
}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
