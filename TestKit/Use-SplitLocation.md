<!-- Generated from the module when a release is published. Do not edit. -->

Runs a script block with PowerShell's location in one folder and the process's working directory in another, then puts both back.

## Syntax

```powershell
Use-SplitLocation [-Location] <string> [-ProcessDirectory] <string> [-ScriptBlock] <scriptblock> [<CommonParameters>]
```

## Description

Set-Location moves only PowerShell's location. .NET resolves a relative path against the process's working directory, and a program started through System.Diagnostics.Process starts in it, so code that hands a relative path or a default directory to .NET reads and writes the wrong folder while PowerShell's own commands look in the right one. A test that never separates the two cannot see that mistake.

The block runs in the caller's own scope, so a variable it assigns is the caller's variable. Both locations are restored even when the script block throws, and what it throws ends this command with that error.

## Examples

### Example 1

```powershell
$read = Use-SplitLocation -Location $here -ProcessDirectory $there `
    -ScriptBlock { Read-TextFile -Path .\f.txt }
```

Reads .\\f.txt with PowerShell in \$here and the process in \$there; a function that resolved the path the .NET way would read the file in \$there instead.

## Parameters

### -Location

The folder PowerShell is in while the block runs.

- **Type:** `String`
- **Required:** yes
- **Position:** 1

### -ProcessDirectory

The file-system folder the process is in while the block runs.

- **Type:** `String`
- **Required:** yes
- **Position:** 2

### -ScriptBlock

The code to run.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 3

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Object. Whatever the script block writes, one item at a time.

## Related links

- [TestKit](TestKit)
