---
title: Compress-Zstd
weight: 1
---

Compresses files, or bytes, with Zstandard. Source: `src/lib.rs`, `CompressZstd`. `Get-Help Compress-Zstd -Online` opens this page.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths, except where this page also shows its output.

## Syntax

```powershell
Get-Command Compress-Zstd -Syntax
```

```text
Compress-Zstd [-Path] <string[]> [[-DestinationPath] <string>] [-DictionaryPath <string>] [-Level <int>] [-Threads <int>] [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Compress-Zstd [-Path] <string[]> [[-DestinationPath] <string>] -Dictionary <byte[]> [-Level <int>] [-Threads <int>] [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Compress-Zstd [[-DestinationPath] <string>] -LiteralPath <string[]> [-DictionaryPath <string>] [-Level <int>] [-Threads <int>] [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Compress-Zstd [[-DestinationPath] <string>] -LiteralPath <string[]> -Dictionary <byte[]> [-Level <int>] [-Threads <int>] [-MaxMemory <long>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

Compress-Zstd [-InputObject <byte[]>] [-DictionaryPath <string>] [-Level <int>] [-Threads <int>] [-MaxMemory <long>] [-WhatIf] [-Confirm] [<CommonParameters>]

Compress-Zstd -Dictionary <byte[]> [-InputObject <byte[]>] [-Level <int>] [-Threads <int>] [-MaxMemory <long>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

The six lines are the parameter sets, in this order: `Path` (the default), `PathDictionary`, `LiteralPath`, `LiteralPathDictionary`, `InputObject` and `InputObjectDictionary`. A parameter set is a group of parameters that you can use together. In the sets whose name ends in `Dictionary`, `-Dictionary` is mandatory and `-DictionaryPath` is not available, so you cannot use both in one command. You also cannot use `-InputObject` with `-DestinationPath`, `-Force` or `-PassThru`.

## Description

With `-Path` or `-LiteralPath`, each file is compressed on its own, into one zstd frame. If a file cannot be compressed, the cmdlet writes an error record for it and continues with the remaining files.

Without `-DestinationPath`, the output is written to the folder of the input. Its name is the input's name with `.zst` added. When `-DestinationPath` is a folder that exists, each output is written into that folder. Any other `-DestinationPath` is the name of one output file, and only the first input of the command can be written to it.

The output is written to a temporary file in the destination's folder first. That file is renamed to the destination's name when it is complete. A command that fails or is stopped leaves no partial output, and a file that already exists at the destination does not change.

A file is mapped into memory and passed to libzstd one mebibyte at a time. If Windows cannot map the file, or its page tables do not fit `-MaxMemory`, the file is read one mebibyte at a time instead. [Streaming And Memory](Streaming-And-Memory.md) explains this.

With `-InputObject`, the cmdlet returns one `byte[]` when the pipeline ends. A single `byte[]` is compressed in one piece and is not copied. If the pipeline sends several objects, each one is passed to libzstd as it arrives, and together they become one frame. If the pipeline sends no object, the cmdlet writes no output and no error. For a `$null` object, the cmdlet writes the error `ZstdNoInput` and compresses the others. It also writes this error when you use `-Dictionary` without any input.

The output is one zstd frame (RFC 8878), which contains a checksum of the content. For a file and for a single `byte[]`, the header at the start of the frame records the size of the content. A frame made from several objects does not record it, because the length is not known when the frame starts. If the dictionary is in zstd's format, the header records its id.

With `-MaxMemory`, the cmdlet first estimates the memory it needs, from libzstd's own numbers. If the worker threads in `-Threads` do not all fit, it uses fewer of them and writes a warning. If not even one worker fits, or the calling thread does not fit, it writes the error `ZstdBudgetTooSmall`. The calling thread is the thread that the cmdlet runs on.

## Parameters

### -Path

| | |
|---|---|
| Type | `System.String[]` |
| Parameter sets | `Path`, `PathDictionary`: mandatory, position 0 |
| Pipeline input | No |
| Wildcards | Accepted. `Get-Help` shows this too. |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdInputNotFound` when there is no such file, or when no file matches the wildcards. `ZstdPathNotResolved` when PowerShell cannot resolve the path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when a file cannot be opened or read. |

The files to compress. You can use wildcard characters to select several files. A relative path starts at the current PowerShell location. The cmdlet writes one `ZstdInputNotFound` error for each value that matches no file.

### -LiteralPath

| | |
|---|---|
| Type | `System.String[]` |
| Aliases | `PSPath`, `LP` |
| Parameter sets | `LiteralPath`, `LiteralPathDictionary`: mandatory, named |
| Pipeline input | By property name (`PSPath`, `LP`, `LiteralPath`) |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdInputNotFound` when there is no such file. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when a file cannot be opened or read. |

The files to compress. Each name is used exactly as you write it, so characters such as `*` and `?` are not wildcards here. When you pipe files from `Get-ChildItem` or `Get-Item`, PowerShell passes their `PSPath` property to this parameter.

### -DestinationPath

| | |
|---|---|
| Type | `System.String` |
| Parameter sets | `Path`, `LiteralPath`, `PathDictionary`, `LiteralPathDictionary`: optional, position 1 |
| Pipeline input | No |
| Default | None. Each output is written to the folder of its input as `name.zst`. |
| Errors | `ZstdDestinationExists` when the file exists and you did not use `-Force`. `ZstdDestinationIsDirectory` when a folder has the name of the output file. `ZstdDestinationReused` for a second input to one output file. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdWriteFailed` when the file cannot be written. |

Where to write the output. If this is a folder that exists, each output is written into it as `name.zst`. Any other path is the name of one output file, which only the first input of the command can use. For a later input, the cmdlet writes the error `ZstdDestinationReused`. The value `$null` has the same effect as no `-DestinationPath`.

### -InputObject

| | |
|---|---|
| Type | `System.Byte[]` |
| Parameter sets | `InputObject`, `InputObjectDictionary`: optional, named |
| Pipeline input | By value |
| Validation | An empty `byte[]` is allowed. |
| Errors | `InputObjectNotBound` from PowerShell for an object that it cannot convert to a `byte[]`. `ZstdNoInput` for `$null`, and when you use this parameter set without `-InputObject`. `AmbiguousParameterSet` from PowerShell with `-DestinationPath`, `-Force` or `-PassThru`. |

The bytes to compress. PowerShell converts each object in the pipeline to a `byte[]`:

- When you pipe an array, PowerShell sends each byte on its own, as a `byte[]` with one element.
- A number from 0 to 255 also becomes a `byte[]` with one element.
- A `byte[]` that another command returned is passed on as it is.
- PowerShell cannot convert other objects, such as text. It writes the error `InputObjectNotBound` for each of them and does not pass them to the cmdlet.

An empty `byte[]` compresses to a frame with no content. For `$null`, the cmdlet writes the error `ZstdNoInput`.

### -DictionaryPath

| | |
|---|---|
| Type | `System.String` |
| Parameter sets | `Path`, `LiteralPath`, `InputObject`: optional, named |
| Pipeline input | No |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `AmbiguousParameterSet` from PowerShell with `-Dictionary`. `ZstdInputNotFound` when there is no such file. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when the file cannot be read. `ZstdDictionaryInvalid` when libzstd cannot read the tables of a dictionary in zstd's format. `ZstdOutOfMemory` when there is not enough memory for its bytes. |

The dictionary file. Its name is used exactly as you write it. The file can be a dictionary in zstd's format, such as `New-ZstdDictionary` writes, and each frame then records the dictionary's id. The bytes of any other file are used as raw content. The dictionary is loaded before any input is read, and libzstd checks it if it is in zstd's format. You need the same dictionary to expand the output.

### -Dictionary

| | |
|---|---|
| Type | `System.Byte[]` |
| Parameter sets | `PathDictionary`, `LiteralPathDictionary`, `InputObjectDictionary`: mandatory, named |
| Pipeline input | No |
| Errors | `AmbiguousParameterSet` from PowerShell with `-DictionaryPath`. `ZstdDictionaryInvalid` when libzstd cannot read the tables of a dictionary in zstd's format. `ZstdOutOfMemory` when there is not enough memory for its bytes. |

The dictionary as a `byte[]`. The bytes are used in the same way as the bytes of a `-DictionaryPath` file.

### -Level

| | |
|---|---|
| Type | `System.Int32` |
| Parameter sets | All |
| Pipeline input | No |
| Validation | 1 to 22 |
| Default | 3, libzstd's own default |
| Errors | `ParameterArgumentValidationError` from PowerShell for a value outside 1 to 22. |

The compression level. A higher level usually makes the output smaller, and needs more time and memory. [How To Choose A Level And Threads](How-To-Choose-A-Level-And-Threads.md) shows the sizes for one file.

### -Threads

| | |
|---|---|
| Type | `System.Int32` |
| Parameter sets | All |
| Pipeline input | No |
| Validation | 0 to 256 |
| Default | 0. The calling thread does the work. |
| Errors | `ParameterArgumentValidationError` from PowerShell for a value outside 0 to 256. |

The number of worker threads that libzstd compresses with. The output is the same for any number of workers from 1 up. The calling thread can write a different frame. An input of 512 KiB or less is always compressed on the calling thread, because libzstd does not use workers for it.

### -MaxMemory

| | |
|---|---|
| Type | `System.Int64` |
| Parameter sets | All |
| Pipeline input | No |
| Validation | 1048576 to 9223372036854775807 |
| Default | None. There is no limit, and all of the threads in `-Threads` are used. |
| Errors | `ParameterArgumentValidationError` from PowerShell for a value under 1048576. `ZstdBudgetTooSmall` when the calling thread or one worker does not fit, or when the result of compressing bytes does not fit. |

The most memory that the command may commit, in bytes. Committed memory is memory that Windows must keep in RAM or in the page file. The cmdlet makes an estimate before it starts to compress. The estimate counts:

- The memory for libzstd, from libzstd's own numbers.
- The dictionary, both the command's copy and libzstd's copy.
- The command's own buffers, and the memory that PowerShell needs while the command runs.
- The page tables of a mapped file, which need 4 KiB for each 2 MiB of the file. If they do not fit, the file is read one mebibyte at a time instead.
- For bytes, two copies of the result: the one being built and the `byte[]` that is returned. For a single `byte[]`, the largest possible size of the frame is counted. For several objects, the size is not known in advance, so the command stops with the error `ZstdBudgetTooSmall` if the frame becomes too large.

`-Verbose` shows the estimate and the number of worker threads. [Streaming And Memory](Streaming-And-Memory.md) explains the estimates and compares them with measurements.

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

`-WhatIf` lists each file with its destination and writes nothing. `-Confirm` prompts before each file. Both apply only to files. With bytes there is no prompt, and the frame is always returned.

## Inputs

- `System.Byte[]`, which PowerShell passes to `-InputObject`.
- Any object with a `PSPath` property, such as the `System.IO.FileInfo` objects that `Get-ChildItem` returns. PowerShell passes the property to `-LiteralPath`.

## Outputs

- `System.IO.FileInfo`, one for each file that was written, when you use `-PassThru`.
- `System.Byte[]`, one for the whole pipeline, when you compress bytes.

These commands make some log files for the examples:

```powershell
$random = [System.Random]::new(3)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
New-Item -ItemType Directory -Path .\logs, .\archive | Out-Null
foreach ($name in 'app', 'logs\api', 'logs\web') {
    1..5000 | ForEach-Object {
        '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
    } | Set-Content -Path ".\$name.log"
}
```

The `FileInfo` object has PowerShell's own properties, such as `PSPath`, so you can pipe it to other commands:

```powershell
$written = Compress-Zstd -Path .\logs\api.log -DestinationPath .\members.zst -PassThru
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
PSChildName         NoteProperty   string PSChildName=members.zst
PSDrive             NoteProperty   PSDriveInfo PSDrive=C
PSIsContainer       NoteProperty   bool PSIsContainer=False
PSParentPath        NoteProperty   string PSParentPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs
PSPath              NoteProperty   string PSPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.zst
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
PSChildName       NoteProperty   string PSChildName=members.zst
PSDrive           NoteProperty   PSDriveInfo PSDrive=C
PSIsContainer     NoteProperty   bool PSIsContainer=False
PSParentPath      NoteProperty   string PSParentPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs
PSPath            NoteProperty   string PSPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.zst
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

Scripts use these properties most often:

```powershell
$written | Format-List Name, Length, FullName, PSPath
```

```text
Name     : members.zst
Length   : 36801
FullName : C:\Temp\zstd-docs\members.zst
PSPath   : Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.zst
```

When you compress bytes, the output is a plain `byte[]` that contains the frame:

```powershell
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('hello'))
$packed.GetType().FullName
Get-Member -InputObject $packed -MemberType Properties | Format-Table -Wrap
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

These are the examples from the cmdlet's help, and three more. They use the log files made above.

Compress one file. The output is written to the same folder. Without `-PassThru`, the cmdlet returns nothing:

```powershell
Compress-Zstd -Path .\app.log
Get-Item .\app.log.zst | Select-Object Name, Length
```

```text
Name        Length
----        ------
app.log.zst  36729
```

Compress every file that matches a wildcard into a folder, and list the files that were written:

```powershell
Compress-Zstd -Path .\logs\*.log -DestinationPath .\archive -PassThru | Select-Object Name, Length
```

```text
Name        Length
----        ------
api.log.zst  36801
web.log.zst  36794
```

Compress files piped from `Get-ChildItem` at level 19. Each output is written to the folder of its input:

```powershell
Get-ChildItem .\logs -Filter *.log | Compress-Zstd -Level 19
Get-ChildItem .\logs -Filter *.zst | Select-Object Name, Length
```

```text
Name        Length
----        ------
api.log.zst  25096
web.log.zst  25044
```

Compress a file at level 19 with four worker threads, and replace the old output:

```powershell
Compress-Zstd -Path .\app.log -DestinationPath .\app.log.zst -Level 19 -Threads 4 -Force
Get-Item .\app.log.zst | Select-Object Name, Length
```

```text
Name        Length
----        ------
app.log.zst  25087
```

Compress bytes:

```powershell
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('hello'))
$packed.Length
```

```text
18
```

Compress with a memory limit. This command sets 8 worker threads and a limit of 96 MiB. Only 5 workers fit, so the cmdlet uses 5 and writes a warning:

```powershell
$noise = [byte[]]::new(16MB)
[System.Random]::new(5).NextBytes($noise)
[System.IO.File]::WriteAllBytes("$PWD\noise.bin", $noise)
Compress-Zstd -Path .\noise.bin -Threads 8 -MaxMemory 96MB -Verbose
```

```text
VERBOSE: Performing the operation "Compress File" on target "Item: C:\Temp\zstd-docs\noise.bin Destination: C:\Temp\zstd-docs\noise.bin.zst".
WARNING: Compressing 'C:\Temp\zstd-docs\noise.bin' with 5 worker threads instead of 8, because more do not fit -MaxMemory of 100663296 bytes. Estimated memory: 96032832 bytes.
VERBOSE: Within -MaxMemory of 100663296 bytes: level 3 with 5 worker threads. Estimated memory: 96032832 bytes.
VERBOSE: Compressed 'C:\Temp\zstd-docs\noise.bin' (16777216 bytes) to 'C:\Temp\zstd-docs\noise.bin.zst' (16777614 bytes) at level 3 with 5 worker threads.
```

Random bytes have no repeated parts, so the frame is a little larger than the file.

If the limit is too small for the calling thread, the cmdlet writes an error and no file:

```powershell
try {
    Compress-Zstd -Path .\noise.bin -DestinationPath .\small.zst -Level 19 -MaxMemory 8MB -ErrorAction Stop
} catch {
    $_.FullyQualifiedErrorId
    $_.Exception.Message
}
Test-Path .\small.zst
```

```text
ZstdBudgetTooSmall,Pwrs.Modules.Zstd.CompressZstdCommand
Cannot compress 'C:\Temp\zstd-docs\noise.bin' within -MaxMemory of 8388608 bytes: at level 19 on the calling thread it needs about 89559711 bytes.
False
```

PowerShell checks the values of the parameters before the cmdlet runs. An error from these checks has one of PowerShell's own ids:

```powershell
$refused = @(
    { Compress-Zstd -Path '' }
    { Compress-Zstd -Path $null }
    { Compress-Zstd -Path .\app.log -Level 23 }
    { Compress-Zstd -Path .\app.log -MaxMemory 1000 }
    { Compress-Zstd -InputObject ([byte[]] (1, 2, 3)) -Force }
    { Compress-Zstd -Path .\app.log -DictionaryPath .\a.dict -Dictionary ([byte[]] (1, 2, 3)) }
)
foreach ($command in $refused) {
    try { & $command } catch { $_.FullyQualifiedErrorId }
}
```

```text
ParameterArgumentValidationError,Pwrs.Modules.Zstd.CompressZstdCommand
ParameterArgumentValidationError,Pwrs.Modules.Zstd.CompressZstdCommand
ParameterArgumentValidationError,Pwrs.Modules.Zstd.CompressZstdCommand
ParameterArgumentValidationError,Pwrs.Modules.Zstd.CompressZstdCommand
AmbiguousParameterSet,Pwrs.Modules.Zstd.CompressZstdCommand
AmbiguousParameterSet,Pwrs.Modules.Zstd.CompressZstdCommand
```

## Errors

The cmdlet can write these errors: `ZstdInputNotFound`, `ZstdInputIsDirectory`, `ZstdReadFailed`, `ZstdPathNotResolved`, `ZstdDestinationExists`, `ZstdDestinationIsDirectory`, `ZstdDestinationReused`, `ZstdWriteFailed`, `ZstdDictionaryInvalid`, `ZstdCompressFailed`, `ZstdBudgetTooSmall`, `ZstdNoInput`, `ZstdInputNotBytes`, `ZstdOutOfMemory` and `ZstdThreadsInvalid`. The [Error Reference](Error-Reference.md) describes each of them. [How To Handle Errors](How-To-Handle-Errors.md) shows how a script can handle them.
