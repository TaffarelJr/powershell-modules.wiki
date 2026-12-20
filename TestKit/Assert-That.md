<!-- Generated from the module when a release is published. Do not edit. -->

Records one pass or fail case against a boolean condition.

## Syntax

```powershell
Assert-That [-Condition] <Object> [-Message] <string> [<CommonParameters>]
```

## Description

Prints the case with its message: "ok" for a pass, and "FAIL" for a failure, which also says where in the test file the assertion was made. A failure is counted and printed, not thrown: Complete-TestRun turns the count into the exit code of the file.

Every runspace of the process shares one tally, so an assertion made in a ForEach-Object -Parallel block is counted as well.

## Examples

### Example 1

```powershell
$exists = Test-Path -LiteralPath $path
Assert-That -Condition $exists -Message 'The file was created'
```

Records one passed or failed case, and prints it with the message.

## Parameters

### -Condition

The condition being asserted: \$true or \$false, as a comparison gives. Anything else is refused with an error and is not counted as a case, since a number or a text read as a boolean passes whenever it is not zero or empty. Write the comparison out, such as \$items.Count -gt 0.

- **Type:** `Object`
- **Required:** yes
- **Position:** 1

### -Message

Names the case: what was checked, under what condition.

- **Type:** `String`
- **Required:** yes
- **Position:** 2

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The case is counted and printed.

## Related links

- [TestKit](TestKit)
- [Complete-TestRun](Complete-TestRun)
