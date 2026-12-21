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
    m_ProcessInvocation["ProcessInvocation"]
    m_RequiredModules["RequiredModules"]
    m_Tally["Tally"]
    m_TestKit["TestKit"]
    m_TestRunner["TestRunner"]

    m_TestRunner -->|depends on| m_ConsoleOutput
    m_TestRunner -->|depends on| m_ProcessInvocation
    m_TestRunner -->|depends on| m_Tally
```

### [ConsoleOutput](ConsoleOutput)

Indent-aware console output for PowerShell scripts: banners, headers, name and value lines, progress lines that end with how it went, and status lines such as failure, success and warning.

`TaffarelJr.ConsoleOutput` · [0.1.1](https://www.powershellgallery.com/packages/TaffarelJr.ConsoleOutput/0.1.1) · 19 commands · [Changelog](ConsoleOutput-Changelog)

### [FileText](FileText)

Reads a text file with its encoding and line ending, and writes text back in the encoding the file already had. Replaces a token in one file, or in the contents and names under a folder.

`TaffarelJr.FileText` · [0.1.1](https://www.powershellgallery.com/packages/TaffarelJr.FileText/0.1.1) · 6 commands · [Changelog](FileText-Changelog)

### [ProcessInvocation](ProcessInvocation)

Runs external commands such as git with their output captured, optionally with an environment of their own and a time limit, throwing a clear error when one fails or returning the outcome instead, and hides URL credentials and secret values in what a message could leak.

`TaffarelJr.ProcessInvocation` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.ProcessInvocation/0.1.0) · 4 commands · [Changelog](ProcessInvocation-Changelog)

### [RequiredModules](RequiredModules)

Declares the PowerShell Gallery modules a script needs in a small manifest of its own, then checks them, installs what is missing or too old without a prompt, updates them to the newest version, and imports them, on a developer's machine and in CI alike.

`TaffarelJr.RequiredModules` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.RequiredModules/0.1.0) · 6 commands · [Changelog](RequiredModules-Changelog)

### [Tally](Tally)

Tagged counters for PowerShell scripts: add to the count of each tag you choose, read every count as a name and a value to sort, total, show or hand to another process, or clear them.

`TaffarelJr.Tally` · [0.2.0](https://www.powershellgallery.com/packages/TaffarelJr.Tally/0.2.0) · 3 commands · [Changelog](Tally-Changelog)

### [TestKit](TestKit)

A small test kit for PowerShell test files written as plain scripts rather than Pester blocks: assertions that are counted and printed, a pass and fail count that becomes the file's exit code, and a way to skip a file on purpose.

`TaffarelJr.TestKit` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.TestKit/0.1.0) · 9 commands · [Changelog](TestKit-Changelog)

### [TestRunner](TestRunner)

Runs a folder of PowerShell test files that report through TaffarelJr.TestKit, each in a process of its own and several at once, stops a file that runs too long, and shows every file's result as it ends followed by the totals.

`TaffarelJr.TestRunner` · [0.1.0](https://www.powershellgallery.com/packages/TaffarelJr.TestRunner/0.1.0) · 1 command · [Changelog](TestRunner-Changelog)

## About these pages

These pages are made from each module's released package, so they describe what you install. A change merged to main shows up here at that module's next release.

Found a problem? Please [open an issue](https://github.com/TaffarelJr/powershell-modules/issues). The source is on [GitHub](https://github.com/TaffarelJr/powershell-modules), under the [MIT license](https://github.com/TaffarelJr/powershell-modules/blob/main/LICENSE).
