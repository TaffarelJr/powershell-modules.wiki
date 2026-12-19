<!-- Generated from the module when a release is published. Do not edit. -->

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

Spaces added by this level, 0 or more: 2 unless given, the value the exported DefaultIndentWidth shows. Pop-Indent removes exactly this value, so nested levels can each use a different width safely.

- **Type:** `Int32`
- **Required:** no
- **Position:** 1

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The indent grows; nothing is returned.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Pop-Indent](Pop-Indent)
- [Get-Indent](Get-Indent)
- [Get-IndentSize](Get-IndentSize)
