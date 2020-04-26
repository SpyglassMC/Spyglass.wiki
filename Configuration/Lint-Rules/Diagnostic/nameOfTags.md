# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

Enforce a consistent entity tag naming convention.

- (`"camelCase"`)
- (`"PascalCase"`)
- (`"snake_case"`)
- (`"SCREAMING_SNAKE_CASE"`)
- (`"kebab-case"`)

# Examples

## Default

```json
{
    "nameOfTags": null
}
```

### 👍 Good
```mcfunction
tag @s add testObjective
tag @s add TestObjective
tag @s add test_objective
tag @s add TEST_OBJECTIVE
tag @s add test-objective
```

## Snake Case

```json
{
    "nameOfTags": ["warning", "snake_case"]
}
```

### 👍 Good
```mcfunction
tag @s add test_objective
```

### 👎 Bad
```mcfunction
tag @s add testObjective
tag @s add TestObjective
tag @s add TEST_OBJECTIVE
tag @s add test-objective
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
