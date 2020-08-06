- [Datapack Language Server 3.0.0](#datapack-language-server-300)
- [💥 Breaking Changes](#-breaking-changes)
- [✨ Features](#-features)
  - [Programming](#programming)
    - [Initialization Options](#initialization-options)
    - [Plugin System](#plugin-system)
  - [JSON Support](#json-support)
  - [Declaration Support](#declaration-support)
  - [Config](#config)
    - [NBT Collection Length Check](#nbt-collection-length-check)
    - [Nested Data Pack Detection](#nested-data-pack-detection)
  - [Code Actions](#code-actions)
  - [Diagnostics](#diagnostics)
- [🌐 Localizations](#-localizations)
- [🐛 Bugfixes](#-bugfixes)
- [⚡ Performance](#-performance)
- [♻ Refactor](#-refactor)
- [🕙 Future Plans](#-future-plans)
- [💛 Thank You](#-thank-you)
  - [Looking to contribute?](#looking-to-contribute)

# Datapack Language Server 3.0.0

This is the largest update to the language server throughout the history. Tons of handy features have been added.
You should really [become a patreon](https://patreon.com/SPGoding) of me to support this project. Perhaps.

# 💥 Breaking Changes

The underlying API structure has been completely re-designed. Now the `DatapackLanguageService` class is considered
as the public API of this package, _any_ other exported classes/variables/functions are _not_ considered as stable
API and are subject to change in _any_ versions.

# ✨ Features

## Programming

There are some features/changes that might sound interesting to people who'd like to extend the language server or
make the language server a dependency of their project.

### Initialization Options

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Language-Server-Details

- The `storagePath` initialization option is no longer required.
- Added a new optional `localeCode` option which defaults to `en`. It should be a locale code that the server could use when `datapack.env.language` is set to `Default` in the config.

### Plugin System

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Plugins

The language server now has support for its own plugins. The support for `#accesss`, `#declare`, IMP doc,
and access modifiers is now provided by [built-in plugins](https://github.com/SPGoding/datapack-language-server/tree/master/plugins).

We are planning to collaborate with [MulverineX](https://github.com/MulverineX) to bring [Trident Language](https://github.com/Energyxxer/Trident-Language)
support to the language server by using the new plugin system. There _is_ a long way before that, however.

## JSON Support

#342

## Declaration Support

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Declare-Comment

The old `#define` comment is renamed to `#declare`. But don't worry, `#define` is still an alias of it 😅. We also
added `#register` as an alias of `#declare`.

Resources declared by the `#declare` comment are now considered as **declarations** instead of **definitions**. You
can use the new "Goto Declaration" feature to navigate to these comments.

Here's a table showing how to declare or define each type of resource:

| Type                         | Declaration                                           | Definition                           |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------ |
| Advancement                  | `#declare advancement <ID>`                           | An advancement file.                 |
| Biome                        | `#declare worldgen/biome <ID>`                        | A biome file.                        |
| Block Tag                    | `#declare tag/block <ID>`                             | A block tag file.                    |
| Bossbar                      | `#declare bossbar <ID>`                               | `bossbar add <ID>`                   |
| Configured Carver            | `#declare worldgen/configured_carver <ID>`            | A configured carver file.            |
| Configured Feature           | `#declare worldgen/configured_feature <ID>`           | A configured feature file.           |
| Configured Structure Feature | `#declare worldgen/configured_structure_feature <ID>` | A configured structure feature file. |
| Configured Surface Builder   | `#declare worldgen/configured_surface_builder <ID>`   | A configured surface builder file.   |
| Dimension                    | `#declare dimension <ID>`                             | A dimension file.                    |
| Dimension Type               | `#declare dimension_type <ID>`                        | A dimension type file.               |
| Entity                       | `#declare entity <ID>`                                | N/A                                  |
| Entity Type Tag              | `#declare tag/entity_type <ID>`                       | An entity type tag file.             |
| Fluid Tag                    | `#declare tag/fluid <ID>`                             | A fluid tag file.                    |
| Function                     | `#declare function <ID>`                              | A function file.                     |
| Function Tag                 | `#declare tag/function <ID>`                          | A function tag file.                 |
| Item Tag                     | `#declare tag/item <ID>`                              | An item tag file.                    |
| Loot Table                   | `#declare loot_table <ID>`                            | A loot table file.                   |
| Objective                    | `#declare objective <ID>`                             | `scoreboard objectives add <ID>`     |
| Predicate                    | `#declare predicate <ID>`                             | A predicate file.                    |
| Processor List               | `#declare worldgen/processor_list <ID>`               | A processor list file.               |
| Recipe                       | `#declare recipe <ID>`                                | A recipe file.                       |
| Score Holder                 | `#declare score_holder <ID>`                          | N/A                                  |
| Storage                      | `#declare storage <ID>`                               | N/A                                  |
| Tag                          | `#declare tag <ID>`                                   | N/A                                  |
| Team                         | `#declare team <ID>`                                  | `team add <ID>`                                  |
| Template Pool                | `#declare worldgen/template_pool <ID>`                | A template pool file.                |

## Config

### NBT Collection Length Check

#410

### Nested Data Pack Detection

#445

## Code Actions

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Code-Actions

## Diagnostics

- The language server now provides warnings when there are too many blocks affected by the `/clone` or `/fill` command.

# 🌐 Localizations

![](https://l10n.spgoding.com/widgets/datapack-helper-plus/-/language-server/multi-auto.svg)

# 🐛 Bugfixes

Notable fixes:

- [#434](https://github.com/SPGoding/datapack-language-server/issues/434) - No completions for commands in text components
- [#435](https://github.com/SPGoding/datapack-language-server/issues/435) - Wrong completion range for special characters
- [#606](https://github.com/SPGoding/datapack-language-server/issues/606) - Missing `minecraft:empty` loot table

See all known 12 bugs that are fixed in 2.1.0: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3A%22Release+2.1.0%22+label%3A%22%F0%9F%90%9B+bug%22+).

# ⚡ Performance

- The initialization process of the language server is now 100% asynchrouns and no longer blocks the requests from 
the client, which means you can use all the features right after you launch the server. No more "Loading..." prompts!
- The command syntax tree navigation mechanism has been improved from a time complexity of O(n) to O(1).
  - This change only applies to Java Edition 1.16 as syntax trees for older versions aren't maintained.

# ♻ Refactor

There is a large refactor in this version for the API structure. Please report all the bugs you find at [GitHub Issues](https://github.com/SPGoding/datapack-language-server/issues/new).

# 🕙 Future Plans

See all backlogged issues: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3ABacklog+is%3Aopen).

# 💛 Thank You

A big _thank you_ goes to these wonderful people! (sorted by the Unicode of names)

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->

<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind are welcome!

## Looking to contribute?

Thanks a lot! You can consider [contributing](https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md)
by [donating](https://patreon.com/SPGoding), [reporting bugs/sharing ideas](https://github.com/SPGoding/datapack-language-server/issues/new),
or [helping localization](https://l10n.spgoding.com)!
