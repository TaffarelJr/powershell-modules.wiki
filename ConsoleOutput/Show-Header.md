<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Header` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Prints text between two rules, to introduce a section that follows.

## Syntax

```powershell
Show-Header [-Text] <string> [-Trim] [<CommonParameters>]
```

## Description

Writes a blank line, a rule, the text left-justified, a closing rule and another blank line, all in cyan, at the current indent. The rules span the console less the indent and two columns, or 80 columns when there is no window to measure or standard output is redirected. A line break in the text starts a new line. Text is not wrapped: a line wider than the rules widens them. Width is counted in characters, so wide characters, emoji and color codes in the text can make the rules wider than the text shows.

## Examples

### Example 1

```powershell
Show-Header 'Build'
```

Prints the text between two rules as wide as the console.

### Example 2

```powershell
Show-Header 'Build' -Trim
```

Prints the text between two rules as wide as the text.

## Parameters

### -Text

The text to print. A line break starts a new line.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

### -Trim

Shrinks the rules to the widest line of the text instead of spanning the console.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The text to print; each one is printed in turn.

## Outputs

None. The header is written to the host.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Get-Indent](Get-Indent)
- [Show-Banner](Show-Banner)
