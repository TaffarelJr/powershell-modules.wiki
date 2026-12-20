<!-- Generated from the module when a release is published. Do not edit. -->

Prints the pass and fail count and returns the exit code for the file.

## Syntax

```powershell
Complete-TestRun [-AllowEmpty] [<CommonParameters>]
```

## Description

The exit code is the number of failed cases, capped at 255, because a POSIX exit status keeps only its low eight bits: 256 failures would otherwise exit as success.

A file that made no assertions at all fails, since that looks the same as a bug that skipped them all. A file skipped on purpose says so with Skip-TestRun; one that checks by other means, such as throwing on a bad result, says so with -AllowEmpty.

The tally is emptied as it is read, so the next file run in the same session counts only its own cases.

## Examples

### Example 1

```powershell
exit (Complete-TestRun)
```

The last line of a test file: the exit code is how its failures reach the run.

### Example 2

```powershell
exit (Complete-TestRun -AllowEmpty)
```

Ends a file whose checks throw instead of going through the kit.

## Parameters

### -AllowEmpty

Accepts a file that made no assertions, instead of failing it. The file is then responsible for failing itself, by throwing. Such a file prints "allowed empty - checks run by other means" just before its count, so a runner can tell it from a file that crashed before asserting anything.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Int32. The exit code for the file: the number of failed cases, at most 255, or 1 for a file that asserted nothing without -AllowEmpty.

## Related links

- [TestKit](TestKit)
- [Assert-That](Assert-That)
- [Skip-TestRun](Skip-TestRun)
