<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Detail` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Adds a continuation line, indented under the message above it.

## Syntax

```powershell
Show-Detail [-Text] <string> [<CommonParameters>]
```

## Description

Writes the text in dark gray, with no marker of its own, three spaces in from the current indent. Meant to sit under the text of a Show-Failure or Show-Success line. If a line was left open, it is ended first.

## Examples

### Example 1

```powershell
Show-Failure 'Build failed'
Show-Detail 'See build.log for the compiler output.'
```

Adds a line under the failure.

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
- [Show-Info](Show-Info)
