<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Failure` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Reports that something did not succeed.

## Syntax

```powershell
Show-Failure [-Text] <string> [<CommonParameters>]
```

## Description

Writes the text in red, behind a cross, at the current indent.

Prints a single formatted message; it does not render an ErrorRecord. A terminating error is better served by a plain throw and PowerShell's own error display. This is for a "this one thing failed" line alongside Show-Skip and Show-Success. If a line was left open, it is ended first.

## Examples

### Example 1

```powershell
Show-Failure 'Build failed'
```

Prints a red line starting with a cross.

## Parameters

### -Text

The line to print.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The line to print; each one is printed in turn.

## Outputs

None. The line is written to the host.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Get-Indent](Get-Indent)
- [Show-Success](Show-Success)
