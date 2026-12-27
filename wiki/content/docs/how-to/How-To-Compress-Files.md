---
title: How To Compress Files
weight: 1
---

This page shows how to compress files with `Compress-Zstd`: how to choose the files, where the output is written, and what happens when the output file already exists. Source: `src/lib.rs`, `CompressZstd` and the path helpers `named_files`, `destination` and `check_destination`.

Each file is compressed on its own, into one zstd frame. A frame is one complete piece of zstd data. The cmdlet writes the output to a temporary file in the destination's folder. When the output is complete, it renames that file to the destination's name. If a file cannot be compressed, the cmdlet writes an error record for it and continues with the remaining files. [Streaming And Memory](Streaming-And-Memory.md) describes how a file is read and how much memory that uses.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths and line breaks.

## Some files to compress

These commands make three log files of 7000 lines each:

```powershell
$random = [System.Random]::new(7)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
New-Item -ItemType Directory -Path .\logs | Out-Null
foreach ($name in 'api', 'web', 'worker') {
    1..7000 | ForEach-Object {
        '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
    } | Set-Content -Path ".\logs\$name.log"
}
Get-ChildItem .\logs | Select-Object Name, Length
```

```text
Name       Length
----       ------
api.log    242415
web.log    242542
worker.log 242567
```

## One file, written to the same folder

Without `-DestinationPath`, the output is written to the same folder as the input. Its name is the input's name with `.zst` added:

```powershell
Compress-Zstd -Path .\logs\api.log -PassThru | Select-Object Name, Length
```

```text
Name        Length
----        ------
api.log.zst  50893
```

## Every file a wildcard matches, into a folder

`-Path` accepts wildcards, and it accepts more than one path. When `-DestinationPath` is a folder that exists, each output is written into that folder under its default name:

```powershell
New-Item -ItemType Directory -Path .\archive | Out-Null
Compress-Zstd -Path .\logs\*.log -DestinationPath .\archive -PassThru | Select-Object Name, Length
```

```text
Name           Length
----           ------
api.log.zst     50893
web.log.zst     50815
worker.log.zst  50813
```

Create the folder first, as this example does. If the folder does not exist, the cmdlet uses the path as the name of one output file.

## Files piped from Get-ChildItem

You can pipe files from `Get-ChildItem` or `Get-Item`. PowerShell passes the `PSPath` property of each file to `-LiteralPath`. This example compresses the same files at level 19 and replaces the output of the example above:

```powershell
Get-ChildItem .\logs -Filter *.log | Compress-Zstd -DestinationPath .\archive -Level 19 -Force -PassThru | Select-Object Name, Length
```

```text
Name           Length
----           ------
api.log.zst     34479
web.log.zst     34392
worker.log.zst  34418
```

## A name with wildcard characters in it

In `-Path`, the characters `[`, `]`, `*` and `?` are wildcards. `-LiteralPath` uses the name exactly as you write it:

```powershell
New-Item -ItemType Directory -Path .\odd | Out-Null
Copy-Item .\logs\web.log '.\odd\web[1].log'
Compress-Zstd -LiteralPath '.\odd\web[1].log' -PassThru | Select-Object Name, Length
```

```text
Name           Length
----           ------
web[1].log.zst  50815
```

In `-Path`, `[1]` matches the single character `1`. The pattern therefore matches `web1.log`, and there is no file of that name:

```powershell
Compress-Zstd -Path '.\odd\web[1].log' -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
```

```text
ZstdInputNotFound,Pwrs.Modules.Zstd.CompressZstdCommand
Cannot find '.\odd\web[1].log'.
```

## One file as the destination

When `-DestinationPath` is not a folder that exists, it is the name of the output file:

```powershell
Compress-Zstd -Path .\logs\web.log -DestinationPath .\web-backup.zst -PassThru | Select-Object Name, Length
```

```text
Name           Length
----           ------
web-backup.zst  50815
```

Only the first input of a command can be written to that file. For a second input, the cmdlet writes an error record and does not change the file:

```powershell
Compress-Zstd -Path .\logs\web.log, .\logs\worker.log -DestinationPath .\both.zst -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
(Get-Item .\both.zst).Length -eq (Get-Item .\web-backup.zst).Length
```

```text
ZstdDestinationReused,Pwrs.Modules.Zstd.CompressZstdCommand
No output was written for 'C:\Temp\zstd-docs\logs\worker.log': -DestinationPath 'C:\Temp\zstd-docs\both.zst' is one file, and an earlier input of this command already uses it.
True
```

`both.zst` contains only `web.log`. It is the same size as `web-backup.zst`, which was made from the same file.

## Replacing a file that exists

The cmdlet does not replace a file that exists. It writes an error record instead:

```powershell
Compress-Zstd -Path .\logs\api.log -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
```

```text
ZstdDestinationExists,Pwrs.Modules.Zstd.CompressZstdCommand
'C:\Temp\zstd-docs\logs\api.log.zst' already exists. Use -Force to replace it.
```

With `-Force`, the cmdlet replaces the file:

```powershell
Compress-Zstd -Path .\logs\api.log -Level 9 -Force -PassThru | Select-Object Name, Length
```

```text
Name        Length
----        ------
api.log.zst  43256
```

The new output is written to a temporary file first here too. The old file stays as it is until the new one is complete.

## -WhatIf and -Confirm

`-WhatIf` lists each file with its destination and writes nothing. `-Confirm` prompts before each file:

```powershell
Compress-Zstd -Path .\logs\worker.log -DestinationPath .\preview.zst -WhatIf
Test-Path .\preview.zst
```

```text
What if: Performing the operation "Compress File" on target "Item: C:\Temp\zstd-docs\logs\worker.log Destination: C:\Temp\zstd-docs\preview.zst".
False
```

## Seeing the sizes

`-Verbose` shows the size of each file before and after, the level, and the number of worker threads:

```powershell
Compress-Zstd -Path .\logs\worker.log -DestinationPath .\worker-19.zst -Level 19 -Verbose
```

```text
VERBOSE: Performing the operation "Compress File" on target "Item: C:\Temp\zstd-docs\logs\worker.log Destination: C:\Temp\zstd-docs\worker-19.zst".
VERBOSE: Compressed 'C:\Temp\zstd-docs\logs\worker.log' (242567 bytes) to 'C:\Temp\zstd-docs\worker-19.zst' (34418 bytes) at level 19 with 0 worker threads.
```

[How To Choose A Level And Threads](How-To-Choose-A-Level-And-Threads.md) explains levels and worker threads. The [Compress-Zstd reference](Compress-Zstd.md) describes every parameter.
