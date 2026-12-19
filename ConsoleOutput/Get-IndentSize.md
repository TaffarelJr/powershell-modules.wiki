<!-- Generated from the module when a release is published. Do not edit. -->

Returns the current indent as a number of spaces.

## Syntax

```powershell
Get-IndentSize [<CommonParameters>]
```

## Description

The sum of every width pushed by Push-Indent or Invoke-Indented and not yet taken off. Zero when nothing is pushed. Get-Indent returns the same indent as the spaces themselves.

## Examples

### Example 1

```powershell
Push-Indent -Width 4
Get-IndentSize
Pop-Indent
```

Returns 4, the width of the one level pushed.

## Inputs

None.

## Outputs

System.Int32. The indent, in spaces.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Get-Indent](Get-Indent)
- [Push-Indent](Push-Indent)
