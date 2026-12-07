<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Banner` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Prints text centered inside a full box, for an announcement.

## Syntax

```powershell
Show-Banner [-Text] <string> [-Trim] [<CommonParameters>]
```

## Description

Writes a blank line, a box with a side character on every line, and another blank line, all in cyan, at the current indent. Each line of the text is centered on its own; when it cannot be centered exactly, the extra column goes on the right. The box spans the console less the indent, or 80 columns when there is no window to measure or standard output is redirected. A line break in the text starts a new line. Text is not wrapped: a line wider than the box widens it. Width is counted in characters, so wide characters, emoji and color codes in the text can push the right border out of line.

## Examples

### Example 1

```powershell
Show-Banner 'BUILD FAILED'
```

Prints the text centered inside a box as wide as the console.

### Example 2

```powershell
Show-Banner 'BUILD FAILED' -Trim
```

Prints the text inside a box as wide as the text.

## Parameters

### -Text

The text to print. A line break starts a new line.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

### -Trim

Shrinks the box to the widest line of the text instead of spanning the console.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The text to print; each one is boxed in turn.

## Outputs

None. The box is written to the host.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Get-Indent](Get-Indent)
- [Show-Header](Show-Header)
