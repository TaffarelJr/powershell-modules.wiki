<!-- Generated from the module when a release is published. Do not edit. -->

Asserts a script block throws, and optionally what it throws.

## Syntax

```powershell
Assert-Throws [-ScriptBlock] <scriptblock> [-Message] <string> [[-MessageLike] <string[]>] [[-ExceptionType] <type>] [<CommonParameters>]
```

## Description

With neither -MessageLike nor -ExceptionType, any error counts, including a typo in a command name. Say what is expected whenever it matters.

A non-terminating error the block writes counts as a throw too: the block runs with \$ErrorActionPreference set to Stop, in the caller's scope and globally, and both are put back afterwards. A wrapper that reports a failure with Write-Error is caught the same way as one that throws.

Both checks look at the exception thrown and every inner exception under it, since what was really thrown often arrives wrapped, such as the exception of a .NET method inside a MethodInvocationException. An AggregateException contributes each of its inner exceptions, not only the first.

A failed case is counted and printed, not thrown: Complete-TestRun turns the count into the exit code of the file.

## Examples

### Example 1

```powershell
$read = { Get-Item -LiteralPath $missing -ErrorAction Stop }
Assert-Throws -ScriptBlock $read `
    -MessageLike '*Cannot find path*' `
    -Message 'A missing file is an error'
```

Passes only if the block throws with a message containing the text.

### Example 2

```powershell
Assert-Throws -ScriptBlock { [IO.File]::ReadAllText($missing) } `
    -ExceptionType ([IO.FileNotFoundException]) `
    -Message 'A missing file is not found'
```

Passes although PowerShell wraps the exception in a MethodInvocationException: the inner exception is the one that matches.

### Example 3

```powershell
$pattern = "*no such folder '$([WildcardPattern]::Escape('[x]'))'*"
Assert-Throws -ScriptBlock { Get-Folder '[x]' } `
    -MessageLike $pattern `
    -Message 'A bracketed name is named'
```

Matches a message holding literal brackets.

## Parameters

### -ScriptBlock

The code expected to throw.

- **Type:** `ScriptBlock`
- **Required:** yes
- **Position:** 1

### -Message

Names the case: what was checked, under what condition.

- **Type:** `String`
- **Required:** yes
- **Position:** 2

### -MessageLike

Wildcard patterns the thrown message must match, as -like matches them: ignoring case, whatever the current culture is, with \* ? and \[ \] as wildcards. Give several to check that it contains each of several things; each must match the message of the exception or of one of its inner exceptions. For a literal bracket, escape the text with \[WildcardPattern\]::Escape.

- **Type:** `String[]`
- **Required:** no
- **Position:** 3

### -ExceptionType

The type the thrown exception, or one of its inner exceptions, must be or derive from.

- **Type:** `Type`
- **Required:** no
- **Position:** 4

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The case is counted and printed.

## Related links

- [TestKit](TestKit)
- [Assert-That](Assert-That)
