<!-- Generated from the module when a release is published. Do not edit. -->

Reports whether a required module is installed at its minimum version or later.

## Syntax

```powershell
Test-RequiredModule [-Module] <psobject[]> [<CommonParameters>]
```

## Description

A module already loaded in this session counts, even one imported by its path and not on PSModulePath. That holds in this session only: a new process does not have the module loaded, and finds only what is on PSModulePath.

Versions compare as .NET \[Version\] values, so a module at '5.0' does not meet a minimum of '5.0.0' (see Get-RequiredModule).

Gives one answer per module, in the order given. Every module is checked for a valid name and minimum before any answer is given.

## Examples

### Example 1

```powershell
Get-RequiredModule -Path ./RequiredModules.psd1 | Test-RequiredModule
```

Returns \$true or \$false for each module the manifest names.

## Parameters

### -Module

One result from Get-RequiredModule, or several, as an array or from the pipeline. An empty array gives no answer. A hand-made object works too, with a Name that is a plain module name and, optionally, a MinimumVersion; without one any installed version is enough. Anything else is refused.

- **Type:** `PSObject[]`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.Management.Automation.PSCustomObject. A result of Get-RequiredModule, with a Name and a MinimumVersion.

## Outputs

System.Boolean. True when the module is installed at its minimum version or later, or at any version when it has no minimum, one answer per module.

## Related links

- [RequiredModules](RequiredModules)
- [Get-RequiredModule](Get-RequiredModule)
