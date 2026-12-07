<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Doing` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Announces what is about to be attempted, on a line left open for its outcome.

## Syntax

```powershell
Show-Doing [-Text] <string> [<CommonParameters>]
```

## Description

Writes the text in cyan, behind a play marker and followed by " ...", at the current indent, and leaves the line open. Pair it with Show-Done, which ends the line with how it went. If a line was left open, it is ended first.

Any other command from this module that writes a line ends the open line first, so its text does not run on to the end of it. Output from anywhere else, such as the built-in Write-Warning, a native command or pipeline output reaching the host, does not: close the line with Show-Done before any of that.

Under -InformationAction Ignore nothing is written, so no line is left open.

## Examples

### Example 1

```powershell
Show-Doing 'Compiling'
Show-Done
```

Announces the work, then ends its line with "done" once it is over.

## Parameters

### -Text

What is about to be attempted.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. What is about to be attempted; each one is announced in turn.

## Outputs

None. The line is written to the host, left open.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Get-Indent](Get-Indent)
- [Invoke-Doing](Invoke-Doing)
- [Show-Done](Show-Done)
