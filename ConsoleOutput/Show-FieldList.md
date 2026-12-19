<!-- Generated from the module when a release is published. Do not edit. -->

Prints a list, a dictionary or an object as fields, with their values lined up.

## Syntax

```powershell
Show-FieldList [-InputObject] <Object> [-Budget <int>] [-Depth <int>] [<CommonParameters>]
```

## Description

Prints each element as a field, as Show-Field does, in gray at the current indent. The names of the fields printed with their value on the same line are padded to the longest of them, so those values start in the same column. A name that heads nested fields is neither padded nor counted.

A list is its elements, named by their position from 0. A dictionary is its entries, named by their keys; a hashtable keeps no order, so its entries are sorted by name, and any other dictionary keeps its own order. An object is its properties. An element with a Name or Key property and a Value property, such as the entry of a dictionary, is printed under that name instead. A name that is empty is refused with a parameter binding error: the fields before it are printed, and none after it.

What the command receives decides how it reads it. A list, a dictionary or a custom object given as the argument is read as above. Any other single value, such as a date, a number, a string or \$null, is printed as a list of one, at position 0, unless it has a Name or Key property and a Value property, which it is printed under as above. Show-Field prints a value by a name of your own. Piped values are the elements of one list, named by position, so a piped dictionary or custom object is one element, shown at position 0 with its entries or properties under it. To list the entries of a dictionary from the pipeline, pipe its GetEnumerator() output. A custom object with a Name and a Value property is its two properties when given as the argument, and one field named by its Name when piped. Nothing is printed until the input has ended, because the column depends on the longest name; if what feeds the pipeline throws, nothing is printed at all.

A value that is itself a list, a dictionary, or an object is printed as its name alone, with its own fields one level in, lined up in a column of their own. -Depth says how many levels of those are opened; a value below that is shown as the text PowerShell makes of it. An object's properties are only opened when it is a custom object, as Select-Object returns; any other object is text. To list the properties of one, select them first with Select-Object.

## Examples

### Example 1

```powershell
Show-FieldList ([ordered]@{ Branch = 'main'; 'Remote URL' = 'origin' })
```

Prints the two fields with their values in the same column.

### Example 2

```powershell
Show-FieldList ([ordered]@{ Name = 'tool'; Paths = @('src', 'test') })
```

Prints "Name: tool", then "Paths:" with its two elements under it.

### Example 3

```powershell
'a', 'b' | Show-FieldList
```

Prints "0: a" and "1: b".

## Parameters

### -InputObject

The list, dictionary or object to print, or a single value.

- **Type:** `Object`
- **Required:** yes
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

### -Budget

The width of the name column, 1 or more, as for Show-Field. Without it the column is as wide as the longest name of a field printed with its value. It applies to the top level only.

- **Type:** `Int32`
- **Required:** no
- **Position:** named
- **Default value:** `0`

### -Depth

How many levels of lists, dictionaries, and objects inside the top one are opened, 0 or more. 0 opens none, so every value is text. A structure that contains itself stops at this depth.

- **Type:** `Int32`
- **Required:** no
- **Position:** named
- **Default value:** `3`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.Object. The elements of the list; all of them are printed together.

## Outputs

None. The lines are written to the host.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Show-Field](Show-Field)
- [Get-Indent](Get-Indent)
