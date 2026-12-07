<!-- Generated from the module when a release is published. Do not edit. -->

`Pop-Indent` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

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

## Parameters

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The indent shrinks; nothing is returned.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Push-Indent](Push-Indent)
