# Rule Details

⚠️ **Diagnostic**: this is a diagnostic rule used by the diagnostic feature.

🔧 **Fixable**: violations of this rule can be fixed by Code Actions.

Enforce the values in an entity selector to be sorted by the keys.

- (string[]): sorted by the specific order.

# Examples

## Default

```json
{
    "selectorSortKeys": null
}
```

### 👍 Good
```mcfunction
kill @e[type=minecraft:zombie, tag=foo]
kill @e[tag=foo, type=minecraft:zombie]
```

## Performance

This is partially based on the research by vdvman1 at https://minecraftcommands.github.io/commanders-handbook/selector-argument-order.

```json
{
    "selectorSortKeys": [
        "warning", 
        [
            "sort", "limit",
            "type", "gamemode", "gamemodeNeg", "level", "team", "teamNeg", 
            "typeNeg", "tag", "tagNeg", "name", "nameNeg", "predicate", "predicateNeg",
            "scores", "advancements", "nbt", "nbtNeg",
            "x", "y", "z", "dx", "dy", "dz", "distance", "x_rotation", "y_rotation"
        ]
    ]
}
```

### 👍 Good
```mcfunction
kill @e[type=minecraft:zombie, tag=foo]
```

### 👎 Bad
```mcfunction
kill @e[tag=foo, type=minecraft:zombie]
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/releases/tag/v2.0.0).
