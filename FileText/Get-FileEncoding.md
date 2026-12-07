<!-- Generated from the module when a release is published. Do not edit. -->

`Get-FileEncoding` is a command in the [TaffarelJr.FileText](FileText) module.

Returns the encoding a file is written in, from the byte order mark it currently starts with.

## Syntax

```powershell
Get-FileEncoding [-Path] <string> [<CommonParameters>]
```

## Description

Rewriting a file through PowerShell's own defaults is lossy: Set-Content writes UTF-8 without a BOM, so a file that had one loses it, and a UTF-16 file is silently transcoded. Reading the mark and handing it back keeps a content edit to just the content. UTF-8, UTF-16, and UTF-32 marks are recognized, in both byte orders where there is a choice.

UTF-8 without a BOM is the fallback, which is also what .NET assumes when it decodes. A file in a legacy encoding such as Windows-1252 has no mark to read, so it is reported as UTF-8 too, and the encoding returned throws when it is asked to decode that file.

The marks overlap in one place: FF FE 00 00 starts both UTF-32 little endian and UTF-16 little endian text whose first character is U+0000. It is read as UTF-32, so such a UTF-16 file is reported as UTF-32.

A file that cannot be inspected - missing, a folder, not on the file system - is a terminating error, and in a pipeline it stops the pipeline.

## Examples

### Example 1

```powershell
Get-FileEncoding -Path ./README.md
```

Returns the encoding README.md is written in.

### Example 2

```powershell
Get-ChildItem -File -Filter *.cs -Recurse | Get-FileEncoding
```

Returns the encoding of every C\# file under the current folder, one per file, in the order they are listed.

## Parameters

### -Path

The file to inspect. A relative path is relative to PowerShell's current location. Path strings can be piped in, and so can files from Get-ChildItem (by their FullName or PSPath) and Resolve-Path output (by its Path).

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue, ByPropertyName)

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The path of a file; or any object with a FullName, PSPath, or Path property, such as the files Get-ChildItem returns.

## Outputs

System.Text.Encoding. The encoding, which throws on text it cannot map instead of substituting a character.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md)
- [Get-LineEnding](Get-LineEnding)
