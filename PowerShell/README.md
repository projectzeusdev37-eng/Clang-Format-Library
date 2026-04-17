# PowerShell — clang-format

A `.clang-format` configuration that encodes the formatting rules from the
[PoshCode PowerShell Practice and Style guide](https://github.com/PoshCode/PowerShellPracticeAndStyle).

## Caveat

`clang-format` does not parse PowerShell. This file is useful as:

1. A single source of truth for team formatting rules (mirrored into
   PSScriptAnalyzer settings or `Invoke-Formatter`).
2. Input to tooling or editor plugins that consume clang-format-style config.
3. A reference specification when reviewing PowerShell code.

The `Language:` key is set to `Cpp` so `clang-format` can still load and
validate the file without errors.

## Rule Mapping

| PoshCode Style Guide Rule                                    | clang-format Option                              |
| ------------------------------------------------------------ | ------------------------------------------------ |
| Four spaces per indentation level, no tabs                   | `IndentWidth: 4`, `UseTab: Never`                |
| Lines limited to 115 characters                              | `ColumnLimit: 115`                               |
| One True Brace Style (opening brace at end of line)          | `BreakBeforeBraces: Attach`                      |
| Two blank lines around function/class definitions            | `MaxEmptyLinesToKeep: 2`, `SeparateDefinitionBlocks: Always` |
| Single newline at EOF, no trailing whitespace                | `InsertNewlineAtEOF: true`, `KeepEmptyLinesAtEOF: false` |
| Space around assignment, comparison, math operators          | `SpaceBeforeAssignmentOperators: true`           |
| No space around unary operators                              | `SpaceAfterLogicalNot: false`                    |
| No space around `:` in switch parameters (`-Switch:$true`)   | `SpaceBeforeRangeBasedForLoopColon: false`       |
| Single space after commas / semicolons                       | default behavior + `SpacesBeforeTrailingComments: 2` |
| Space inside scriptblocks `{ ... }` and subexpressions       | `SpacesInContainerLiterals: true`                |
| No spaces inside `(...)` or `[...]`                          | `SpacesInParentheses: false`, `SpacesInSquareBrackets: false` |
| Prefer splatting / implicit continuation over backticks      | `BinPackArguments: false`, `BinPackParameters: false` |
| One statement per line (avoid `;` terminators)               | `AllowShortBlocksOnASingleLine: Empty`           |

## Usage

Copy `.clang-format` into the root of a PowerShell project, or point your
tooling at it directly.
