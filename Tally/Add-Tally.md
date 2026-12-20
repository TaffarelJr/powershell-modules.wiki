<!-- Generated from the module when a release is published. Do not edit. -->

Adds to the count of each tag you give, or merges counts in.

## Syntax

```powershell
Add-Tally [[-Amount] <long>] [[-Tag] <string[]>] [<CommonParameters>]
Add-Tally -Counts <Object> [<CommonParameters>]
```

## Description

Every tag is a counter of its own: Add-Tally 5 -Tag A, B adds 5 to A and 5 to B. An add with no tag goes to the default counter, named (untagged), which a tag of that name also reaches.

The module assigns no meaning to a tag: a category such as "passed", a file extension, and the id of a run are all just tags. To count along a second dimension, put it in the tag, as in "run 42:passed". Get-Tally does not combine counters, so to read a combined count, add under a tag that stands for it as well. Tags are dimensions to count along, not identifiers; a tag that is different on every add makes every add its own counter in memory.

With -Counts, or with input from the pipeline, it merges counts that were kept somewhere else: a dictionary of counts, or pairs, each added to its counter. What Get-Tally returns goes straight back in, so Get-Tally \| ConvertTo-Json in one process and ConvertFrom-Json \| Add-Tally in another hands the counts over. A pair is an object with a Name or Key and a Value or Count, as a dictionary entry or what Group-Object writes is. A dictionary, a hashtable included, is read as one count for each key, even when its keys are Name and Value.

A name must be one a tag can be, and an entry with no name or no count is refused. Each count must be of an integer type that fits a \[long\]: Byte, Int16, Int32, Int64, SByte, UInt16 or UInt32. A value of any other type is refused even when it is whole: a BigInteger, a Decimal, a Double, a Single, a UInt64, or a number written as text. A JSON 1.0 is a Double, so it is refused too.

A dictionary is merged all or nothing, and so is an array of pairs given to -Counts. Pairs piped in are merged one at a time, so a bad one stops the merge with the pairs before it already added. That includes pairs read with ConvertFrom-Json, which pipes them one at a time.

Names are not case-sensitive, and a counter keeps the spelling it was first added with. A tag repeated in -Tag is added to once; names repeated in a merge add up.

The counts are kept for the whole process and are safe to add to from any runspace, those of ForEach-Object -Parallel included. They last as long as the process does, through a re-import of the module or an import in another runspace. Only Clear-Tally resets them, a tag at a time. Counts do not pass between processes except by being merged in.

An add that would take a count past what a \[long\] holds is refused with a terminating error, and changes no count at all, the counts of its other tags included.

## Examples

### Example 1

```powershell
Clear-Tally -Tag '(untagged)'
Add-Tally 10
Add-Tally -Amount -3
Get-Tally -Tag '(untagged)'
```

Returns (untagged) with the value 7: an add with no tag goes to the default counter, and a negative amount takes away.

### Example 2

```powershell
Add-Tally -Tag passed, 'run 42:passed'
```

Adds one to passed and to "run 42:passed".

### Example 3

```powershell
Clear-Tally -Tag A, B
Add-Tally -Counts @{ A = 2; B = 5 }
Add-Tally -Counts @{ a = 1 }
Get-Tally -Tag A, B
```

Returns A with the value 3 and B with 5: a merge adds each count to its counter, whatever the case of its name.

### Example 4

```powershell
$json = '[{"Name":"build","Value":3},{"Name":"test","Value":2}]'
$json | ConvertFrom-Json | Add-Tally
```

Merges counts another process printed with Get-Tally \| ConvertTo-Json.

## Parameters

### -Amount

How much to add. Defaults to 1. A negative amount takes away. A fraction is rounded to the nearest whole number, a half to the even one, and a number written as text is converted the same way.

- **Type:** `Int64`
- **Required:** no
- **Position:** 1
- **Parameter sets:** `Event`
- **Default value:** `1`

### -Tag

The tags to add under: one line each, with no space at either end. A null, empty or blank tag is refused. Omit it to add to the default counter.

- **Type:** `String[]`
- **Required:** no
- **Position:** 2
- **Aliases:** `-Tags`
- **Parameter sets:** `Event`

### -Counts

The counts to merge in: a dictionary of counts, a pair, or several pairs. A null is refused; an empty dictionary or list adds nothing. Cannot be combined with -Amount or -Tag.

- **Type:** `Object`
- **Required:** yes
- **Position:** named
- **Parameter sets:** `Merge`
- **Accepts pipeline input:** yes (ByValue)

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.Object. A dictionary of counts, or a pair; each is merged in turn.

## Outputs

None. The counts are kept; nothing is written.

## Related links

- [Tally](Tally)
- [Get-Tally](Get-Tally)
- [Clear-Tally](Clear-Tally)
