<!-- Generated from the module when a release is published. Do not edit. -->

Runs test files that report through TaffarelJr.TestKit, each in a process of its own and several at once, shows each file's result as it ends, and returns the run.

## Syntax

```powershell
Invoke-TestRun [-Path] <string[]> [-Include <string[]>] [-Exclude <string[]>] [-ThrottleLimit <int>] [-TimeoutSeconds <int>] [<CommonParameters>]
```

## Description

Every file runs as pwsh -NoProfile -NonInteractive -File in its own folder, with its input closed, so a file that asks a question fails instead of waiting. A file still running at the time limit is stopped together with the processes it started.

A folder may hold TestSettings.psd1, a data file, so nothing in it runs, with these optional settings:

```
TimeoutSeconds  how long the folder's files may run, unless
                -TimeoutSeconds is given.
Timeouts        a table of file names and the seconds each may run, which
                wins over the other two.
Collections     a table of names and lists of files. The files of a
                collection run one after another, in the order listed,
                while other files run beside them.
Exclusive       files that run alone, after every other file has ended.
                A collection that lists one runs alone as a whole.
```

A file is named by its path under the folder and ends in .Tests.ps1. An unknown setting, a value of the wrong kind, a file that does not exist, and a file listed twice are all named in one error, before any file starts. Of the files that can start together, the largest start first, so that a long file does not start last.

A file's result is read from what TestKit prints: its closing line of counts, the lines that mark a skip or an empty file, and its exit code. The verdict is one of:

```
Passed      every case passed.
Skipped     the file skipped itself, with a reason.
Failed      a case failed.
Errored     the file ended without its counts, ran no assertion and
            did not say why, or exited with a code that is not its
            number of failed cases, at most 255.
TimedOut    the file was stopped at the time limit.
NotStarted  the file could not be run at all.
```

Each file is shown as it ends, in the order they end. A file that did not pass is shown with everything it printed except its passing cases. At the end the files that did not pass are listed again, then the counts of files and of cases, kept with TaffarelJr.Tally, and the time.

The console's output encoding is held at UTF-8 for the run and put back afterwards, so the markers show whatever code page the console had. The run does not exit the process: the result carries ExitCode, for a script to exit with.

## Examples

### Example 1

```powershell
$run = Invoke-TestRun -Path ./test/TaffarelJr.Tally
exit $run.ExitCode
```

Runs every test file under the folder, side by side, and exits with the number of files that did not pass.

### Example 2

```powershell
Invoke-TestRun -Path ./test -Exclude '*.Live' -ThrottleLimit 1
```

Runs the files one after another, leaving out those whose names end in .Live.

## Parameters

### -Path

Test files, and folders to search for \*.Tests.ps1, hidden files included. A path is taken literally, never as a wildcard, and a relative one from the current location. A file named here always runs.

- **Type:** `String[]`
- **Required:** yes
- **Position:** 1

### -Include

Wildcard patterns over the names of the files a folder holds, without .Tests.ps1. With none, every file is included.

- **Type:** `String[]`
- **Required:** no
- **Position:** named
- **Default value:** `@()`

### -Exclude

Wildcard patterns over the names of the files a folder holds, without .Tests.ps1. A file that matches any of them is left out.

- **Type:** `String[]`
- **Required:** no
- **Position:** named
- **Default value:** `@()`

### -ThrottleLimit

How many files run at the same time. The default is the number of processors. With 1 the files run one after another.

- **Type:** `Int32`
- **Required:** no
- **Position:** named
- **Default value:** `[Environment]::ProcessorCount`

### -TimeoutSeconds

How long a file may run before it is stopped, from 1 to 86400. The default is 300. A value given here wins over a folder's TimeoutSeconds setting, and a file's own entry in Timeouts wins over both.

- **Type:** `Int32`
- **Required:** no
- **Position:** named
- **Default value:** `300`

This command supports the [common parameters](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## Inputs

None.

## Outputs

System.Management.Automation.PSCustomObject. Succeeded (bool), ExitCode (int: the number of files that did not pass, at most 255), Duration (timespan), Verdicts (the number of files with each verdict), CasesPassed and CasesFailed (long), and Files: a result for each file, in order of path, with Name, Path, Verdict, Reason, Passed and Failed (the cases), ExitCode, Seconds, Output and ErrorOutput.

## Related links

- [TestRunner](TestRunner)
