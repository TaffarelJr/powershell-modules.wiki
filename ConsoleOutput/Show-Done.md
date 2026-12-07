<!-- Generated from the module when a release is published. Do not edit. -->

`Show-Done` is a command in the [TaffarelJr.ConsoleOutput](ConsoleOutput) module.

Ends the line Show-Doing left open, with how it went.

## Syntax

```powershell
Show-Done [[-Text] <string>] [<CommonParameters>]
Show-Done [[-Text] <string>] [-Skip] [<CommonParameters>]
Show-Done [[-Text] <string>] [-Warn] [<CommonParameters>]
```

## Description

Writes the outcome at the end of the open line: green by default, dark gray with -Skip, and yellow with -Warn.

With no line open, the outcome is written on a line of its own instead, as Show-Success, Show-Skip or Show-Warning writes it, so a caller does not have to track whether one is open. One Show-Doing has one outcome: of several piped values, only the first ends the open line, and each later one is written on a line of its own.

## Examples

### Example 1

```powershell
Show-Doing 'Installing'
Show-Done 'installed 3 packages'
```

Ends the open line with its own outcome instead of "done".

### Example 2

```powershell
Show-Doing 'Creating the folder'
Show-Done -Warn 'would create'
```

Ends the open line in yellow, for an outcome that is neither done nor already done.

## Parameters

### -Text

The outcome's wording, in place of the default: "done", "already done" with -Skip, or "warning" with -Warn. Blank or missing keeps the default.

- **Type:** `String`
- **Required:** no
- **Position:** 1
- **Accepts pipeline input:** yes (ByValue)

### -Skip

Marks the outcome as unchanged rather than done, the distinction Show-Skip makes on its own line. Cannot be combined with -Warn.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

### -Warn

Marks the outcome as neither a success nor a failure, such as "would create", the distinction Show-Warning makes on its own line. Cannot be combined with -Skip.

- **Type:** `SwitchParameter`
- **Required:** no
- **Position:** named

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

System.String. The outcome's wording; each one is written in turn.

## Outputs

None. The outcome is written to the host.

## Related links

- [https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md](https://github.com/TaffarelJr/powershell-modules/blob/main/src/TaffarelJr.ConsoleOutput/README.md)
- [Invoke-Doing](Invoke-Doing)
- [Show-Doing](Show-Doing)
