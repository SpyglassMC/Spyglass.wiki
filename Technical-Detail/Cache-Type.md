- [List of Cache Types](#list-of-cache-types)
    - [File Types](#file-types)
        - [Tag File Types](#tag-file-types)
        - [Worldgen File Types](#worldgen-file-types)
        - [Other File Types](#other-file-types)
    - [Alias Types](#alias-types)
    - [Misc Types](#misc-types)
- [History](#history)

# List of Cache Types

## File Types

### Tag File Types

- `tag/block`
- `tag/entity_type`
- `tag/fluid`
- `tag/function`
- `tag/item`

### Worldgen File Types

- `worldgen/biome`
- `worldgen/configured_carver`
- `worldgen/configured_decorator`
- `worldgen/configured_feature`
- `worldgen/configured_structure_feature`
- `worldgen/configured_surface_builder`
- `worldgen/processor_list`
- `worldgen/template_pool`

### Other File Types

- `advancement`
- `dimension`
- `dimension_type`
- `function`
- `loot_table`
- `predicate`
- `recipe`

## Alias Types

- `alias/entity` \*\*
- `alias/uuid` \*\*
- `alias/vector` \*\*

## Misc Types

- `bossbar`
- `entity`
- `objective`
- `score_holder`
- `storage`
- `tag`
- `team`
- `color` \*\*

\*\* These are internal cache types that are used by the language server and aren't visible to the users.

# History

| Version                                                                                | Description                                                                                        |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| ?                                                                                      | ?                                                                                                  |
| [3.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | Make all cache types singular.<br>Added cache categories for `dimension`, `dimension_type`, and `worldgen/*`. |
