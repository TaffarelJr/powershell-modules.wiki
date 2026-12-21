<!-- Generated from the module when a release is published. Do not edit. -->

Makes sure every module a manifest names is installed at its minimum version, installing what is missing without a prompt, and throws if that cannot be done.

## Syntax

```powershell
Assert-RequiredModule [-Data] <IDictionary> [-WhatIf] [-Confirm] [<CommonParameters>]
Assert-RequiredModule [-Path] <string> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

Meant for the top of a script, so the script finds what it needs wherever it runs, a developer's machine or CI alike. Each module that is missing or older than its minimum is installed without asking anyone, from the PowerShell Gallery for the current user, as Install-RequiredModule does, and an "Installing ... done" line reports it. Then the module is looked up again: an install that fails, or that leaves the module not found or still too old, throws at once with the reason, the install command to run by hand and the documentation link, rather than let a later step fail without a cause.

Install-RequiredModule only installs what is missing and returns; this also reads the manifests, checks the result, and fails when a requirement is still not met.

Several manifests may be piped in. They are checked together once the last one has been read: a module named in more than one is checked once, at the highest minimum any of them asks for, and modules are handled in name order.

This only checks and installs; it does not import. A module already loaded in this session counts, even one imported by its path and not on PSModulePath, so a new process, which does not have that module loaded, may still not find it. See Test-RequiredModule.

-Confirm asks before each install, and so does a \$ConfirmPreference of Medium or lower. A no skips that module, and every module skipped is named in one failure once the rest are done. Where no one can answer, such as a host started with -NonInteractive, the question fails instead. -Confirm:\$false is the same as leaving it out. With -WhatIf each install is named in a 'What if:' line and does not count as a failure; nothing is changed and nothing is returned.

A manifest that cannot be read, an install that fails, and a requirement that is still not met are each a terminating error for the call, and in a pipeline they stop the pipeline.

With -Verbose, shows the Install-PSResource command of each install.

## Examples

### Example 1

```powershell
Assert-RequiredModule -Path ./RequiredModules.psd1
```

Installs whatever is missing, or fails saying what could not be.

### Example 2

```powershell
@{ Pester = @{ MinimumVersion = '5.3.0' } } | Assert-RequiredModule
```

Checks a manifest built in code.

### Example 3

```powershell
Get-ChildItem -Recurse -Filter RequiredModules.psd1 |
    Assert-RequiredModule
```

Checks every manifest found below the current folder in one run.

### Example 4

```powershell
Assert-RequiredModule -Path ./RequiredModules.psd1 -Confirm
```

Asks before installing each missing module, and fails naming every one said no to.

## Parameters

### -Path

The path to a manifest file: see Get-RequiredModule for its format. Binds from the FullName or PSPath of a piped file.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Aliases:** `-FullName`, `-PSPath`
- **Parameter sets:** `ByPath`
- **Accepts pipeline input:** yes (ByPropertyName)

### -Data

The manifest itself, in the same shape, when a caller builds it in code instead of maintaining a separate .psd1 file. Accepts pipeline input.

- **Type:** `IDictionary`
- **Required:** yes
- **Position:** 1
- **Parameter sets:** `ByData`
- **Accepts pipeline input:** yes (ByValue)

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

System.String. The path of a manifest file; or any object with a FullName, PSPath, or Path property, such as the files Get-ChildItem returns.

System.Collections.IDictionary. A manifest built in code.

## Outputs

None. A module that cannot be made available is an error.

## Related links

- [RequiredModules](RequiredModules)
- [Get-RequiredModule](Get-RequiredModule)
- [Install-RequiredModule](Install-RequiredModule)
