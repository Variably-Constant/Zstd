---
title: New-ZstdDictionary
weight: 3
---

Trains a Zstandard dictionary from sample files. Source: `src/lib.rs`, `NewZstdDictionary`, `Samples` and `train`. `Get-Help New-ZstdDictionary -Online` opens this page.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths and line breaks, except where this page also shows its output.

## Syntax

```powershell
Get-Command New-ZstdDictionary -Syntax
```

```text
New-ZstdDictionary [-Path] <string[]> [-DestinationPath] <string> [-MaxSize <int>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]

New-ZstdDictionary [-DestinationPath] <string> -LiteralPath <string[]> [-MaxSize <int>] [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

The two lines are the parameter sets, `Path` (the default) and `LiteralPath`. A parameter set is a group of parameters that you can use together.

## Description

Each file in `-Path` or `-LiteralPath` is one sample. You can also pipe files from `Get-ChildItem` or `Get-Item`. If a sample cannot be read, the cmdlet writes an error record for it and trains on the other samples. All samples are read into memory, because libzstd's trainer needs them in one buffer.

Before it reads any sample, the cmdlet checks `-DestinationPath` and applies `-WhatIf` or `-Confirm`. It writes an error if the destination is a folder, or if the file exists and you did not use `-Force`.

libzstd builds the dictionary from the first three quarters of the samples and tests it on the rest. It needs at least 7 samples, with 8 bytes or more in the first three quarters of them. All samples together must have fewer than 4294967295 bytes. If libzstd cannot train a dictionary, the cmdlet writes the error `ZstdDictionaryTrainingFailed` with libzstd's reason, and no file.

The dictionary has at most `-MaxSize` bytes. It is written to a temporary file in the destination's folder first. That file is renamed to the destination's name when it is complete. If you stop the command while libzstd is training, the command ends when the training is finished, and no file is written.

The dictionary is in zstd's format. It begins with the magic number of that format and an id. `-Verbose` shows the id, and every frame that is compressed with the dictionary records it. [Dictionaries](Dictionaries.md) explains the format.

## Parameters

### -Path

| | |
|---|---|
| Type | `System.String[]` |
| Parameter sets | `Path`: mandatory, position 0 |
| Pipeline input | No |
| Wildcards | Accepted. `Get-Help` shows this too. |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdInputNotFound` when there is no such file, or when no file matches the wildcards. `ZstdPathNotResolved` when PowerShell cannot resolve the path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when a file cannot be opened or read. `ZstdOutOfMemory` when there is not enough memory for the samples. |

The sample files. Each file is one sample. You can use wildcard characters to select several files. A relative path starts at the current PowerShell location. The cmdlet writes an error for each file that fails, and trains on the other files.

### -LiteralPath

| | |
|---|---|
| Type | `System.String[]` |
| Aliases | `PSPath`, `LP` |
| Parameter sets | `LiteralPath`: mandatory, named |
| Pipeline input | By property name (`PSPath`, `LP`, `LiteralPath`) |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdInputNotFound` when there is no such file. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdInputIsDirectory` for a folder. `ZstdReadFailed` when a file cannot be opened or read. `ZstdOutOfMemory` when there is not enough memory for the samples. |

The sample files. Each file is one sample. Each name is used exactly as you write it, so characters such as `*` and `?` are not wildcards here. When you pipe files from `Get-ChildItem` or `Get-Item`, PowerShell passes their `PSPath` property to this parameter.

### -DestinationPath

| | |
|---|---|
| Type | `System.String` |
| Parameter sets | All: mandatory, position 1 |
| Pipeline input | No |
| Validation | Not null or empty |
| Errors | `ParameterArgumentValidationError` from PowerShell for a null or empty value. `ZstdPathNotResolved` when PowerShell cannot resolve the value to one path. `ZstdDestinationIsDirectory` for a folder. `ZstdDestinationExists` when the file exists and you did not use `-Force`. `ZstdWriteFailed` when the file cannot be written. |

The file to write the dictionary to. It cannot be a folder. If the file exists, use `-Force` to replace it.

### -MaxSize

| | |
|---|---|
| Type | `System.Int32` |
| Parameter sets | All |
| Pipeline input | No |
| Validation | 256 to 2147483647 |
| Default | 112640, the same as the zstd command line tool's |
| Errors | `ParameterArgumentValidationError` from PowerShell for a value outside 256 to 2147483647. `ZstdDictionaryTrainingFailed` when libzstd cannot train a dictionary of this size from the samples. |

The largest size of the dictionary, in bytes.

### -Force

| | |
|---|---|
| Type | `System.Management.Automation.SwitchParameter` |
| Parameter sets | All |

Replaces the destination file if it exists.

### -PassThru

| | |
|---|---|
| Type | `System.Management.Automation.SwitchParameter` |
| Parameter sets | All |

Returns a `FileInfo` object for the dictionary file, the same object that `Get-Item` returns. Without it, the cmdlet returns nothing.

### -WhatIf, -Confirm

`-WhatIf` shows the destination and does nothing more. No sample is read, and no file is written. `-Confirm` prompts once, before any sample is read.

## Inputs

Any object with a `PSPath` property, such as the `System.IO.FileInfo` objects that `Get-ChildItem` returns. PowerShell passes the property to `-LiteralPath`.

## Outputs

`System.IO.FileInfo`, one object, when you use `-PassThru`.

These commands make samples for the examples, 300 small JSON files and ten logs of 500 lines:

```powershell
New-Item -ItemType Directory -Path .\samples, .\logs | Out-Null
foreach ($i in 1..300) {
    $role = ('reader', 'writer', 'admin')[$i % 3]
    $active = ($i % 2 -eq 0).ToString().ToLower()
    '{{"id":{0},"name":"user{0}","email":"user{0}@example.com","role":"{1}","active":{2},"quota":{3}}}' -f $i, $role, $active, ($i * 37 % 1000) |
        Set-Content -Path ".\samples\user$i.json"
}
$random = [System.Random]::new(5)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
foreach ($part in 1..10) {
    1..500 | ForEach-Object {
        '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
    } | Set-Content -Path ".\logs\part$part.log"
}
```

The `FileInfo` object has PowerShell's own properties, such as `PSPath`, so you can pipe it to other commands:

```powershell
$written = New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\members.dict -PassThru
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
PSChildName         NoteProperty   string PSChildName=members.dict
PSDrive             NoteProperty   PSDriveInfo PSDrive=C
PSIsContainer       NoteProperty   bool PSIsContainer=False
PSParentPath        NoteProperty   string PSParentPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs
PSPath              NoteProperty   string PSPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.dict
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
PSChildName       NoteProperty   string PSChildName=members.dict
PSDrive           NoteProperty   PSDriveInfo PSDrive=C
PSIsContainer     NoteProperty   bool PSIsContainer=False
PSParentPath      NoteProperty   string PSParentPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs
PSPath            NoteProperty   string PSPath=Microsoft.PowerShell.Core\FileSystem::C:\Temp\zstd-docs\members.dict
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

## Examples

These are the examples from the cmdlet's help, and two more. They use the samples made above.

Train a dictionary from every sample that matches a wildcard. Without `-PassThru`, the cmdlet returns nothing:

```powershell
New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\json.dict
Get-Item .\json.dict | Select-Object Name, Length
```

```text
Name      Length
----      ------
json.dict  21971
```

Pipe the samples from `Get-ChildItem`, replace the dictionary, and show the details with `-Verbose`:

```powershell
Get-ChildItem .\samples -Filter *.json | New-ZstdDictionary -DestinationPath .\json.dict -Force -Verbose
```

```text
VERBOSE: Performing the operation "New Dictionary" on target "Destination: C:\Temp\zstd-docs\json.dict".
VERBOSE: Training a dictionary of at most 112640 bytes from 300 samples of 30002 bytes in all.
VERBOSE: Wrote dictionary 1027205458, 21971 bytes, to 'C:\Temp\zstd-docs\json.dict'.
```

Train a dictionary of at most 64 KiB from logs:

```powershell
New-ZstdDictionary -Path .\logs\*.log -DestinationPath .\logs.dict -MaxSize 65536 -Force -PassThru | Select-Object Name, Length
```

```text
Name      Length
----      ------
logs.dict  65536
```

Preview the command with `-WhatIf`, which writes nothing:

```powershell
New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\whatif.dict -WhatIf
Test-Path .\whatif.dict
```

```text
What if: Performing the operation "New Dictionary" on target "Destination: C:\Temp\zstd-docs\whatif.dict".
False
```

If the destination is a folder, the cmdlet writes an error before it reads any sample:

```powershell
New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\samples -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
```

```text
ZstdDestinationIsDirectory,Pwrs.Modules.Zstd.NewZstdDictionaryCommand
'C:\Temp\zstd-docs\samples' is a directory, and -DestinationPath takes a file.
```

## Errors

The cmdlet can write these errors: `ZstdInputNotFound`, `ZstdInputIsDirectory`, `ZstdReadFailed`, `ZstdPathNotResolved`, `ZstdDestinationExists`, `ZstdDestinationIsDirectory`, `ZstdWriteFailed`, `ZstdDictionaryTrainingFailed` and `ZstdOutOfMemory`. The [Error Reference](Error-Reference.md) describes each of them. [How To Use A Dictionary](How-To-Use-A-Dictionary.md) shows an example of training that fails.
