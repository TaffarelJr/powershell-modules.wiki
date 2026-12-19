<!-- Generated from the module when a release is published. Do not edit. -->

Returns the current indent as spaces, ready to put in front of a line.

## Syntax

```powershell
Get-Indent [<CommonParameters>]
```

## Description

As many spaces as the widths pushed by Push-Indent or Invoke-Indented and not yet taken off add up to. An empty string when nothing is pushed. Get-IndentSize returns the same indent as a number.

## Examples

### Example 1

```powershell
Push-Indent
Write-Host "$(Get-Indent)nested line"
Pop-Indent
```

Prints the line two spaces in, then takes the level off again.

## Inputs

None.

## Outputs

System.String. The indent, as spaces.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Get-IndentSize](Get-IndentSize)
- [Push-Indent](Push-Indent)
