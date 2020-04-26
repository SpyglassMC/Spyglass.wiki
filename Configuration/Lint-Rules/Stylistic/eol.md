# Rule Details

🎨 **Stylistic**: this is a stylistic rule used by the formatting feature.

Enforce the end of line (EOL) character in `mcfunction` files.

- (`"auto"`): use platform-specific EOL characters.
- (`"CRLF"`): use `\r\n` as the EOL character.
- (`"LF"`): use `\n` as the EOL character.

# Examples

## Default

```json
{
    "eol": "auto"
}
```

## CRLF

```json
{
    "eol": "CRLF"
}
```

## LF

```json
{
    "eol": "LF"
}
```

# History

This rule was introduced in DHP [2.0.0](https://github.com/SPGoding/datapack-language-server/wiki/Release-Notes-2.0.0).
