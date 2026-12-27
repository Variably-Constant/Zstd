---
title: Why Zstd
weight: 1
---

This page shows what PowerShell and .NET offer for compression, what this module adds, and how fast the module is compared with ZstdSharp and Deflate. Source: `Cargo.toml`, `.cargo/config.toml`, `src/lib.rs`.

## What PowerShell and .NET offer

PowerShell has no zstd command of its own. `Compress-Archive` writes zip files with Deflate compression. Scripts can also use the compression classes of .NET, and each PowerShell host runs on a different .NET:

- Windows PowerShell 5.1 runs on .NET Framework, which has Deflate and GZip.
- PowerShell 7.6 runs on .NET 10, which also has Brotli and ZLib.
- PowerShell 7.7 runs on .NET 11, which also has zstd.

The zstd class is `System.IO.Compression.ZstandardStream`. It is new in .NET 11, as Microsoft's [API reference](https://learn.microsoft.com/dotnet/api/system.io.compression.zstandardstream?view=net-11.0) and [What's new in .NET 11](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/libraries#compression-and-archive-formats) show. It is a class that a script can use, and not a command. Windows PowerShell 5.1 runs on .NET Framework 4.8. Microsoft updates .NET Framework with security and reliability fixes ([What's new in .NET Framework](https://learn.microsoft.com/dotnet/framework/whats-new/)), so Windows PowerShell 5.1 will not get the class from an update.

The first command below prints `True` if the class is missing. The second prints the .NET version. The third lists every command with `zstd` in its name, and all of them are from this module. This is the output in PowerShell 7.7.1:

```powershell
$null -eq ('System.IO.Compression.ZstandardStream' -as [type])
[System.Runtime.InteropServices.RuntimeInformation]::FrameworkDescription
Get-Command -Name *zstd* | ForEach-Object Name
```

```text
False
.NET 11.0.1
Compress-Zstd
Expand-Zstd
New-ZstdDictionary
```

This is the output in Windows PowerShell 5.1:

```text
True
.NET Framework 4.8.10011.0
Compress-Zstd
Expand-Zstd
New-ZstdDictionary
```

PowerShell 7.6.9 runs on .NET 10.0.14. It prints `True` for the first line, as Windows PowerShell does.

## What the module is

The module contains libzstd 1.6.0, the reference implementation of zstd. libzstd is compiled into one native library, from the zstd, zstd-safe and zstd-sys crates. [PWRS](https://github.com/Variably-Constant/PWRS) makes the PowerShell module from the Rust code. It generates the .NET classes of the cmdlets and compiles them twice: into the folder `net10.0` for PowerShell 7, and into `netstandard2.0` for Windows PowerShell 5.1. The cmdlets call the native library. You can import the same module folder in both hosts, and the module needs no other .NET libraries.

The x64 library is built for every x86-64 processor. It contains the C runtime, so it does not need the Visual C++ Redistributable. It uses only `KERNEL32.dll`, `ntdll.dll` and `api-ms-win-core-synch-l1-2-0.dll`, which are part of Windows. LLVM's clang-cl compiles libzstd. With this compiler, the library also contains faster code for processors that have the BMI2 instructions, and libzstd uses it when the processor has them. libzstd is built with its worker threads and its dictionary trainer. It is built without support for the formats from before zstd 1.0, so data in those formats gives the error `ZstdInvalidData`.

## What it writes

Each output is one zstd frame, in the format that RFC 8878 describes. Every frame contains a checksum, which is checked when the frame is expanded. The frame of a file, or of a single `byte[]`, also records the size of the content. [Zstd Frames](Zstd-Frames.md) explains the parts of a frame.

An output file is written to a temporary file first. That file is renamed to the destination's name when it is complete. `-MaxMemory` limits the memory that a command may use. [Streaming And Memory](Streaming-And-Memory.md) describes both, and gives the memory that was measured.

## Speed compared with ZstdSharp and Deflate

This test compared the speed of the cmdlets with two others. ZstdSharp.Port 0.8.8 is zstd rewritten in C#. `DeflateStream` is the Deflate class in each host's .NET. The test used two inputs of 128 MiB. The first is a log with lines generated from a fixed seed. The second is 64 DLLs from `C:\Windows\System32`, joined into one file. Each program compressed an input and expanded the result. The cmdlets and ZstdSharp used level 3, and Deflate used its optimal level and its fastest level. After the timing, each expanded result was compared with its input byte for byte.

- With files, the cmdlets used `-Path`. ZstdSharp used `CompressionStream` and `DecompressionStream` on file streams and copied 1 MiB at a time. Deflate used file streams.
- With bytes, the cmdlets used `-InputObject`. ZstdSharp used `Compressor.Wrap` and `Decompressor.Unwrap`, and its time includes making each output array. Deflate used a `MemoryStream`.
- With 8 threads, the cmdlets used `-Threads 8`, and ZstdSharp used 8 workers.

There were 7 rounds for each host and input. Each round was a new process. It first ran every program once without timing it, and then ran each one again and timed it. The order changed from round to round, and a full garbage collection ran before each timing. The test ran on Windows 11 Pro 10.0.26200 on an AMD Ryzen 9 7900X, in Windows PowerShell 5.1 and PowerShell 7.6.6, with the release build of the module.

Other programs were running during the test, and their load was measured every 5 seconds. The median load in a round was 2.3 to 8.3 busy cores, and the highest single measurement was 21. For Windows PowerShell 5.1, the median over the rounds was 3.7 cores for the log and 5.2 for the DLLs. For PowerShell 7.6, it was 2.7 and 5.2.

The table shows the median speed of the 7 rounds, in MB (1000000 bytes) of the input per second. The first number is for compressing, and the second is for expanding:

| Program | 5.1, log | 5.1, DLLs | 7.6, log | 7.6, DLLs |
|---|---|---|---|---|
| `Compress-Zstd`, `Expand-Zstd` on files | 330 / 1063 | 322 / 965 | 327 / 1085 | 307 / 933 |
| The same, `-Threads 8` | 1359 / 1104 | 1235 / 979 | 1315 / 1067 | 1252 / 964 |
| `Compress-Zstd` on bytes | 359 | 369 | 355 | 335 |
| `Compress-Zstd` on bytes, `-Threads 8` | 1635 | 1552 | 1290 | 1239 |
| ZstdSharp on files | 196 / 861 | 195 / 754 | 259 / 1000 | 256 / 903 |
| ZstdSharp on files, 8 workers | 1105 / 823 | 1025 / 703 | 1411 / 1023 | 1269 / 917 |
| ZstdSharp in memory | 274 / 1044 | 245 / 866 | 378 / 1500 | 354 / 1072 |
| ZstdSharp in memory, 8 workers | 1089 / 1050 | 1039 / 873 | 1482 / 1516 | 1504 / 1324 |
| Deflate optimal on files | 59 / 267 | 33 / 202 | 89 / 863 | 86 / 624 |
| Deflate fastest on files | 173 / 230 | 104 / 174 | 372 / 788 | 278 / 648 |
| Deflate optimal in memory | 59 / 283 | 33 / 213 | 90 / 871 | 82 / 635 |
| Deflate fastest in memory | 164 / 240 | 104 / 178 | 383 / 788 | 293 / 662 |

This table shows how many times smaller than the input each output was:

| Program | 5.1, log | 5.1, DLLs | 7.6, log | 7.6, DLLs |
|---|---|---|---|---|
| The cmdlets | 3.66 | 2.75 to 2.76 | 3.66 | 2.75 to 2.76 |
| ZstdSharp | 3.63 to 3.66 | 2.75 to 2.76 | 3.63 to 3.66 | 2.75 to 2.76 |
| Deflate optimal | 3.80 | 2.61 | 3.77 | 2.55 |
| Deflate fastest | 3.15 | 2.39 | 2.45 | 2.02 |

The last table compares the cmdlets with each of the others. A ratio is the speed of the cmdlets divided by the speed of the other program in the same round. The cmdlets were faster when the ratio is over 1. The table shows the median of the 7 ratios, with the lowest and the highest in brackets:

| Compared with | 5.1, log | 5.1, DLLs | 7.6, log | 7.6, DLLs |
|---|---|---|---|---|
| ZstdSharp on files, compressing | 1.67 [1.60-1.71] | 1.67 [1.55-2.04] | 1.29 [1.19-1.35] | 1.23 [1.18-1.53] |
| ZstdSharp on files, expanding | 1.24 [1.20-1.49] | 1.26 [1.20-1.39] | 1.07 [0.94-1.14] | 1.03 [0.98-1.08] |
| ZstdSharp on files, 8 threads, compressing | 1.25 [1.02-1.39] | 1.29 [1.16-1.38] | 0.90 [0.76-1.03] | 0.99 [0.77-2.77] |
| ZstdSharp on files, 8 threads, expanding | 1.33 [1.17-1.44] | 1.34 [1.26-1.45] | 1.03 [0.96-1.21] | 1.05 [0.81-1.18] |
| ZstdSharp in memory, compressing | 1.41 [1.31-1.45] | 1.50 [1.44-1.57] | 0.93 [0.90-0.99] | 0.95 [0.87-1.22] |
| Deflate optimal on files, compressing | 5.69 [5.41-5.95] | 9.94 [9.08-10.11] | 3.68 [3.47-3.93] | 3.85 [2.55-4.83] |
| Deflate optimal on files, expanding | 4.02 [3.59-4.52] | 4.73 [4.13-5.19] | 1.23 [1.06-1.28] | 1.49 [0.96-1.92] |
| Deflate fastest on files, compressing | 1.95 [1.85-2.04] | 3.09 [2.94-3.37] | 0.89 [0.86-0.92] | 1.09 [0.75-1.25] |
| Deflate fastest on files, expanding | 4.65 [4.22-9.50] | 5.56 [5.07-6.09] | 1.37 [1.22-1.42] | 1.43 [0.93-1.61] |

These are the results compared with ZstdSharp:

- In Windows PowerShell 5.1, the cmdlets were faster in every row.
- In PowerShell 7.6, the cmdlets compressed files faster on the calling thread. ZstdSharp compressed the log faster in memory.

These are the results compared with Deflate:

- In Windows PowerShell 5.1, the cmdlets were faster in every row.
- In PowerShell 7.6, the cmdlets compressed both inputs faster than Deflate's optimal level, and expanded the log faster than both of its levels. Deflate's fastest level compressed the log faster, but its output was about 1.5 times as large.

In the other results for PowerShell 7.6, the lowest ratio is below 1 and the highest is over 1. In those cases, the test does not show which program is faster.
