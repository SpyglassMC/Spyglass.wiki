- [Datapack Language Server 2.1.0](#datapack-language-server-210)
- [✨ Features](#-features)
  - [Code Actions](#code-actions)
    - [Fix all](#fix-all)
    - [Fix Zombified Piglin](#fix-zombified-piglin)
  - [Completions](#completions)
    - [Complete Current Identity](#complete-current-identity)
    - [Complete Random UUIDs](#complete-random-uuids)
  - [New `env.language` option](#new-envlanguage-option)
    - [Available Options](#available-options)
- [🐛 Bugfixes](#-bugfixes)
- [⚡ Performance](#-performance)
- [♻ Refactor](#-refactor)
- [🕙 Future Plans](#-future-plans)
- [💛 Thank You](#-thank-you)
  - [Looking to contribute?](#looking-to-contribute)

# Datapack Language Server 2.1.0

This version added some small handy features, fixed some bugs, and improved performance.

# ✨ Features

## Code Actions

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Code-Actions

### Fix all

There are two code actions introduced in this version that can fix all auto-fixable problems:

- Fix all auto-fixable problems in this file
- Fix all auto-fixable problems in the workspace

They can be directly accessed in Source Actions at anytime, or in Quick Fixes when there are auto-fixable errors in the current file.

Please notes that some auto fixes might overlap with each other, therefore they cannot be executed in the same run.
You can execute multiple times manually to work around this issue.

### Fix Zombified Piglin

There is a new code action to convert Zombified Piglin's old ID (`zombie_pigman`) to their new ID (`zombified_piglin`).

## Completions

### Complete Current Identity

There's a new `THIS` completion item for namespaced IDs which produces the ID of the current document.

### Complete Random UUIDs

There's a new `RANDOM` completion item for UUIDs which will generate a random UUID.

## New `env.language` option

> Wiki: https://github.com/SPGoding/datapack-language-server/wiki/Env-Options

You can now configure the language of the language server independently from VS Code's locale settings.

### Available Options

- `"Default"`: (Default) Use the same language as VS Code uses.
- *code*:  Use the specific language.

# 🐛 Bugfixes

Notable fixes:

- [#448](https://github.com/SPGoding/datapack-language-server/issues/448) - Can not resolve Index nbtdoc type
- [#482](https://github.com/SPGoding/datapack-language-server/issues/482) - No NBT completions for @a selectors
- [#489](https://github.com/SPGoding/datapack-language-server/issues/489) - No attribute completions
- [#494](https://github.com/SPGoding/datapack-language-server/issues/494) - Registry supers in nbtdoc doesn't work
- [#502](https://github.com/SPGoding/datapack-language-server/issues/502) - No NBT completions for selectors w/o type

See all known 12 bugs that are fixed in 2.1.0: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3A%22Release+2.1.0%22+label%3A%22%F0%9F%90%9B+bug%22+).

# ⚡ Performance

The vanilla data, command syntax tree, and config are now only fetched when needed.

A side effect of this improvement is that the settings will be updated in real time on the language server side after you change them.

# ♻ Refactor

There is a large refactor in this version on how to handle text documents. Please report all the bugs you find at [GitHub Issues](https://github.com/SPGoding/datapack-language-server/issues/new).

# 🕙 Future Plans

See all backlogged issues: [query](https://github.com/SPGoding/datapack-language-server/issues?q=is%3Aissue+milestone%3ABacklog+is%3Aopen).

# 💛 Thank You

A big _thank you_ goes to these wonderful people! (sorted by the Unicode of names)

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=2337994"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=2337994&size=middle" width="64px;" alt=""/><br /><sub><b>(=°ω°)丿</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/512" target="_blank" title="Bug reports">🐛 #512</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=1316165"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=1316165&size=middle" width="64px;" alt=""/><br /><sub><b>00ll00</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/500" target="_blank" title="Bug reports">🐛 #500</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Arcensoth"><img src="https://avatars2.githubusercontent.com/u/1885643?s=460&u=6c40bfd2701329a442810831d3a2cf954c8cf5de&v=4" width="64px;" alt=""/><br /><sub><b>Arcensoth</b></sub></a></td><td align="left"><a href="https://github.com/Arcensoth/mcdata" target="_blank" title="Dependency">⬆️ Maintains mcdata repository</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=1834567"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=1834567&size=middle" width="64px;" alt=""/><br /><sub><b>ChapterII</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/467" target="_blank" title="Bug reports">🐛 #467</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/ChenCMD"><img src="https://avatars2.githubusercontent.com/u/46134240?s=460&u=ca934b86e5189ea9c598a51358571e777e21aa2f&v=4" width="64px;" alt=""/><br /><sub><b>ChenCMD</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/402" target="_blank" title="Ideas, Planning, and Feedback">✨ #402</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/458" target="_blank" title="Bug reports">🐛 #458</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/487" target="_blank" title="Bug reports">🐛 #487</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/515" target="_blank" title="Bug reports">🐛 #515</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/516" target="_blank" title="Bug reports">🐛 #516</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/517" target="_blank" title="Bug reports">🐛 #517</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/519" target="_blank" title="Bug reports">🐛 #519</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/520" target="_blank" title="Bug reports">🐛 #520</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/529" target="_blank" title="Bug reports">🐛 #529</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/530" target="_blank" title="Bug reports">🐛 #530</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/536" target="_blank" title="Bug reports">🐛 #536</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/538" target="_blank" title="Bug reports">🐛 #538</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/539" target="_blank" title="Bug reports">🐛 #539</a></td>
    <td align="center"><a href="https://afdian.net/u/da477488928011ea8ea552540025c377"><img src="https://pic1.afdiancdn.com/default/avatar/avatar-purple.png?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>ColorRain_Tree</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">💛 <span style="color:gold;">(＃°Д°)</span></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://afdian.net/@k_bai"><img src="https://pic1.afdiancdn.com/user/f34c5d62954411e8948a52540025c377/avatar/a08952a177bcf9aa806e710c0d695dc3_w719_h720_s657.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>K_bai</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
    <td align="center"><a href="https://github.com/NeunEinser"><img src="https://avatars3.githubusercontent.com/u/12124394?s=460&v=4" width="64px;" alt=""/><br /><sub><b>NeunEinser</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/481" target="_blank" title="Ideas, Planning, and Feedback">✨ #481</a><br><a href="https://github.com/SPGoding/datapack-language-server/issues/483" target="_blank" title="Bug reports">🐛 #483</a><br><a href="https://github.com/SPGoding/datapack-language-server/commits?author=NeunEinser" target="_blank" title="Code">💻 #484</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=2905154"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=2905154&size=middle" width="64px;" alt=""/><br /><sub><b>Seidko</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/482" target="_blank" title="Bug reports">🐛 #482</a></td>
    <td align="center"><a href=""><img src="https://cdn.discordapp.com/avatars/579619944602271744/3cefa458a174a0e15020dd6773c8da3b.webp?size=256" width="64px;" alt=""/><br /><sub><b>UltraBlack_</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/480" target="_blank" title="Bug reports">🐛 #480</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/Yurihaia"><img src="https://avatars3.githubusercontent.com/u/17830663?s=400&u=4959d74e027642f5a207dcd5e112005c5932b844&v=4" width="64px;" alt=""/><br /><sub><b>Yurihaia</b></sub></a></td><td align="left"><a href="https://github.com/Yurihaia/mc-nbtdoc" target="_blank" title="Dependency">⬆️ Maintains mc-nbtdoc repository</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=1253833"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=1253833&size=middle" width="64px;" alt=""/><br /><sub><b>brooke_zb</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/448" target="_blank" title="Bug reports">🐛 #448</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/eggohito"><img src="https://avatars2.githubusercontent.com/u/66972816?s=460&u=94aa6312ad86d074b17ba7475f9617200b9667de&v=4" width="64px;" alt=""/><br /><sub><b>eggohito</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/513" target="_blank" title="Bug reports">🐛 #513</a></td>
    <td align="center"><a href="https://www.mcbbs.net/home.php?mod=space&uid=10240"><img src="https://www.mcbbs.net/uc_server/avatar.php?uid=10240&size=middle" width="64px;" alt=""/><br /><sub><b>kakagRou</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/yulongjiuqiu"><img src="https://avatars3.githubusercontent.com/u/49058621?s=460&u=724cf689519843fdcb9fd78bf6d7f54ecf095f1c&v=4" width="64px;" alt=""/><br /><sub><b>yulongjiuqiu</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/issues/494" target="_blank" title="Bug reports">🐛 #494</a></td>
    <td align="center"><a href="https://afdian.net/u/43f152b898b511e8b5f552540025c377"><img src="https://pic1.afdiancdn.com/user/43f152b898b511e8b5f552540025c377/avatar/b35473b4f5d00311d3a3cabef38c60fd_w640_h640_s24.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>酱香卤鹅</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://afdian.net/@LTCat"><img src="https://pic1.afdiancdn.com/user/df2dfad2960911e89c5252540025c377/avatar/31c78ee63d5dce8ac4848c837fb04204_w160_h160_s35.jpg?imageView2/1/w/240/h/240" width="64px;" alt=""/><br /><sub><b>龙腾猫跃</b></sub></a></td><td align="left"><a href="https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md" target="_blank" title="Financial support">☕ Donate coffee</a></td>
  </tr>
</table>

<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind are welcome!

## Looking to contribute?

Thanks a lot! You can consider [contributing](https://github.com/SPGoding/datapack-language-server/blob/master/CONTRIBUTING.md)
by [sponsoring](https://github.com/sponsors/SPGoding), [reporting bugs/sharing ideas](https://github.com/SPGoding/datapack-language-server/issues/new),
or [helping localization](https://l10n.spgoding.com)!
