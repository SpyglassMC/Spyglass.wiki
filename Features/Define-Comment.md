# Introduction

`#define` comments are a way to define a string which will be used to compute completions, rename symbols, 
and find references/definitions by DHP. 

The game will treat definition comments as normal comments and simply ignore them.

Syntax: `#define <type: string> <value: string>`

![define-comments](https://raw.githubusercontent.com/SPGoding/vscode-datapack-helper-plus/master/img/definition-comments.png)

# History

| Version                                                                                | Description             |
| -------------------------------------------------------------------------------------- | ----------------------- |
| [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0) | Added `#alias` comment. |
