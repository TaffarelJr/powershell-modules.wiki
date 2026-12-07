<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Warning` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Reports something worth attention that does not stop the run.

## Syntax

```powershell
Show-Warning [-Text] <string> [<CommonParameters>]
```

## Description

Writes the text in yellow, behind a warning sign, at the current indent.

This command writes to the host, not to the warning stream, so \$WarningPreference, -WarningAction and -WarningVariable do not apply to it. Use the built-in Write-Warning for a warning that should. If a line was left open, it is ended first.

## Examples

### Example 1

```powershell
Show-Warning 'The cache is stale'
```

Prints a yellow line starting with a warning sign.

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
