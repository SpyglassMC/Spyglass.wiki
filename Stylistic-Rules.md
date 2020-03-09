There are many stylistic rules provided by DHP for `mcfunction` files. You can:
- Disable a rule by setting it to `null`.
- Set details for a rule.
- Configure the diagnostic severity of a rule.
    - `none`: No diagnostics shall be provided.
    - `hint`: Hint level. Shown as gray lines in VSCode.
    - `information`: Information level. Shown as blue lines in VSCode.
    - `warning`: Warning level. Shown as yellow lines in VSCode.
    - `error`: Error level. Shown as red lines in VSCode.

# Example

For example, the `datapack.lint.stateEqualSpacing` config decides the spaces between the equal signs in block states.

## Disable the Rule

If you write the following stuff in your `settings.json`:

```json
{
    "datapack.lint.stateEqualSpacing": null
}
```

DHP will not provide any validations for the spacing of block states' equal signs. Thus, either writing spaces or not won't trigger any errors:

```mcfunction
# This is valid:
setblock ~ ~ ~ minecraft:anvil[facing=north]

# This is valid:
setblock ~ ~ ~ minecraft:anvil[facing = north]
```

After you formatting the document, nothing will be changed because the rule is disabled:

```mcfunction
setblock ~ ~ ~ minecraft:anvil[facing=north]

setblock ~ ~ ~ minecraft:anvil[facing = north]
```

## Configure the Rule

If you write the following stuff in your `settings.json`:

```json
{
    "datapack.lint.stateEqualSpacing": { "before": true, "after": true }
}
```

DHP will validate whether the spacing of block states' equal signs match your configuration. Because no diagnostic severity is specified, DHP uses `warning` (yellow lines in VSCode) by default:

```mcfunction
# A yellow line in VSCode will shown under the equal sign, because the spacing of it doesn't follow your config:
setblock ~ ~ ~ minecraft:anvil[facing=north]

# This is valid:
setblock ~ ~ ~ minecraft:anvil[facing = north]
```

After you formatting the document, the first command will be fixed automatically to match your config:

```mcfunction
setblock ~ ~ ~ minecraft:anvil[facing = north]

setblock ~ ~ ~ minecraft:anvil[facing = north]
```

## Change the Diagnostic Severity

If you write the following stuff in your `settings.json`:

```json
{
    "datapack.lint.stateEqualSpacing": [{ "before": true, "after": true }, "none"]
}
```

DHP will validate whether the spacing of block states' equal signs match your configuration. The specified `none` diagnostic severity will be used:

```mcfunction
# Although the spacing of it doesn't follow your config, no errors will be shown because the severity is set to none:
setblock ~ ~ ~ minecraft:anvil[facing=north]

# This is valid:
setblock ~ ~ ~ minecraft:anvil[facing = north]
```

However, you can still format the document to make it follow the config:

```mcfunction
setblock ~ ~ ~ minecraft:anvil[facing = north]

setblock ~ ~ ~ minecraft:anvil[facing = north]
```

# List of Rules

- [`stateCommaSpacing`](stateCommaSpacing)
