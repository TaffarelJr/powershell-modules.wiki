<!-- Generated from the module when a release is published. Do not edit. -->

Returns the count of each tag as a name and a value.

## Syntax

```powershell
Get-Tally [[-Tag] <string[]>] [<CommonParameters>]
```

## Description

With no tag, every counter: the default counter, (untagged), first, then the others sorted by ordinal comparison, without regard to case. The default counter is always there, at zero until something untagged is added.

With tags, only those counters, in the order given, a repeated tag once. Names are not case-sensitive, and a tag comes back spelled as you gave it. A tag with no counter, because nothing was added under it or it was cleared since, is left out rather than listed at zero; the default counter is the exception: asked for as (untagged), it is always listed. Counting what comes back, @(Get-Tally -Tag A).Count, tells whether A has a counter. A counter exists from the first add under it, even an add of zero, until it is cleared.

Each result is an object with a Name and a Value, a \[long\]. They are data, so the caller decides what to do with them: sort or filter them, add up the ones that belong together, pipe them to Show-FieldList in TaffarelJr.ConsoleOutput, or to ConvertTo-Json to hand them to another process; ConvertTo-Json writes a single result as an object rather than an array, and Add-Tally reads either back. No grand total is kept: add up the results. Add up counts as \[long\] values: Measure-Object -Sum returns a \[double\], which can lose digits above 2^53, about 9e15.

## Examples

### Example 1

```powershell
Clear-Tally -Tag '(untagged)', red, blue
Add-Tally 2 -Tag red, blue
Add-Tally 4 -Tag red
Get-Tally
```

Returns every counter: (untagged) with 0, blue with 2, and red with 6, besides any others the process holds.

### Example 2

```powershell
Clear-Tally -Tag passed, skipped, failed
Add-Tally 6 -Tag passed
Add-Tally 0 -Tag skipped
Get-Tally -Tag skipped, passed, failed
```

Returns skipped with 0 and passed with 6, in that order; failed has no counter, so it is left out.

### Example 3

```powershell
Clear-Tally -Tag A
Add-Tally 4 -Tag A
Get-Tally -Tag A | ConvertTo-Json -Compress
```

Returns {"Name":"A","Value":4}, an object rather than an array, which ConvertFrom-Json \| Add-Tally reads back.

## Parameters

### -Tag

The tags to read: one line each, with no space at either end. A null, empty or blank tag is refused rather than taken to mean every counter. Omit it for all of them.

- **Type:** `String[]`
- **Required:** no
- **Position:** 1
- **Aliases:** `-Tags`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Management.Automation.PSCustomObject. One for each counter, with a Name and a Value.

## Related links

- [Tally](Tally)
- [Add-Tally](Add-Tally)
- [Clear-Tally](Clear-Tally)
