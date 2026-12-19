<!-- Generated from the module when a release is published. Do not edit. -->

<p align="center"><img src="https://raw.githubusercontent.com/TaffarelJr/powershell-modules/main/assets/icon.svg" width="96" alt="powershell-modules"></p>

Reusable PowerShell, kept in modules so it is written once and can be tested, which leaves a script with only a few simple calls. Each module is independently versioned and published to the [PowerShell Gallery](https://www.powershellgallery.com).

## Get started

Each module installs on its own, and its page says what it requires:

```powershell
Install-PSResource -Name TaffarelJr.ConsoleOutput
```

## Modules

```mermaid
flowchart RL
    m_ConsoleOutput["ConsoleOutput"]
    m_FileText["FileText"]
    m_Tally["Tally"]
```

### [ConsoleOutput](ConsoleOutput)

Indent-aware console output for PowerShell scripts: boxed banners, headers, a progress line that is opened and later ended with how it went, name and value lines and lists of them, and status lines (detail, failure, info, skip, success and warning) with their own emoji markers and colors, printed at an indent you add and take off levels of, or run a script block one level in.

`TaffarelJr.ConsoleOutput` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.ConsoleOutput/0.1.0) · 19 commands · [Changelog](ConsoleOutput-Changelog)

### [FileText](FileText)

Reads and writes text files for scripts that rewrite text without disturbing it: the line ending a piece of text uses, the encoding a file is in from its byte order mark, a file's content, encoding and line ending together, decoded strictly so that invalid text is refused, text written back in the encoding and line ending the file already had, a token replaced in a file's content without disturbing either, and a token replaced across the contents and names under a folder.

`TaffarelJr.FileText` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.FileText/0.1.0) · 6 commands · [Changelog](FileText-Changelog)

### [Tally](Tally)

Tagged counters for PowerShell scripts: add to the count of each tag you choose, read every count as a name and a value to sort, total, show or hand to another process, or clear them.

`TaffarelJr.Tally` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.Tally/0.1.0) · 3 commands · [Changelog](Tally-Changelog)

## About these pages

These pages are made from each module's released package, so they describe what you install. A change merged to main shows up here at that module's next release.

Found a problem? Please [open an issue](https://github.com/TaffarelJr/powershell-modules/issues). The source is on [GitHub](https://github.com/TaffarelJr/powershell-modules), under the [MIT license](https://github.com/TaffarelJr/powershell-modules/blob/main/LICENSE).
