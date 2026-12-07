<!-- Generated from the module when a release is published. Do not edit. -->

`Invoke-Indented` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Runs a script block with an indented region active, putting the indent back where it started even if the block throws.

## Syntax

```powershell
Invoke-Indented [-ScriptBlock] <scriptblock> [[-Width] <int>] [<CommonParameters>]
```

## Description

Calls Push-Indent, runs the script block, and calls Pop-Indent, even when the block throws. An error the block throws reaches the caller, after the indent is back. A block that pushes or pops levels of its own should leave them balanced. The block runs in the caller's own scope, as ForEach-Object's does, so a variable it assigns is the caller's variable.

## Examples

### Example 1

```powershell
Invoke-Indented { Get-IndentSize }
```

Returns 2, the indent while the block runs; afterward the indent is what it was before.

### Example 2

```powershell
Invoke-Indented -Width 4 { Invoke-Indented { Get-IndentSize } }
```

Returns 6: the block's level and the nested block's add together.

## Parameters

### -ScriptBlock

The code to run with the indent active.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 1

### -Width

Spaces added for the duration of the script block. See Push-Indent.

- **Type:** `Int32`
- **Required:** no
- **Position:** 2
- **Default value:** `$script:IndentWidth`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Object. Whatever the script block writes, one item at a time.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Push-Indent](Push-Indent)
- [Pop-Indent](Pop-Indent)
