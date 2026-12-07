<!-- Generated from the module when a release is published. Do not edit. -->

`Get-Indent` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Returns the current indent as spaces, ready to put in front of a line.

## Syntax

```powershell
Get-Indent [<CommonParameters>]
```

## Description

As many spaces as the widths pushed by Push-Indent or Invoke-Indented and not yet taken off add up to. An empty string when nothing is pushed. Get-IndentSize returns the same indent as a number.

## Examples

### Example 1

```powershell
Push-Indent
Write-Host "$(Get-Indent)nested line"
Pop-Indent
```

Prints the line two spaces in, then takes the level off again.

## Parameters

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.String. The indent, as spaces.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Get-IndentSize](Get-IndentSize)
- [Push-Indent](Push-Indent)
