<!-- Generated from the module when a release is published. Do not edit. -->

Reports a neutral note, neither an outcome nor a problem.

## Syntax

```powershell
Show-Info [-Text] <string> [<CommonParameters>]
```

## Description

Writes the text in gray, behind an information marker, at the current indent. If a line was left open, it is ended first.

## Examples

### Example 1

```powershell
Show-Info 'Restoring packages'
```

Prints a gray line starting with an information marker.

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

- [ConsoleOutput](ConsoleOutput)
- [Get-Indent](Get-Indent)
- [Show-Detail](Show-Detail)
