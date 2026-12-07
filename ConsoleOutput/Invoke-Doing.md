<!-- Generated from the module when a release is published. Do not edit. -->

`Invoke-Doing` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Announces work, runs a script block, and ends the line with how it went.

## Syntax

```powershell
Invoke-Doing [-Text] <string> [-ScriptBlock] <scriptblock> [<CommonParameters>]
```

## Description

Writes the line Show-Doing writes, runs the block, and ends the line as Show-Done does: with "done" when the block ends normally, with "failed" in red when it throws, and with "stopped" in yellow when it is left with break or continue. Whatever happens, the line is ended, so nothing is left open for the next write to run on to.

What the block writes is passed on once the line has ended, not before, so none of it lands on the end of the open line. When the block throws, its output is not passed on, and the error reaches the caller after the line has ended. A break or continue goes on to the caller's loop after the line has ended.

The block runs in the caller's own scope, as ForEach-Object's does, so a variable it assigns is the caller's variable. A block that writes with this module's own commands ends the line first, and its outcome is then written on a line of its own, as Show-Done does when no line is open.

## Examples

### Example 1

```powershell
Invoke-Doing 'Restoring' { Restore-Packages }
```

Prints "Restoring ..." and, when the block ends, "done" on the same line.

### Example 2

```powershell
$lines = Invoke-Doing 'Reading' { Get-Content -Path 'settings.txt' }
```

Prints "Reading ... done" and returns every line of the file.

## Parameters

### -Text

What is about to be attempted, as Show-Doing takes it.

- **Type:** `String`
- **Required:** yes
- **Position:** 1

### -ScriptBlock

The work to do.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 2

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None. The text and the script block are given with -Text and -ScriptBlock.

## Outputs

System.Object. What the script block writes, one item at a time. Nothing comes out when the block throws or is left with break or continue.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Show-Doing](Show-Doing)
- [Show-Done](Show-Done)
