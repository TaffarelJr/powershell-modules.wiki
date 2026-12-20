<!-- Generated from the module when a release is published. Do not edit. -->

Prints why a test file is not running here and returns the exit code for it; end the file with exit (Skip-TestRun -Reason ...).

## Syntax

```powershell
Skip-TestRun [-Reason] <string> [<CommonParameters>]
```

## Description

For a file whose subject is unavailable on this machine, such as a tool that is not installed or a behavior that is Windows-only: it reports why and exits cleanly instead of failing. It only returns the code, so called without exit the file goes on to run its cases.

Throws if assertions have already run: a file is either skipped or run. Either way the tally is emptied, so the next file run in the same session starts from nothing.

## Examples

### Example 1

```powershell
if (-not (Get-Command -Name gh -ErrorAction SilentlyContinue)) {
    exit (Skip-TestRun -Reason 'gh is not installed here')
}
```

Skips the file before its first case when its subject is missing.

## Parameters

### -Reason

Why the file is not running, printed after "skipped - ".

- **Type:** `String`
- **Required:** yes
- **Position:** 1

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Int32. The exit code for the skipped file, always 0.

## Related links

- [TestKit](TestKit)
- [Complete-TestRun](Complete-TestRun)
