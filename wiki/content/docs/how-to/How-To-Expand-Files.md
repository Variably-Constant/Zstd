---
title: How To Expand Files
weight: 2
---

This page shows how to expand files with `Expand-Zstd`: where the output is written, how a file with several frames is expanded, and what happens when the data is damaged or incomplete. Source: `src/lib.rs`, `ExpandZstd`, `Expansion` and the path helpers `named_files`, `default_name` and `destination`.

Each file is expanded on its own. zstd data consists of frames, and a frame is one complete piece of it. The cmdlet writes the output to a temporary file in the destination's folder. When every frame in the input has been expanded without an error, it renames that file to the destination's name. If a file cannot be expanded, the cmdlet removes the temporary file, writes an error record, and continues with the remaining files.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths.

## Some files to expand

These commands make three log files and compress them into a folder:

```powershell
$random = [System.Random]::new(7)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
New-Item -ItemType Directory -Path .\logs, .\archive | Out-Null
foreach ($name in 'api', 'web', 'worker') {
    1..7000 | ForEach-Object {
        '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
    } | Set-Content -Path ".\logs\$name.log"
}
Compress-Zstd -Path .\logs\*.log -DestinationPath .\archive
Get-ChildItem .\archive | Select-Object Name, Length
```

```text
Name           Length
----           ------
api.log.zst     50893
web.log.zst     50815
worker.log.zst  50813
```

## One file, written to the same folder

Without `-DestinationPath`, the output is written to the same folder as the input. Its name is the input's name without `.zst`:

```powershell
Expand-Zstd -Path .\archive\api.log.zst -PassThru | Select-Object Name, Length
```

```text
Name    Length
----    ------
api.log 242415
```

## Every file a wildcard matches, into a folder

When `-DestinationPath` is a folder that exists, each output is written into that folder under its default name:

```powershell
New-Item -ItemType Directory -Path .\restored | Out-Null
Expand-Zstd -Path .\archive\*.zst -DestinationPath .\restored -PassThru | Select-Object Name, Length
```

```text
Name       Length
----       ------
api.log    242415
web.log    242542
worker.log 242567
```

Each expanded file has the same content as the original. This command compares their hashes:

```powershell
Get-ChildItem .\logs | ForEach-Object {
    [pscustomobject]@{
        Name      = $_.Name
        Identical = (Get-FileHash $_.FullName).Hash -eq (Get-FileHash ".\restored\$($_.Name)").Hash
    }
}
```

```text
Name       Identical
----       ---------
api.log         True
web.log         True
worker.log      True
```

## Files piped from Get-ChildItem

You can pipe files from `Get-ChildItem` or `Get-Item`. PowerShell passes the `PSPath` property of each file to `-LiteralPath`. The example above already wrote these files to `.\restored`, so this one needs `-Force`:

```powershell
Get-ChildItem .\archive -Filter *.zst | Expand-Zstd -DestinationPath .\restored -Force -PassThru | Select-Object Name, Length
```

```text
Name       Length
----       ------
api.log    242415
web.log    242542
worker.log 242567
```

## A destination that does not exist

When `-DestinationPath` is not a folder that exists, it is the name of the output file, even if it looks like the name of a folder:

```powershell
Expand-Zstd -Path .\archive\web.log.zst -DestinationPath .\unpacked -PassThru | Select-Object Name, Length
Test-Path .\unpacked -PathType Leaf
```

```text
Name     Length
----     ------
unpacked 242542
True
```

Only the first input of a command can be written to that file. For a second input, the cmdlet writes the error `ZstdDestinationReused`, as `Compress-Zstd` does.

## A name without .zst

The default name is the input's name without `.zst`. If the input's name does not end in `.zst`, there is no default name, and you must give `-DestinationPath`:

```powershell
Copy-Item .\archive\api.log.zst .\api.bin
Expand-Zstd -Path .\api.bin -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
Expand-Zstd -Path .\api.bin -DestinationPath .\api-from-bin.log -PassThru | Select-Object Name, Length
```

```text
ZstdNoDestination,Pwrs.Modules.Zstd.ExpandZstdCommand
'C:\Temp\zstd-docs\api.bin' does not end in .zst, so it has no default destination. Name one with -DestinationPath.

Name             Length
----             ------
api-from-bin.log 242415
```

The cmdlet uses the input's name only for the default destination. It checks the content of the file to find out whether it is zstd data.

## Several frames in one file

One file can contain several frames, one after another. You get such a file when you join two `.zst` files. `Expand-Zstd` expands every frame, in order, into one output:

```powershell
[byte[]] $two = [System.IO.File]::ReadAllBytes("$PWD\archive\api.log.zst") + [System.IO.File]::ReadAllBytes("$PWD\archive\web.log.zst")
[System.IO.File]::WriteAllBytes("$PWD\two.log.zst", $two)
Expand-Zstd -Path .\two.log.zst -PassThru | Select-Object Name, Length
(Get-Item .\two.log).Length -eq (Get-Item .\logs\api.log).Length + (Get-Item .\logs\web.log).Length
```

```text
Name    Length
----    ------
two.log 484957
True
```

## A frame with a window over 128 MiB

To expand a frame, libzstd keeps the most recent part of the output in memory. That part is called the window, and the header at the start of the frame gives its size. Without `-MaxMemory`, the largest window libzstd accepts is 128 MiB. The largest window this module writes is also 128 MiB, at level 22. A larger window is only found in a file made with another tool.

`Expand-Zstd` can still expand such a file if every frame in it records the size of its content. The cmdlet adds up those sizes, makes a temporary file of that length, and maps the file into memory. libzstd then writes straight into the file and reads the earlier output from it, so it needs no window of its own. These pages call this writing in place.

The frame in this example is built by hand from RFC 8878, the specification of the zstd format. Its header gives a window of 256 MiB and records the content size. Its one block contains 300 bytes of text that are not compressed:

```powershell
[byte[]] $text = [System.Text.Encoding]::ASCII.GetBytes(('in place ' * 40).Substring(0, 300))
[byte[]] $sized = [byte[]] (0x28, 0xB5, 0x2F, 0xFD, 0x40, 0x90, 0x2C, 0x00, 0x61, 0x09, 0x00) + $text
[System.IO.File]::WriteAllBytes("$PWD\sized.zst", $sized)
Expand-Zstd -Path .\sized.zst -Verbose
(Get-Item .\sized).Length
```

```text
VERBOSE: Performing the operation "Expand File" on target "Item: C:\Temp\zstd-docs\sized.zst Destination: C:\Temp\zstd-docs\sized".
VERBOSE: Expanding 'C:\Temp\zstd-docs\sized.zst' in place: a frame in it has a window of 268435456 bytes, which is too large to expand a chunk at a time.
VERBOSE: Expanded 'C:\Temp\zstd-docs\sized.zst' (311 bytes) to 'C:\Temp\zstd-docs\sized' (300 bytes).
300
```

A frame that does not record its content size cannot be written in place, because the length of the output is not known before the frame is expanded. The header of this frame gives a window of 256 MiB and no content size. Its one block contains the five bytes of `hello`, not compressed:

```powershell
[byte[]] $wide = 0x28, 0xB5, 0x2F, 0xFD, 0x00, 0x90, 0x29, 0x00, 0x00, 0x68, 0x65, 0x6C, 0x6C, 0x6F
[System.IO.File]::WriteAllBytes("$PWD\wide.zst", $wide)
Expand-Zstd -Path .\wide.zst -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
Test-Path .\wide
```

```text
ZstdWindowTooLarge,Pwrs.Modules.Zstd.ExpandZstdCommand
Cannot expand 'C:\Temp\zstd-docs\wide.zst': a frame in it has a window of 268435456 bytes, and the largest window without -MaxMemory is 134217728 bytes. To expand it, use -MaxMemory with at least 273119008 bytes.
False
```

With at least that much memory, the cmdlet expands the frame:

```powershell
Expand-Zstd -Path .\wide.zst -MaxMemory 512MB
Get-Content .\wide
```

```text
hello
```

## Corrupt, truncated or empty data

Every frame this module writes contains a checksum, a number computed from the content. When libzstd expands the frame, it computes the number again and compares the two. This example changes one byte in the middle of a frame:

```powershell
[byte[]] $broken = [System.IO.File]::ReadAllBytes("$PWD\archive\api.log.zst")
$broken[100] = $broken[100] -bxor 0xFF
[System.IO.File]::WriteAllBytes("$PWD\broken.log.zst", $broken)
Expand-Zstd -Path .\broken.log.zst -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
Test-Path .\broken.log
```

```text
ZstdInvalidData,Pwrs.Modules.Zstd.ExpandZstdCommand
Cannot expand 'C:\Temp\zstd-docs\broken.log.zst': it is not valid zstd data (Restored data doesn't match checksum).
False
```

The text in parentheses is libzstd's own message. There is no file `broken.log`, because the output was written to a temporary file, and the cmdlet removed that file after the error.

This file contains only the first 1000 bytes of a frame:

```powershell
[byte[]] $cut = [System.IO.File]::ReadAllBytes("$PWD\archive\web.log.zst")[0..999]
[System.IO.File]::WriteAllBytes("$PWD\cut.log.zst", $cut)
Expand-Zstd -Path .\cut.log.zst -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.Exception.Message
```

```text
Cannot expand 'C:\Temp\zstd-docs\cut.log.zst': it is not valid zstd data (the data ends inside a frame).
```

An empty file does not contain a frame:

```powershell
New-Item -ItemType File -Path .\empty.log.zst | Out-Null
Expand-Zstd -Path .\empty.log.zst -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.Exception.Message
```

```text
Cannot expand 'C:\Temp\zstd-docs\empty.log.zst': it is empty, and zstd data contains at least one frame.
```

All three errors have the id `ZstdInvalidData`. The [Error Reference](Error-Reference.md) lists every error id. The [Expand-Zstd reference](Expand-Zstd.md) describes every parameter.
