---
title: Expand-Zstd
weight: 2
---

Expands Zstandard-compressed data from files, or bytes. Source: `src/lib.rs`, `ExpandZstd` and `Expansion`. `Get-Help Expand-Zstd -Online` opens this page.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths and line breaks, except where this page also shows its output.

## Syntax

```powershell
Get-Command Expand-Zstd -Syntax
```

```text
Expand-Zstd [-Path] <string[]> [[-DestinationPath] <string>] [-DictionaryPath <string>] [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Expand-Zstd [-Path] <string[]> [[-DestinationPath] <string>] -Dictionary <byte[]> [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Expand-Zstd [[-DestinationPath] <string>] -LiteralPath <string[]> [-DictionaryPath <string>] [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Expand-Zstd [[-DestinationPath] <string>] -LiteralPath <string[]> -Dictionary <byte[]> [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Expand-Zstd [-InputObject <byte[]>] [-DictionaryPath <string>] [-MaxMemory <long>] [-WhatIf] [-Confirm] [<CommonParameters>]

Expand-Zstd -Dictionary <byte[]> [-InputObject <byte[]>] [-MaxMemory <long>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

The six lines are the parameter sets, in this order: `Path` (the default), `PathDictionary`, `LiteralPath`, `LiteralPathDictionary`, `InputObject` and `InputObjectDictionary`. [Compress-Zstd](Compress-Zstd.md) has the same sets, and its page explains them.

## Description

With `-Path` or `-LiteralPath`, each file is expanded on its own. If a file cannot be expanded, the cmdlet writes an error record for it and continues with the remaining files.

Without `-DestinationPath`, the output is written to the folder of the input. Its name is the input's name without `.zst`. If the input's name does not end in `.zst`, you must use `-DestinationPath`. When `-DestinationPath` is a folder that exists, each output is written into that folder. Any other `-DestinationPath` is the name of one output file, and only the first input of the command can be written to it.

The output is written to a temporary file in the destination's folder first. That file is renamed to the destination's name when every frame in the input has been expanded and its checksum matches. A command that fails or is stopped leaves no partial output, and a file that already exists at the destination does not change.

A file is expanded one mebibyte at a time. libzstd keeps the most recent part of the output in memory. That part is called the window, and the header at the start of each frame gives its size. Without `-MaxMemory`, the largest window is 128 MiB, which is libzstd's own limit. With `-MaxMemory`, it is the largest window that fits. If a window is too large, the cmdlet writes the file in place. It makes a temporary file of the final length, maps both files into memory, and libzstd then needs no extra memory for the window. This is possible when every frame records the size of its content, when Windows can map both files, and when the page tables of both files fit `-MaxMemory`. Otherwise the cmdlet writes the error `ZstdWindowTooLarge`. [Streaming And Memory](Streaming-And-Memory.md) explains this.

With `-InputObject`, the cmdlet returns one `byte[]` when the pipeline ends. If every frame in the first `byte[]` records the size of its content, libzstd expands it straight into the `byte[]` that is returned. No memory is then needed for the window. The frames that `Compress-Zstd` makes from a file or from a single `byte[]` record that size. All other bytes are passed to libzstd as they arrive. The first `byte[]` is also passed on that way when libzstd cannot add up the sizes, for example because the data ends inside a frame, or when PowerShell cannot make an array of that length. A verbose message then gives the reason.

If the pipeline sends no object, the cmdlet writes no output and no error. For a `$null` object, the cmdlet writes the error `ZstdNoInput` and expands the others. It also writes this error when you use `-Dictionary` without any input.

The input can contain several frames, which are expanded in order into one output. The cmdlet writes the error `ZstdInvalidData` and no output in these cases:

- The input is empty.
- The input ends inside a frame.
- The bytes after a frame do not begin another frame.
- A checksum does not match.
- A frame records a content size that is not the size of its content.
- The data is in a format from before zstd 1.0.

If a frame records the id of a dictionary, you must give that dictionary. Otherwise the cmdlet writes the error `ZstdDictionaryMismatch`. The message gives the id that the frame needs, and the dictionary that was given.

## Parameters

### -Path

| | |
|---|---|
| Type | `System.String[]` |
| Parameter sets | `Path`, `PathDictionary`: mandatory, position 0 |
| Pipeline input | No |
| Wildcards | Accepted. `Get-Help` shows this too. |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdInputNotFound` when there is no such file, or when no file matches the wildcards. `ZstdPathNotResolved` when PowerShell cannot resolve the path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when a file cannot be opened or read. `ZstdNoDestination` when the name of a file does not end in `.zst` and you did not use `-DestinationPath`. |

The files to expand. You can use wildcard characters to select several files. A relative path starts at the current PowerShell location. The cmdlet writes one `ZstdInputNotFound` error for each value that matches no file.

### -LiteralPath

| | |
|---|---|
| Type | `System.String[]` |
| Aliases | `PSPath`, `LP` |
| Parameter sets | `LiteralPath`, `LiteralPathDictionary`: mandatory, named |
| Pipeline input | By property name (`PSPath`, `LP`, `LiteralPath`) |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdInputNotFound` when there is no such file. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when a file cannot be opened or read. `ZstdNoDestination` when the name of a file does not end in `.zst` and you did not use `-DestinationPath`. |

The files to expand. Each name is used exactly as you write it, so characters such as `*` and `?` are not wildcards here. When you pipe files from `Get-ChildItem` or `Get-Item`, PowerShell passes their `PSPath` property to this parameter.

### -DestinationPath

| | |
|---|---|
| Type | `System.String` |
| Parameter sets | `Path`, `LiteralPath`, `PathDictionary`, `LiteralPathDictionary`: optional, position 1 |
| Pipeline input | No |
| Default | None. Each output is written to the folder of its input, under the input's name without `.zst`. |
| Errors | `ZstdDestinationExists` when the file exists and you did not use `-Force`. `ZstdDestinationIsDirectory` when a folder has the name of the output file. `ZstdDestinationReused` for a second input to one output file. `ZstdNoDestination` for a folder when the name of an input does not end in `.zst`. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdWriteFailed` when the file cannot be written. |

Where to write the output. If this is a folder that exists, each output is written into it under the input's name without `.zst`. Any other path is the name of one output file, which only the first input of the command can use. For a later input, the cmdlet writes the error `ZstdDestinationReused`. The value `$null` has the same effect as no `-DestinationPath`.

### -InputObject

| | |
|---|---|
| Type | `System.Byte[]` |
| Parameter sets | `InputObject`, `InputObjectDictionary`: optional, named |
| Pipeline input | By value |
| Validation | An empty `byte[]` is allowed. |
| Errors | `InputObjectNotBound` from PowerShell for an object that it cannot convert to a `byte[]`. `ZstdNoInput` for `$null`, and when you use this parameter set without `-InputObject`. `ZstdInvalidData` for data that is not complete zstd frames. `AmbiguousParameterSet` from PowerShell with `-DestinationPath`, `-Force` or `-PassThru`. |

The zstd data to expand. PowerShell converts each object in the pipeline to a `byte[]`, as it does for [Compress-Zstd](Compress-Zstd.md#-inputobject). Input without any bytes contains no frame, so the cmdlet writes the error `ZstdInvalidData` for it. For `$null`, it writes the error `ZstdNoInput`.

### -DictionaryPath

| | |
|---|---|
| Type | `System.String` |
| Parameter sets | `Path`, `LiteralPath`, `InputObject`: optional, named |
| Pipeline input | No |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `AmbiguousParameterSet` from PowerShell with `-Dictionary`. `ZstdInputNotFound` when there is no such file. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when the file cannot be read. `ZstdDictionaryInvalid` when libzstd cannot read the tables of a dictionary in zstd's format. `ZstdOutOfMemory` when there is not enough memory for its bytes. `ZstdDictionaryMismatch` when a frame records the id of a different dictionary. |

The file of the dictionary that the data was compressed with. Its name is used exactly as you write it. The dictionary is loaded before any input is read, and libzstd checks it if it is in zstd's format.

### -Dictionary

| | |
|---|---|
| Type | `System.Byte[]` |
| Parameter sets | `PathDictionary`, `LiteralPathDictionary`, `InputObjectDictionary`: mandatory, named |
| Pipeline input | No |
| Errors | `AmbiguousParameterSet` from PowerShell with `-DictionaryPath`. `ZstdDictionaryInvalid` when libzstd cannot read the tables of a dictionary in zstd's format. `ZstdOutOfMemory` when there is not enough memory for its bytes. `ZstdDictionaryMismatch` when a frame records the id of a different dictionary. |

The dictionary that the data was compressed with, as a `byte[]`. The bytes are used in the same way as the bytes of a `-DictionaryPath` file.

### -MaxMemory

| | |
|---|---|
| Type | `System.Int64` |
| Parameter sets | All |
| Pipeline input | No |
| Validation | 1048576 to 9223372036854775807 |
| Default | None. There is no limit on the memory. For a frame that is expanded one mebibyte at a time, the largest window is 128 MiB, libzstd's own limit. |
| Errors | `ParameterArgumentValidationError` from PowerShell for a value under 1048576. `ZstdWindowTooLarge` when the window of a frame does not fit. `ZstdBudgetTooSmall` when the dictionary does not fit, or when the result of expanding bytes does not fit. |

The most memory that the command may commit, in bytes. Committed memory is memory that Windows must keep in RAM or in the page file. The cmdlet counts:

- The window of a frame, from libzstd's own estimate for the frame's header.
- The dictionary, both the command's copy and libzstd's copy.
- The command's own buffers, and the memory that PowerShell needs while the command runs.
- The page tables of a mapped file, which need 4 KiB for each 2 MiB of the file.
- For bytes, the result. It counts once when libzstd expands the data straight into the `byte[]` that is returned. No window is needed then. Otherwise two copies count: the one being built and the `byte[]` that is returned.

The cmdlet checks the memory before libzstd expands anything:

- If the dictionary does not fit, it writes the error `ZstdBudgetTooSmall`.
- If the window of a frame in a file does not fit, it writes the file in place when that is possible, and otherwise writes the error `ZstdWindowTooLarge`.
- If the window of a frame in bytes does not fit, it writes the error `ZstdWindowTooLarge`.
- If a frame in bytes records a content size that does not fit, it writes the error `ZstdBudgetTooSmall`. If the size is not recorded, the command stops with the same error when the result becomes too large.

### -Force

| | |
|---|---|
| Type | `System.Management.Automation.SwitchParameter` |
| Parameter sets | `Path`, `LiteralPath`, `PathDictionary`, `LiteralPathDictionary` |
| Errors | `AmbiguousParameterSet` from PowerShell with `-InputObject`. |

Replaces the destination file if it exists. Without `-Force`, the cmdlet writes the error `ZstdDestinationExists` for a file that exists.

### -PassThru

| | |
|---|---|
| Type | `System.Management.Automation.SwitchParameter` |
| Parameter sets | `Path`, `LiteralPath`, `PathDictionary`, `LiteralPathDictionary` |
| Errors | `AmbiguousParameterSet` from PowerShell with `-InputObject`. |

Returns a `FileInfo` object for each file that was written, the same object that `Get-Item` returns.

### -WhatIf, -Confirm

`-WhatIf` lists each file with its destination and writes nothing. `-Confirm` prompts before each file. Both apply only to files. With bytes there is no prompt, and the result is always returned.

## Inputs

- `System.Byte[]`, which PowerShell passes to `-InputObject`.
- Any object with a `PSPath` property, such as the `System.IO.FileInfo` objects that `Get-ChildItem` returns. PowerShell passes the property to `-LiteralPath`.

## Outputs

- `System.IO.FileInfo`, one for each file that was written, when you use `-PassThru`.
- `System.Byte[]`, one for the whole pipeline, when you expand bytes.

These commands make some compressed files, and a few compressed bytes, for the examples:

```powershell
$random = [System.Random]::new(3)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
New-Item -ItemType Directory -Path .\logs, .\archive | Out-Null
foreach ($name in 'app', 'logs\api', 'logs\web') {
    1..5000 | ForEach-Object {
        '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
    } | Set-Content -Path ".\$name.log"
}
Compress-Zstd -Path .\app.log
Compress-Zstd -Path .\logs\*.log -DestinationPath .\archive
Remove-Item .\app.log
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('hello'))
```

The `FileInfo` object has PowerShell's own properties, such as `PSPath`, so you can pipe it to other commands:

```powershell
$written = Expand-Zstd -Path .\archive\api.log.zst -DestinationPath .\members.log -PassThru
$written.GetType().FullName
$written | Get-Member -MemberType Properties | Format-Table -Wrap
```

```text
System.IO.FileInfo

   TypeName: System.IO.FileInfo

Name                MemberType     Definition
----                ----------     ----------
Target              AliasProperty  Target = LinkTarget
LinkType            CodeProperty   System.String LinkType{get=GetLinkType;}
Mode                CodeProperty   System.String Mode{get=Mode;}
ModeWithoutHardLink CodeProperty   System.String ModeWithoutHardLink{get=ModeWithoutHardLink;}
ResolvedTarget      CodeProperty   System.String ResolvedTarget{get=ResolvedTarget;}
PSChildName         NoteProperty   string PSChildName=members.log
PSDrive             NoteProperty   PSDriveInfo PSDrive=C
PSIsContainer       NoteProperty   bool PSIsContainer=False
PSParentPath        NoteProperty   string PSParentPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs
PSPath              NoteProperty   string PSPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.log
PSProvider          NoteProperty   ProviderInfo PSProvider=Microsoft.PowerShell.Core\FileSystem
Attributes          Property       System.IO.FileAttributes Attributes {get;set;}
CreationTime        Property       datetime CreationTime {get;set;}
CreationTimeUtc     Property       datetime CreationTimeUtc {get;set;}
Directory           Property       System.IO.DirectoryInfo Directory {get;}
DirectoryName       Property       string DirectoryName {get;}
Exists              Property       bool Exists {get;}
Extension           Property       string Extension {get;}
FullName            Property       string FullName {get;}
IsReadOnly          Property       bool IsReadOnly {get;set;}
LastAccessTime      Property       datetime LastAccessTime {get;set;}
LastAccessTimeUtc   Property       datetime LastAccessTimeUtc {get;set;}
LastWriteTime       Property       datetime LastWriteTime {get;set;}
LastWriteTimeUtc    Property       datetime LastWriteTimeUtc {get;set;}
Length              Property       long Length {get;}
LinkTarget          Property       string LinkTarget {get;}
Name                Property       string Name {get;}
UnixFileMode        Property       System.IO.UnixFileMode UnixFileMode {get;set;}
BaseName            ScriptProperty System.Object BaseName {get=if ($this.Extension.Length -gt 0){$this.Name.Remove($this.Name.Length - $this.Extension.Length)}else{$this.Name};}
VersionInfo         ScriptProperty System.Object VersionInfo {get=[System.Diagnostics.FileVersionInfo]::GetVersionInfo($this.FullName);}
```

This is the output in Windows PowerShell 5.1:

```text
System.IO.FileInfo

   TypeName: System.IO.FileInfo

Name              MemberType     Definition
----              ----------     ----------
LinkType          CodeProperty   System.String LinkType{get=GetLinkType;}
Mode              CodeProperty   System.String Mode{get=Mode;}
Target            CodeProperty   System.Collections.Generic.IEnumerable`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]] Target{get=GetTarget;}
PSChildName       NoteProperty   string PSChildName=members.log
PSDrive           NoteProperty   PSDriveInfo PSDrive=C
PSIsContainer     NoteProperty   bool PSIsContainer=False
PSParentPath      NoteProperty   string PSParentPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs
PSPath            NoteProperty   string PSPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.log
PSProvider        NoteProperty   ProviderInfo PSProvider=Microsoft.PowerShell.Core\FileSystem
Attributes        Property       System.IO.FileAttributes Attributes {get;set;}
CreationTime      Property       datetime CreationTime {get;set;}
CreationTimeUtc   Property       datetime CreationTimeUtc {get;set;}
Directory         Property       System.IO.DirectoryInfo Directory {get;}
DirectoryName     Property       string DirectoryName {get;}
Exists            Property       bool Exists {get;}
Extension         Property       string Extension {get;}
FullName          Property       string FullName {get;}
IsReadOnly        Property       bool IsReadOnly {get;set;}
LastAccessTime    Property       datetime LastAccessTime {get;set;}
LastAccessTimeUtc Property       datetime LastAccessTimeUtc {get;set;}
LastWriteTime     Property       datetime LastWriteTime {get;set;}
LastWriteTimeUtc  Property       datetime LastWriteTimeUtc {get;set;}
Length            Property       long Length {get;}
Name              Property       string Name {get;}
BaseName          ScriptProperty System.Object BaseName {get=if ($this.Extension.Length -gt 0){$this.Name.Remove($this.Name.Length - $this.Extension.Length)}else{$this.Name};}
VersionInfo       ScriptProperty System.Object VersionInfo {get=[System.Diagnostics.FileVersionInfo]::GetVersionInfo($this.FullName);}
```

When you expand bytes, the output is a plain `byte[]`:

```powershell
$bytes = Expand-Zstd -InputObject $packed
$bytes.GetType().FullName
Get-Member -InputObject $bytes -MemberType Properties | Format-Table -Wrap
```

```text
System.Byte[]

   TypeName: System.Byte[]

Name           MemberType Definition
----           ---------- ----------
Count          Property   int Count {get;}
IsFixedSize    Property   bool IsFixedSize {get;}
IsReadOnly     Property   bool IsReadOnly {get;}
IsSynchronized Property   bool IsSynchronized {get;}
Length         Property   int Length {get;}
LongLength     Property   long LongLength {get;}
Rank           Property   int Rank {get;}
SyncRoot       Property   System.Object SyncRoot {get;}
```

This is the output in Windows PowerShell 5.1:

```text
System.Byte[]

   TypeName: System.Byte[]

Name           MemberType    Definition
----           ----------    ----------
Count          AliasProperty Count = Length
IsFixedSize    Property      bool IsFixedSize {get;}
IsReadOnly     Property      bool IsReadOnly {get;}
IsSynchronized Property      bool IsSynchronized {get;}
Length         Property      int Length {get;}
LongLength     Property      long LongLength {get;}
Rank           Property      int Rank {get;}
SyncRoot       Property      System.Object SyncRoot {get;}
```

## Examples

These are the examples from the cmdlet's help, and three more. They use the files made above.

Expand one file. The output is written to the same folder. Without `-PassThru`, the cmdlet returns nothing:

```powershell
Expand-Zstd -Path .\app.log.zst
Get-Item .\app.log | Select-Object Name, Length
```

```text
Name    Length
----    ------
app.log 173504
```

Expand every file that matches a wildcard into a folder, and list the files that were written:

```powershell
New-Item -ItemType Directory -Path .\restored | Out-Null
Expand-Zstd -Path .\archive\*.zst -DestinationPath .\restored -PassThru | Select-Object Name, Length
```

```text
Name    Length
----    ------
api.log 173591
web.log 173278
```

Expand files piped from `Get-ChildItem` into a folder:

```powershell
New-Item -ItemType Directory -Path .\restored-again | Out-Null
Get-ChildItem .\archive -Filter *.zst | Expand-Zstd -DestinationPath .\restored-again
Get-ChildItem .\restored-again | Select-Object Name, Length
```

```text
Name    Length
----    ------
api.log 173591
web.log 173278
```

Expand bytes:

```powershell
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packed))
```

```text
hello
```

Preview a command with `-WhatIf`, which writes nothing:

```powershell
Expand-Zstd -Path .\archive\web.log.zst -DestinationPath .\whatif.log -WhatIf
Test-Path .\whatif.log
```

```text
What if: Performing the operation "Expand File" on target "Item: C:\Temp\zstd-docs\archive\web.log.zst Destination: C:\Temp\zstd-docs\whatif.log".
False
```

Show the sizes with `-Verbose`:

```powershell
Expand-Zstd -Path .\archive\web.log.zst -DestinationPath .\web.log -Verbose
```

```text
VERBOSE: Performing the operation "Expand File" on target "Item: C:\Temp\zstd-docs\archive\web.log.zst Destination: C:\Temp\zstd-docs\web.log".
VERBOSE: Expanded 'C:\Temp\zstd-docs\archive\web.log.zst' (36794 bytes) to 'C:\Temp\zstd-docs\web.log' (173278 bytes).
```

Expand bytes with a memory limit. This frame records the size of its content, so libzstd expands it straight into the `byte[]` that is returned, and the result counts once. The limit of the first command is too small, and the limit of the second is large enough:

```powershell
$log = [System.IO.File]::ReadAllBytes("$PWD\app.log")
$frame = Compress-Zstd -InputObject $log -Level 19
try {
    Expand-Zstd -InputObject $frame -MaxMemory 4MB -ErrorAction Stop
} catch {
    $_.FullyQualifiedErrorId
    $_.Exception.Message
}
(Expand-Zstd -InputObject $frame -MaxMemory 16MB).Length
```

```text
ZstdBudgetTooSmall,Pwrs.Modules.Zstd.ExpandZstdCommand
Cannot expand the input within -MaxMemory of 4194304 bytes: it needs about 4594848 bytes, 173504 of them for its result.
173504
```

A frame made from several objects does not record the size of its content. Such a frame is expanded one mebibyte at a time, and its window and two copies of the result count.

## Errors

The cmdlet can write these errors: `ZstdInputNotFound`, `ZstdInputIsDirectory`, `ZstdReadFailed`, `ZstdPathNotResolved`, `ZstdDestinationExists`, `ZstdDestinationIsDirectory`, `ZstdDestinationReused`, `ZstdNoDestination`, `ZstdWriteFailed`, `ZstdInvalidData`, `ZstdDictionaryMismatch`, `ZstdDictionaryInvalid`, `ZstdWindowTooLarge`, `ZstdBudgetTooSmall`, `ZstdNoInput`, `ZstdInputNotBytes` and `ZstdOutOfMemory`. The [Error Reference](Error-Reference.md) describes each of them. [How To Expand Files](How-To-Expand-Files.md) shows the errors for damaged, incomplete and empty data.
