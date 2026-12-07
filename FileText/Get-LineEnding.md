<!-- Generated from the module when a release is published. Do not edit. -->

`Get-LineEnding` is a command in the [TaffarelJr.FileText](FileText) module.

Returns the line ending already used in a piece of text.

## Syntax

```powershell
Get-LineEnding [-Content] <string> [<CommonParameters>]
```

## Description

Whichever of CRLF and bare LF the text uses more often, so a file with a stray odd line is not converted wholesale to the odd one out; a tie goes to CRLF. A CRLF's own LF is not counted as a bare one. Falls back to this process's own default only for content that carries no line ending to read at all, such as a brand new file. A bare CR, the classic Mac OS ending, is not counted, so text that uses only that gets the fallback too.

## Examples

### Example 1

```powershell
Get-LineEnding -Content (Get-Content -Raw -LiteralPath ./README.md)
```

Returns "\`r\`n" when README.md has at least as many CRLF endings as bare LF ones, "\`n" when it has more bare LF ones, and this process's own line ending when it has neither.

## Parameters

### -Content

The text to inspect.

- **Type:** `String`
- **Required:** yes
- **Position:** 1

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None. The text is given with -Content.

## Outputs

System.String. The line ending: CRLF or LF, or this process's own default when the text has none.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md)
- [Get-FileEncoding](Get-FileEncoding)
