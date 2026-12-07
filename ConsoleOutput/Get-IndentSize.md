<!-- Generated from the module when a release is published. Do not edit. -->

`Get-IndentSize` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Returns the current indent as a number of spaces.

## Syntax

```powershell
Get-IndentSize [<CommonParameters>]
```

## Description

The sum of every width pushed by Push-Indent or Invoke-Indented and not yet taken off. Zero when nothing is pushed. Get-Indent returns the same indent as the spaces themselves.

## Examples

### Example 1

```powershell
Push-Indent -Width 4
Get-IndentSize
Pop-Indent
```

Returns 4, the width of the one level pushed.

## Parameters

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Int32. The indent, in spaces.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Get-Indent](Get-Indent)
- [Push-Indent](Push-Indent)
