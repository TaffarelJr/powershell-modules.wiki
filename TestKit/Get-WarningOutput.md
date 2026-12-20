<!-- Generated from the module when a release is published. Do not edit. -->

Runs a script block and returns the text of each warning it wrote, one line for each warning.

## Syntax

```powershell
Get-WarningOutput [-ScriptBlock] <scriptblock> [<CommonParameters>]
```

## Description

The warning stream is merged into the output here, and only its records are kept: anything the block returned is discarded.

\$WarningPreference is set to Continue while the block runs, in the variable the caller sees, wherever it lives, and globally, where module code reads it, and is put back afterwards. A preference of SilentlyContinue would otherwise hide every warning, so a check that there were none would pass whatever the code did, and Stop would turn the first warning into an error.

An error the block writes or throws ends this command with that error: the block runs with \$ErrorActionPreference set to Stop, in the caller's scope and globally, and both are put back afterwards, so a wrapper that reports a failure with Write-Error cannot slip past a check of what was warned.

## Examples

### Example 1

```powershell
$warnings = @(Get-WarningOutput { Write-Warning 'careful' })
Assert-Equal -Expected @('careful') -Actual $warnings `
    -Message 'The warning was written'
```

Captures the text of each warning the block wrote, and checks it.

## Parameters

### -ScriptBlock

The code to run and capture the warnings of.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 1

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.String. The text of each warning, one at a time. Wrap the call in @() to collect it as an array.

## Related links

- [TestKit](TestKit)
- [Get-HostOutput](Get-HostOutput)
