---
title: Getting Started
weight: 1
---

In this tutorial you install the module, compress a file, expand it, and then do the same with bytes in memory. The commands work in PowerShell 7 and in Windows PowerShell 5.1. Source: `src/lib.rs`, and the module manifest and `Zstd.psm1` that cargo-pwrs writes from `Cargo.toml`.

## Requirements

- Windows PowerShell 5.1, or PowerShell 7.4 or later. In an earlier PowerShell 7, the import stops with a message that the module needs 7.4 or later.
- In Windows PowerShell 5.1, import Zstd before other modules built with PoWerRuSt 1.0.0 or 1.1.0, such as SecureFetch 0.2.0. PoWerRuSt is the framework that this module is built with. In this order, all of the modules work in the same session. If you import the other module first, the import of Zstd fails with `pwrs_module_init failed with status 4 (runtime ABI 1)`, and the other module still works. In PowerShell 7 the order does not matter.
- In Windows PowerShell 5.1, Zstd does not work in the same session as a module built with PoWerRuSt 0.8.0 or earlier, such as SecureFetch 0.1.0. The import of the second module fails. Update the other module, or use PowerShell 7, where both work in either order.
- Windows on an x64 or Arm64 processor. The module contains a native library for each, `win-x64` and `win-arm64`.
- Nothing else. libzstd and the C runtime are part of the module, so you do not need the Visual C++ Redistributable.

## Install

This command installs the module from the PowerShell Gallery for the current user:

```powershell
Install-Module Zstd -Scope CurrentUser
```

In PowerShell 7.4 and later you can also use `Install-PSResource Zstd`. The first time you install from the Gallery on a computer, PowerShell can prompt you to trust the Gallery. Windows PowerShell can also prompt you to install the NuGet provider. Confirm both prompts.

PowerShell loads the module the first time you run one of its cmdlets. `Import-Module Zstd` loads it immediately. To build the module yourself, see [Building From Source](Building-From-Source.md).

This command lists the three cmdlets:

```powershell
Get-Command -Module Zstd
```

```text
CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Cmdlet          Compress-Zstd                                      0.3.1      Zstd
Cmdlet          Expand-Zstd                                        0.3.1      Zstd
Cmdlet          New-ZstdDictionary                                 0.3.1      Zstd
```

The examples on this page were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths.

## Compress a file

First, make a file to compress. These commands write 20000 lines that look like a web server's log. The random numbers start from a fixed seed, so the file is the same every time:

```powershell
$random = [System.Random]::new(42)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
1..20000 | ForEach-Object {
    '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
} | Set-Content -Path .\app.log
Get-Content .\app.log -TotalCount 3
(Get-Item .\app.log).Length
```

```text
12:01:07 PUT /api/users 200 470ms
12:02:14 GET /api/orders 404 462ms
12:03:21 GET /login 201 232ms
693509
```

`Compress-Zstd` writes the compressed file to the same folder, as `app.log.zst`. By default it returns nothing. With `-PassThru`, it returns the file it wrote:

```powershell
Compress-Zstd -Path .\app.log -PassThru | Select-Object Name, Length
```

```text
Name        Length
----        ------
app.log.zst 140990
```

This command compares the two sizes:

```powershell
'{0:N1} times smaller' -f ((Get-Item .\app.log).Length / (Get-Item .\app.log.zst).Length)
```

```text
4.9 times smaller
```

This used level 3, the default. [How To Choose A Level And Threads](How-To-Choose-A-Level-And-Threads.md) shows the size of the same file at other levels.

## Expand it

By default, `Expand-Zstd` writes `app.log` to the folder of the `.zst` file. This example uses `-DestinationPath` to write to another file, and then compares that file with the original:

```powershell
Expand-Zstd -Path .\app.log.zst -DestinationPath .\app.copy.log -PassThru | Select-Object Name, Length
(Get-FileHash .\app.log).Hash -eq (Get-FileHash .\app.copy.log).Hash
```

```text
Name         Length
----         ------
app.copy.log 693509
True
```

## Bytes instead of files

`-InputObject` accepts a `byte[]`, an array of bytes. Both cmdlets then return a `byte[]` and write no file:

```powershell
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('hello, zstd'))
$packed.Length
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packed))
```

```text
24
hello, zstd
```

Here the output is larger than the input: 24 bytes for 11 bytes of text. The output is called a frame. It contains a header and a checksum in addition to the data, and such a short text has no repeated parts. Data with many repeated parts, such as the log above, becomes much smaller. [Zstd Frames](Zstd-Frames.md) explains the parts of a frame.

## Built-in help

Each cmdlet has built-in help with examples:

```powershell
(Get-Help Compress-Zstd).Synopsis
(Get-Help Compress-Zstd).examples.example.code
```

```text
Compresses files, or bytes, with Zstandard.
Compress-Zstd -Path .\app.log
Compress-Zstd -Path .\logs\*.log -DestinationPath .\archive -PassThru
Get-ChildItem .\logs -Filter *.log | Compress-Zstd -Level 19
Compress-Zstd -Path .\app.log -DestinationPath .\app.log.zst -Level 19 -Threads 4 -Force
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('hello'))
```

`Get-Help Compress-Zstd -Online` opens the reference page of the cmdlet in a browser.

## Next steps

- Compress and expand many files at once: [How To Compress Files](How-To-Compress-Files.md) and [How To Expand Files](How-To-Expand-Files.md).
- Work with bytes in memory: [How To Compress Bytes](How-To-Compress-Bytes.md).
- Make many small files of the same kind much smaller: [How To Use A Dictionary](How-To-Use-A-Dictionary.md).
- Handle errors in a script: [How To Handle Errors](How-To-Handle-Errors.md).
- Look up a parameter or an output type: [Compress-Zstd](Compress-Zstd.md), [Expand-Zstd](Expand-Zstd.md) and [New-ZstdDictionary](New-ZstdDictionary.md).
