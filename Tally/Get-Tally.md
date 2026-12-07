<!-- Generated from the module when a release is published. Do not edit. -->

`Get-Tally` is a command in the [TaffarelJr.Tally](Tally) module.

Returns the count of each tag as a name and a value.

## Syntax

```powershell
Get-Tally [[-Tag] <string[]>] [<CommonParameters>]
```

## Description

With no tag, every counter: the default counter, (untagged), first, then the others sorted without regard to case. The default counter is always there, at zero until something untagged is added.

With tags, only those counters, in the order given, a repeated tag once. A tag nothing was added under is left out rather than listed at zero. A tag comes back spelled as you gave it.

Each result is an object with a Name and a Value, a \[long\]. They are data, so the caller decides what to do with them: sort or filter them, add up the ones that belong together, pipe them to Show-FieldList in TaffarelJr.ConsoleOutput, or to ConvertTo-Json to hand them to another process. Add-Tally reads them back. Add up counts as \[long\] values: Measure-Object -Sum returns a \[double\], which loses digits near the top of a \[long\].

## Examples

### Example 1

```powershell
Add-Tally 5 -Tag A, B
Add-Tally 3 -Tag A
Get-Tally
```

Returns (untagged) with 0, A with 8, and B with 5.

### Example 2

```powershell
Get-Tally -Tag B, A, Z
```

Returns B with 5 and A with 8, in that order; Z was never added.

## Parameters

### -Tag

The tags to read. A null, empty or blank tag is refused rather than taken to mean every counter. Omit it for all of them.

- **Type:** `String[]`
- **Required:** no
- **Position:** 1

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Management.Automation.PSCustomObject. One for each counter, with a Name and a Value.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.Tally/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.Tally/README.md)
- [Add-Tally](Add-Tally)
- [Clear-Tally](Clear-Tally)
