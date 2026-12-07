<!-- Generated from the module when a release is published. Do not edit. -->

`Read-TextFile` is a command in the [TaffarelJr.FileText](FileText) module.

Reads a text file's content, encoding, and line ending, so a rewrite can preserve all three.

## Syntax

```powershell
Read-TextFile [-Path] <string> [-Encoding <Encoding>] [<CommonParameters>]
```

## Description

The file is decoded strictly. Text that is not valid in its encoding - a Windows-1252 file read as UTF-8, say, or a UTF-8 one read with -Encoding ASCII - throws rather than coming back with replacement characters, which a rewrite would then make permanent.

A file that cannot be read - missing, a folder, not on the file system, or not valid in its encoding - is a terminating error, and in a pipeline it stops the pipeline.

## Examples

### Example 1

```powershell
$file = Read-TextFile -Path ./README.md
```

Reads README.md; \$file.Content is its text, \$file.Encoding the encoding it is written in, and \$file.LineEnding its line ending.

### Example 2

```powershell
$file = Read-TextFile -Path ./legacy.txt `
    -Encoding ([Text.Encoding]::GetEncoding(1252))
```

Reads a Windows-1252 file, which has no byte order mark to read, as Windows-1252.

## Parameters

### -Path

The file to read. A relative path is relative to PowerShell's current location. Path strings can be piped in, and so can files from Get-ChildItem (by their FullName or PSPath) and Resolve-Path output (by its Path).

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue, ByPropertyName)

### -Encoding

What to read a file with no byte order mark as, instead of UTF-8. A byte order mark still decides. Takes a System.Text.Encoding object, such as \[Text.Encoding\]::GetEncoding(1252) - not a name like 'utf8' as Get-Content does. It comes back as the file's Encoding, without a mark of its own, so it describes the file as it was read.

- **Type:** `Encoding`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The path of a file; or any object with a FullName, PSPath, or Path property, such as the files Get-ChildItem returns.

## Outputs

System.Management.Automation.PSCustomObject. One per file, with Content, Encoding, and LineEnding.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md)
- [Get-FileEncoding](Get-FileEncoding)
- [Get-LineEnding](Get-LineEnding)
