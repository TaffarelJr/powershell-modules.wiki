<!-- Generated from the module when a release is published. Do not edit. -->

Imports required modules at their minimum version or later.

## Syntax

```powershell
Import-RequiredModule [-Module] <psobject[]> [<CommonParameters>]
```

## Description

A module already loaded at a good enough version is left as it is, along with the state it holds: this does not reload it. That includes a module imported by its path and not on PSModulePath, which Test-RequiredModule counts too. When only an older version is loaded, the newer one is imported from PSModulePath as well and its commands are the ones that run.

Modules are imported into the global session, so they stay loaded for the caller rather than only inside this module.

Every module is checked for a valid name and minimum before the first is imported. A module that cannot be imported is a terminating error for the call, and in a pipeline it stops the pipeline.

## Examples

### Example 1

```powershell
Get-RequiredModule -Path ./RequiredModules.psd1 | Import-RequiredModule
```

Imports every module the manifest names.

## Parameters

### -Module

One result from Get-RequiredModule, or several, as an array or from the pipeline. An empty array imports nothing. A hand-made object works too, with a Name that is a plain module name and, optionally, a MinimumVersion; without one any version will do. Anything else is refused before anything is imported.

- **Type:** `PSObject[]`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.Management.Automation.PSCustomObject. A result of Get-RequiredModule, with a Name and a MinimumVersion.

## Outputs

None. The modules are imported into the session.

## Related links

- [RequiredModules](RequiredModules)
- [Get-RequiredModule](Get-RequiredModule)
- [Assert-RequiredModule](Assert-RequiredModule)
