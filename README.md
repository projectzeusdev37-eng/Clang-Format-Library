# Clang-Format-Library
Clang Formatting library to assist Formatting for specific developing languages.

## Available styles

| File | Language | Source |
| ---- | -------- | ------ |
| [`PowerShell.clang-format`](PowerShell.clang-format) | PowerShell | [PoshCode PowerShell Practice and Style](https://github.com/PoshCode/PowerShellPracticeAndStyle) |

### PowerShell

`PowerShell.clang-format` encodes the formatting rules from the community
[PowerShell Practice and Style](https://github.com/PoshCode/PowerShellPracticeAndStyle)
guide, including:

- 4-space indentation, spaces only (no tabs)
- 115-character line limit
- One True Brace Style (OTBS)
- Single space inside `{ ... }` scriptblocks and `$( ... )` subexpressions
- No extra whitespace inside `(...)` or `[...]`
- Up to two blank lines preserved (for spacing around function/class definitions)
- Trailing-whitespace trimming and final newline at end of file

clang-format does not ship a native PowerShell parser, so this file is intended
for tooling and editor integrations that consume `.clang-format` configuration
to drive PowerShell formatting consistent with the style guide.
