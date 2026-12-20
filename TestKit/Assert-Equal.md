<!-- Generated from the module when a release is published. Do not edit. -->

Asserts two values are equal, printing both on failure.

## Syntax

```powershell
Assert-Equal [-Expected] <Object> [-Actual] <Object> [-Message] <string> [<CommonParameters>]
```

## Description

Strictly, where PowerShell's own -eq is forgiving: strings compare code point by code point, so case counts and so does an invisible character such as a byte order mark, and a string never equals a number or a boolean. \$null equals only \$null, and an array equals only an array with equal elements in the same order. Dictionaries are compared by their keys, exactly ('a' is not 'A'), and their values. PSCustomObjects are compared by their property names, case-sensitively, and their values. Nested values are compared the same way, and a value that contains itself is compared once, not forever.

Numbers of different types compare by value, exactly, and NaN equals NaN. The numbers are the primitive integer and floating-point types and decimal; a BigInteger, Int128, UInt128 or Half compares by type and Equals. A decimal matches a floating-point number only when it is the nearest one to it, so \[decimal\]0.3 equals 0.3 but not 0.1 + 0.2. An XML node is compared by its markup. Any other object must be the same type and Equals.

A failure prints both values as compact JSON, each cut after 240 characters, which keeps 'a b' apart from 'a','b', \$null from '' and 1 from '1'. Both values are required, even when one is \$null, so a forgotten -Actual cannot pass by accident.

A failed case is counted and printed, not thrown: Complete-TestRun turns the count into the exit code of the file.

## Examples

### Example 1

```powershell
Assert-Equal -Expected 4 -Actual (2 + 2) -Message '2 + 2 is 4'
```

Passes: both are the number 4.

### Example 2

```powershell
Assert-Equal -Expected 'Abc' -Actual 'abc' -Message 'Case counts'
```

Fails, and prints "expected "Abc", got "abc"" after the message.

## Parameters

### -Expected

The value the case requires.

- **Type:** `Object`
- **Required:** yes
- **Position:** 1

### -Actual

The value produced by the code under test.

- **Type:** `Object`
- **Required:** yes
- **Position:** 2

### -Message

Names the case: what was checked, under what condition.

- **Type:** `String`
- **Required:** yes
- **Position:** 3

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The case is counted and printed.

## Related links

- [TestKit](TestKit)
- [Assert-That](Assert-That)
