<!-- Generated from the module when a release is published. Do not edit. -->

Runs a script block and returns what it printed with Write-Host or Write-Information, one line for each call.

## Syntax

```powershell
Get-HostOutput [-ScriptBlock] <scriptblock> [<CommonParameters>]
```

## Description

Write-Host writes to the information stream, not to standard output, so a normal capture never sees it. The stream is merged into the output here, and only its records are kept: anything the block returned is discarded.

\$InformationPreference is set to Continue while the block runs, in the variable the caller sees, wherever it lives, and globally, where module code reads it, and is put back afterwards. A preference of Ignore would otherwise discard every line, so a check that nothing was printed would pass whatever the code did, and Stop would turn the first line into an error.

An error the block writes or throws ends this command with that error: the block runs with \$ErrorActionPreference set to Stop, in the caller's scope and globally, and both are put back afterwards, so a wrapper that reports a failure with Write-Error cannot slip past a check of what was printed.

## Examples

### Example 1

```powershell
$lines = @(Get-HostOutput { Write-Host 'a'; Write-Information 'b' })
Assert-Equal -Expected @('a', 'b') -Actual $lines `
    -Message 'Both lines were printed'
```

Captures what the block printed, one line for each call, and checks it.

## Parameters

### -ScriptBlock

The code to run and capture the printed output of.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 1

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.String. The text of each call, one at a time. Wrap the call in @() to collect it as an array.

## Related links

- [TestKit](TestKit)
- [Get-WarningOutput](Get-WarningOutput)
