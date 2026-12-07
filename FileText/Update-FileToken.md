<!-- Generated from the module when a release is published. Do not edit. -->

`Update-FileToken` is a command in the [TaffarelJr.FileText](FileText) module.

Replaces a token in one file's content, keeping its encoding and line ending.

## Syntax

```powershell
Update-FileToken [-Path] <string> -From <string> -To <string> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

The file is read once and written once, in the encoding it was read in, and its line endings are written as they were. The match is literal and case-sensitive, and every occurrence is replaced. A file without the token is left alone, whatever it holds.

A file whose first 8 KB hold a NUL is binary content, which an extension list cannot recognize and rewriting as text would destroy. It is never decoded: its bytes are searched for the token, as UTF-8, UTF-16, and UTF-32. One that holds the token is declined with a warning, so declining is not mistaken for there being nothing to do. UTF-16 or UTF-32 text without a byte order mark is full of NULs and is declined the same way.

Text that holds the token but is not valid in its encoding, such as Windows-1252 text read as UTF-8, throws and is left as it was: rewriting it would replace each such character for good.

A file that cannot be updated is a terminating error for that call, and in a pipeline it stops the pipeline: files after it are not touched, and files before it stay updated.

-WhatIf and -Confirm name each file that holds the token, once it has been read; a file without it is not named. With -WhatIf nothing is changed and nothing is returned, and with -Confirm a file declined at the prompt is left as it was and returns nothing.

With -Verbose, names each file as it is written, with its size and encoding.

## Examples

### Example 1

```powershell
Update-FileToken -Path ./Program.cs -From 'OldName' -To 'NewName'
```

Replaces the token in Program.cs, and returns \$true if it held the token and \$false if it did not.

### Example 2

```powershell
Get-ChildItem -File -Filter *.cs -Recurse |
    Update-FileToken -From 'OldName' -To 'NewName'
```

Replaces the token in every C\# file under the current folder, and returns one \$true or \$false for each.

## Parameters

### -Path

The file to update. A relative path is relative to PowerShell's current location. Path strings can be piped in, and so can files from Get-ChildItem (by their FullName or PSPath) and Resolve-Path output (by its Path). A folder, given or piped in, throws and so stops the pipeline: list files with Get-ChildItem -File.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue, ByPropertyName)

### -From

The token to replace. -WhatIf, -Confirm, -Verbose, and the warning for binary content show this text, so a secret should not be given where that output is kept.

- **Type:** `String`
- **Required:** yes
- **Position:** named

### -To

What to replace it with. Empty removes the token. No output shows it.

- **Type:** `String`
- **Required:** yes
- **Position:** named

### -WhatIf

Shows what would happen if the command runs. The command is not run.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

### -Confirm

Prompts for confirmation before the command runs.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The path of a file; or any object with a FullName, PSPath, or Path property, such as the files Get-ChildItem returns.

## Outputs

System.Boolean. Whether the file was rewritten, one per file. Nothing under -WhatIf, nor for a file declined at a -Confirm prompt.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.FileText/README.md)
- [Write-TextFile](Write-TextFile)
