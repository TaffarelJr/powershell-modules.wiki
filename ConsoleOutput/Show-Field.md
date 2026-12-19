<!-- Generated from the module when a release is published. Do not edit. -->

Prints a name and its value on one line, as "Name: value".

## Syntax

```powershell
Show-Field [-Name] <string> [-Value] <Object> [-Budget <int>] [<CommonParameters>]
```

## Description

Writes the name, a colon, and the value in gray, at the current indent. With -Budget the value starts in the same column on every line, so a run of fields lines up. A value is shown as the text PowerShell makes of it: an array is its elements separated by spaces, a hashtable is its type name, and \$null is nothing. A line break in a value is written as it is, and the lines after the first are not lined up. A line with no value has no trailing spaces.

## Examples

### Example 1

```powershell
Show-Field 'Branch' 'main'
```

Prints "Branch: main" in gray.

### Example 2

```powershell
$fields = [ordered]@{ Branch = 'main'; 'Remote URL' = 'origin' }
$fields.GetEnumerator() | Show-Field -Budget 10
```

Prints the two fields with their values in the same column.

### Example 3

```powershell
$object = [PSCustomObject]@{ Name = 'tool'; Version = '1.2' }
$object.PSObject.Properties | Show-Field -Budget 7
```

Prints the two properties of the object, "Name:    tool" and "Version: 1.2", with their values in the same column.

## Parameters

### -Name

The name to print. It cannot be empty or \$null. It is also read from a Key property, which is what the entries of a dictionary have.

- **Type:** `String`
- **Required:** yes
- **Position:** 1
- **Aliases:** `-Key`
- **Accepts pipeline input:** yes (ByPropertyName)

### -Value

The value to print. It may be \$null or empty.

- **Type:** `Object`
- **Required:** yes
- **Position:** 2
- **Accepts pipeline input:** yes (ByPropertyName)

### -Budget

The width of the name column, 1 or more. A shorter name is padded after its colon to this width. A longer name is not cut: its value starts one space after the colon. Without it, the value follows the colon after one space.

- **Type:** `Int32`
- **Required:** no
- **Position:** named
- **Default value:** `0`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.Object. Anything with a Name or Key property and a Value property, such as the entries of a dictionary or the properties of an object; each is printed in turn.

## Outputs

None. The line is written to the host.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Get-Indent](Get-Indent)
- [Show-Info](Show-Info)
