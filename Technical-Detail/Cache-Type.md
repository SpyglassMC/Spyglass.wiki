- [List of Cache Types](#list-of-cache-types)
    - [Declarable Types](#declarable-types)
        - [File Types](#file-types)
            - [Tag File Types](#tag-file-types)
            - [Worldgen File Types](#worldgen-file-types)
            - [Other File Types](#other-file-types)
        - [Misc Declarable Types](#misc-declarable-types)
    - [Internal Types](#internal-types)
    - [Alias Types](#alias-types)
    - [Other Internal Types](#other-internal-types)
- [History](#history)

# List of Cache Types

## Declarable Types

### File Types

#### Tag File Types

- `tag/block`
- `tag/entity_type`
- `tag/fluid`
- `tag/function`
- `tag/item`

#### Worldgen File Types

- `worldgen/biome`
- `worldgen/configured_carver`
- `worldgen/configured_decorator`
- `worldgen/configured_feature`
- `worldgen/configured_structure_feature`
- `worldgen/configured_surface_builder`
- `worldgen/processor_list`
- `worldgen/template_pool`

#### Other File Types

- `advancement`
- `dimension`
- `dimension_type`
- `function`
- `loot_table`
- `predicate`
- `recipe`

### Misc Declarable Types

- `bossbar`
- `entity`
- `objective`
- `score_holder`
- `storage`
- `tag`
- `team`

## Internal Types

## Alias Types

- `alias/entity`
- `alias/uuid`
- `alias/vector`

## Other Internal Types
- `color`

# History

| Version                                                                                | Description                                                                                                                        |
| -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| ?                                                                                      | ?                                                                                                                                  |
| [3.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | Make all cache types singular.<br>Added cache categories for `dimension`, `dimension_type`, and `worldgen/*`.                      |
| [3.0.1](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-3.0.0) | Added cache categories for `structure` and `worldgen/noise_settings`.<br>Refactor the ClientCache file to make easier to maintain. |
