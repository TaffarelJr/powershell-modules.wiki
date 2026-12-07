<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Skip` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Reports that something was already done, so nothing changed.

## Syntax

```powershell
Show-Skip [-Text] <string> [<CommonParameters>]
```

## Description

Writes the text in dark gray, behind a skip marker, at the current indent. If a line was left open, it is ended first.

## Examples

### Example 1

```powershell
Show-Skip 'Packages are already restored'
```

Prints a dark gray line starting with a skip marker.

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
