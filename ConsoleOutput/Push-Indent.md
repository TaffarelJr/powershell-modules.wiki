<!-- Generated from the module when a release is published. Do not edit. -->

`Push-Indent` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Starts an indented region by adding a level to the indent.

## Syntax

```powershell
Push-Indent [[-Width] <int>] [<CommonParameters>]
```

## Description

Adds a level to the indent this module keeps for the current runspace, and writes nothing. The level counts in what Get-Indent and Get-IndentSize return until Pop-Indent takes it off again. Invoke-Indented does both around a script block.

## Examples

### Example 1

```powershell
Push-Indent
Push-Indent -Width 4
Get-IndentSize
Pop-Indent
Pop-Indent
```

Returns 6, the two levels together, then takes each level off again.

## Parameters

### -Width

Spaces added by this level: 2 unless given, the value the exported DefaultIndentWidth shows. Pop-Indent removes exactly this value, so nested levels can each use a different width safely.

- **Type:** `Int32`
- **Required:** no
- **Position:** 1
- **Default value:** `$script:IndentWidth`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The indent grows; nothing is returned.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Pop-Indent](Pop-Indent)
- [Get-Indent](Get-Indent)
- [Get-IndentSize](Get-IndentSize)
