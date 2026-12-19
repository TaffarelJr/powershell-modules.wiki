<!-- Generated from the module when a release is published. Do not edit. -->

Clears the count of each tag you give, or every count.

## Syntax

```powershell
Clear-Tally [[-Tag] <string[]>] [<CommonParameters>]
```

## Description

With no tag, clears every counter, the default counter included. With tags, clears only those: the counters are independent, so clearing A does not lower B, whatever was added under both. Names are not case-sensitive, so clearing aBC clears Abc, and the tag (untagged) clears the default counter. Clearing a tag nothing was added under changes nothing and is not an error.

## Examples

### Example 1

```powershell
Clear-Tally
```

Clears every counter, so a script that needs to start from zero can begin here.

### Example 2

```powershell
Clear-Tally -Tag 'run 42:passed', 'run 42:failed'
```

Clears the two counters of run 42.

## Parameters

### -Tag

The tags to clear: one line each, with no space at either end. A null, empty or blank tag is refused rather than taken to mean every counter, so a variable that turned out empty cannot clear everything. Omit it to clear every counter.

- **Type:** `String[]`
- **Required:** no
- **Position:** 1
- **Aliases:** `-Tags`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

None. The counts are cleared; nothing is written.

## Related links

- [Tally](Tally)
- [Add-Tally](Add-Tally)
- [Get-Tally](Get-Tally)
