<!-- Generated from the module when a release is published. Do not edit. -->

Clears the count of each tag you give.

## Syntax

```powershell
Clear-Tally [[-Tag] <string[]>] [<CommonParameters>]
```

## Description

Clears only the tags you give: the counters are independent, so clearing A does not lower B, whatever was added under both. Names are not case-sensitive, so clearing aBC clears Abc, and the tag (untagged) clears the default counter. Clearing a tag nothing was added under changes nothing and is not an error.

A call with no tag is refused, because there is no way to clear every counter. The counts are kept for the whole process and shared by every runspace, so a clear of everything would also wipe the counters other code in the process is keeping. They end with the process.

## Examples

### Example 1

```powershell
Clear-Tally -Tag A, B
```

Clears the counters of A and B, so a script that needs them to start from zero can begin here.

### Example 2

```powershell
Clear-Tally -Tag 'run 42:passed', 'run 42:failed'
```

Clears the two counters of run 42.

### Example 3

```powershell
Get-Tally | Where-Object Name -Like 'run 42:*' |
    ForEach-Object { Clear-Tally -Tag $_.Name }
```

Clears every counter of run 42, however many there are.

## Parameters

### -Tag

The tags to clear: one line each, with no space at either end. At least one is required. A null, empty or blank tag, or an empty list, is refused, so a variable that turned out empty cannot clear anything by accident.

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
