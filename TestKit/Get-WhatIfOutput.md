<!-- Generated from the module when a release is published. Do not edit. -->

Runs a script block and returns what it wrote to the pipeline and the 'What if:' lines it printed, apart.

## Syntax

```powershell
Get-WhatIfOutput [-ScriptBlock] <scriptblock> [-CaptureError] [<CommonParameters>]
```

## Description

ShouldProcess prints its 'What if:' line straight to the host, on no stream a redirection can catch, so the block runs under a transcript of its own, in a new file in the temp folder, and the lines are read back from it. Every host line that starts with 'What if: ' counts, whoever printed it, and only in that exact case. The lines still show on the console as usual.

A message about an operation and a target ("Performing the operation ... on target ...") whose target holds line breaks comes back as one entry, its lines joined with a line feed.

The transcript is stopped and its file deleted whether or not the block throws. What the block throws, or writes as a non-terminating error, ends this command with that error unless -CaptureError is given: the block runs with \$ErrorActionPreference set to Stop, in the caller's scope and globally, and both are put back afterwards.

A transcript that is already running keeps running: the capture's own is started inside it and is the only one stopped, and the outer one records the 'What if:' lines as well. The block must not stop a transcript itself.

The capture's own transcript and file ignore \$WhatIfPreference and \$ConfirmPreference, so a block that tests a function under a session set to preview or to ask is captured all the same; the block itself still follows them.

## Examples

### Example 1

```powershell
$run = Get-WhatIfOutput { Remove-Item -LiteralPath $path -WhatIf }
Assert-Equal -Expected 0 -Actual $run.Output.Count `
    -Message 'It returns nothing'
Assert-That -Condition ($run.Messages.Count -eq 1) `
    -Message 'It says what it would do'
```

Checks that a call under -WhatIf returns nothing and says what it would do.

### Example 2

```powershell
$run = Get-WhatIfOutput -CaptureError {
    Install-Thing -Name 'Missing' -WhatIf
}
Assert-Equal -Expected 'Thing not found.' `
    -Actual $run.Error.Exception.Message `
    -Message 'It still fails'
```

Checks the failure and the 'What if:' lines printed before it, from one run.

## Parameters

### -ScriptBlock

The code to run, normally one call given -WhatIf. It sees the caller's variables and functions.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 1

### -CaptureError

Returns what the block threw as the result's Error instead of throwing it, alongside the 'What if:' lines and output written before the throw. Without it, Error is always \$null.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Management.Automation.PSCustomObject. One object with Output, the objects the block wrote to the pipeline (an array, empty when there were none); Messages, each 'What if:' message in the order printed (an array of strings, empty when there were none); and Error, the ErrorRecord the block threw when -CaptureError is given, otherwise \$null.

## Related links

- [TestKit](TestKit)
- [Get-HostOutput](Get-HostOutput)
