<!-- Generated from the module when a release is published. Do not edit. -->

Ends the most recently started indented region.

## Syntax

```powershell
Pop-Indent [<CommonParameters>]
```

## Description

Takes the latest level off the indent this module keeps for the current runspace. Warns rather than throwing when there is nothing to pop - a caller bug, but not one that should crash a run over a cosmetic mismatch. -WarningAction SilentlyContinue hides the warning, and Stop makes it an error.

## Examples

### Example 1

```powershell
Push-Indent
Pop-Indent
Get-IndentSize
```

Returns 0: the pop took off the level the push added.

## Inputs

None.

## Outputs

None. The indent shrinks; nothing is returned.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Push-Indent](Push-Indent)
