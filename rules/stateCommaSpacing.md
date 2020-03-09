# Rule Details

Enforce spacing around commas in block states. Trailing commas will be ignored by this rule.

- (object) Root.
    - `before`: (boolean) whether to allow spaces before the comma or not.
    - `after`: (boolean) whether to allow spaces before the comma or not.

# Default Value

```json
{
    "stateCommaSpacing": [{ "before": false, "after": true }, "warning"]
}
```

## ✅ Correct
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling, powered=true]
```

## ❌ Incorrect
```mcfunction
setblock ~ ~ ~ minecraft:stone_button[face=ceiling,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling ,powered=true]
setblock ~ ~ ~ minecraft:stone_button[face=ceiling , powered=true]
```

# Related Rules


# Version

This rule was introduced in DHP 2.0.0.
