<!-- Generated from the module when a release is published. Do not edit. -->

Ends every indented region at once, putting the indent back to zero.

## Syntax

```powershell
Reset-Indent [<CommonParameters>]
```

## Description

Takes off every level Push-Indent or Invoke-Indented added and not yet taken off. A script that fails between a Push-Indent and its Pop-Indent leaves its levels behind for the rest of the session; a later run, or a catch that reports the failure, calls this to start again. Invoke-Indented puts the indent back by itself, even when its script block fails, so code that uses it does not need this. Called inside an Invoke-Indented block, it leaves that block's own Pop-Indent with nothing to pop, so the pop warns.

## Examples

### Example 1

```powershell
try {
    Push-Indent
    Invoke-Build
    Pop-Indent
}
catch {
    Reset-Indent
    throw
}
```

Takes the level off when the build succeeds. When it fails, puts the indent back to zero before the error reaches the caller, whatever levels the failed build left behind.

## Inputs

None.

## Outputs

None. The indent becomes zero; nothing is returned.

## Related links

- [ConsoleOutput](ConsoleOutput)
- [Push-Indent](Push-Indent)
- [Invoke-Indented](Invoke-Indented)
