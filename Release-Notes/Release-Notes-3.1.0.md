- [🔷 Data-pack Language Server 3.1.1](#-data-pack-language-server-311)
  - [🐛 Bugfixes in 3.0.0](#-bugfixes-in-300)
- [🔷 Data-pack Language Server 3.1.0](#-data-pack-language-server-310)
  - [✨ Features in 3.1.0](#-features-in-310)
    - [Support for 1.17](#support-for-117)
    - [Other Features](#other-features)
  - [🐛 Bugfixes in 3.0.0](#-bugfixes-in-300-1)
  - [🕙 Future Plans](#-future-plans)
  - [💛 Thank You](#-thank-you)
  - [Looking to contribute?](#looking-to-contribute)

# 🔷 Data-pack Language Server 3.1.1

This version changed the default value of several [Env Options](Env-Options) to the latest release, instead of the latest snapshot:

- `cmdVersion`: default value is changed from `1.17` to `1.16`.
- `dataVersion`: default value is changed from `Latest snapshot` to `Latest release`.
- `jsonVersion`: default value is changed from `1.17` to `1.16`.

## 🐛 Bugfixes in 3.0.0

See all known 4 bugs that were fixed in 3.1.1: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3A%22Release+3.1.1%22+label%3A%22%F0%9F%90%9B+bug%22+).

# 🔷 Data-pack Language Server 3.1.0

This version provides support for new 1.17 features.

## ✨ Features in 3.1.0

### Support for 1.17

New features added in 20w47a (the second snapshot of 1.17) have been fully supported. Change the versions 
(`cmdVersion`, `dataVersion`, and `jsonVersion`) in [Env Options](Env-Options) to `1.17` to enjoy [item modifiers](https://minecraft.gamepedia.com/Item_modifier),
new loot table functions, and [`/item` command](https://minecraft.gamepedia.com/Commands/item)!

### Other Features

- An error will be shown when your `mcfunction` files isn't in the correct directory (`data/<namespace>/functions/**/*.mcfunction`).
- A new [code action](Code-Actions) is added to replace all `/replaceitem` commands with `/item ... replace` commands.

## 🐛 Bugfixes in 3.0.0

See all known 3 bugs that were fixed in 3.1.0: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3A%22Release+3.1.0%22+label%3A%22%F0%9F%90%9B+bug%22+).

## 🕙 Future Plans

See all backlogged issues: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3ABacklog+is%3Aopen).

## 💛 Thank You

A big _thank you_ goes to these wonderful people! (sorted by the Unicode of names)

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href="https://github.com/Arcensoth"><img src="https://avatars2.githubusercontent.com/u/1885643?s=460&u=6c40bfd2701329a442810831d3a2cf954c8cf5de&v=4" width="64px;" alt=""/><br /><sub><b>Arcensoth</b></sub></a></td><td align="left"><a href="https://github.com/Arcensoth/mcdata" target="_blank" title="Dependency">⬆️ Maintains mcdata repository</a></td>
    <td align="center"><a href="https://github.com/ChenCMD"><img src="https://avatars2.githubusercontent.com/u/46134240?s=460&u=ca934b86e5189ea9c598a51358571e777e21aa2f&v=4" width="64px;" alt=""/><br /><sub><b>ChenCMD</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues?q=author%3AChenCMD" target="_blank" title="Collaborator of the Project">💎 Collaborator</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Devon7925"><img src="https://avatars3.githubusercontent.com/u/22968971?s=400&v=4" width="64px;" alt=""/><br /><sub><b>Devon7925</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/703" target="_blank" title="Bug reports">🐛 #703</a></td>
    <td align="center"><a href="https://github.com/misode"><img src="https://avatars1.githubusercontent.com/u/17352009?s=460&u=2813225036a78ea0c585fa5f9150d448c3a8ff8e&v=4" width="64px;" alt=""/><br /><sub><b>Misode</b></sub></a></td><td align="left"><a href="https://github.com/misode/minecraft-schemas" target="_blank" title="Dependency">⬆️ Maintains minecraft-schemas repository</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/NeunEinser"><img src="https://avatars3.githubusercontent.com/u/12124394?s=460&v=4" width="64px;" alt=""/><br /><sub><b>NeunEinser</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/736" target="_blank" title="Ideas, Planning, and Feedback">✨ #736</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/739" target="_blank" title="Bug reports">🐛 #739</a></td>
    <td align="center"><a href="https://github.com/Yurihaia"><img src="https://avatars3.githubusercontent.com/u/17830663?s=400&u=4959d74e027642f5a207dcd5e112005c5932b844&v=4" width="64px;" alt=""/><br /><sub><b>Yurihaia</b></sub></a></td><td align="left"><a href="https://github.com/Yurihaia/mc-nbtdoc" target="_blank" title="Dependency">⬆️ Maintains mc-nbtdoc repository</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/zyjking"><img src="https://avatars2.githubusercontent.com/u/37742023?s=400&v=4" width="64px;" alt=""/><br /><sub><b>zyjking</b></sub></a></td><td align="left"><a href="https://github.com/sponsors/SPGoding" target="_blank" title="Financial support">☕ Coffee</a></td>
  </tr>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind are welcome!

## Looking to contribute?

Thanks a lot! You can consider [contributing](https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md)
by [sponsoring](https://github.com/sponsors/SPGoding), [reporting bugs/sharing ideas](https://github.com/SPGoding/datapack-language-server/issues/new),
or [helping localization](https://l10n.spgoding.com)!
