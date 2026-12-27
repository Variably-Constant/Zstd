---
title: Tested Platforms
weight: 5
aliases:
  - /docs/reference/where-it-has-been-run/
---

This page lists the tests that were run, the computers they ran on, and the results. The first table is for the Windows 11 computer on which the examples in this wiki were run. Unless a row names another version or build, the test used the release build of this module from `cargo pwrs build --release`. [Windows Server 2019](#windows-server-2019) lists the runs in a fresh install of Windows Server 2019, and [CI](#ci) describes what the repository's CI runs. The last section lists what has not been tested.

| Item | Details |
|---|---|
| Computer | AMD Ryzen 9 7900X with Windows 11 Pro 10.0.26300, the Visual Studio 2022 Build Tools (MSVC), and LLVM's `clang-cl` 22.1.8 on `PATH`. |
| PowerShell versions | PowerShell 7.7.1 on .NET 11.0.1, and Windows PowerShell 5.1.26100.10248 on .NET Framework 4.8.10011. The Pester tests also ran in PowerShell 7.6.9 on .NET 10.0.14, 7.5.13 on .NET 9.0.22 and 7.4.22 on .NET 8.0.33. All of them used Pester 6.2.0. |
| Build | Rust 1.101.0, cargo-pwrs 1.2.0 and PoWerRuSt 1.2.0. The zstd crate 0.14.6 with zstd-safe 8.5.0 and zstd-sys 2.2.1, which contains libzstd 1.6.0. The memmap2 crate 0.9.12. The options in `.cargo/config.toml`, and no `RUSTFLAGS`. |
| Tests | The release build and clippy reported no warnings. All 45 Rust unit tests passed. All 100 Pester tests passed in PowerShell 7.7.1, 7.6.9, 7.5.13 and 7.4.22, and in Windows PowerShell 5.1. |
| Examples | The 110 examples on the how-to, explanation and reference pages were run in PowerShell 7.7.1 and in Windows PowerShell 5.1. The examples of a page ran in order, in a process of their own. All of them printed the output that the page shows. |
| Output compared with 0.2.0 | This test compressed a log at levels 1 to 22 and with a raw content dictionary. It compressed `shell32.dll` at levels 1, 3, 9 and 19 and with 4 worker threads. It trained three dictionaries from files under `C:\Windows\INF`. Every output was identical to the output of version 0.2.0, which contains libzstd 1.5.7. |
| Speed compared with 0.2.0 | This test compared this version with version 0.2.0, which contains libzstd 1.5.7. It used a log and DLLs of 64 MiB each, with bytes and with files, at levels 3 and 12 and with 8 worker threads, for 7 rounds in each host. The median ratios were 0.86 to 1.11. In each of the 24 measurements, this version was faster in some rounds and slower in others, so there is no clear difference. |
| Import order | This test used SecureFetch 0.2.0, which is built with PoWerRuSt 1.0.0. PowerShell 7.7.1 imported both modules in either order. Windows PowerShell 5.1 imported both when Zstd was first. When SecureFetch was first, the import of Zstd failed. |
| DLLs | The native library uses only `KERNEL32.dll`, `ntdll.dll` and `api-ms-win-core-synch-l1-2-0.dll`, which are part of Windows. LLVM's `llvm-readobj --coff-imports` listed them. |
| Large files | `tests/LargeFile.Gate.ps1` ran in both hosts with a 5 GiB file made from the files under `C:\Windows\System32`, and with the first 1 GiB of that file. It used level 3 on the calling thread, and level 19 with 8 worker threads. Every expanded file was identical to its source. For 5 GiB, each command committed at most 1.21 times as much memory as for 1 GiB. The test allows 1.5 times. |
| Speed compared with ZstdSharp and Deflate | This test used libzstd 1.5.7 at level 3, with a log and with DLLs of 128 MiB each. It ran with files and with bytes, with 1 and 8 threads, for 7 rounds in each host. Other programs used 2.3 to 8.3 cores. With files on the calling thread, the cmdlets compressed 1.23 to 1.67 times as fast as ZstdSharp.Port 0.8.8. [Why Zstd](Why-Zstd.md#speed-compared-with-zstdsharp-and-deflate) has all the results. |
| Speed of mapped files | This test used libzstd 1.5.7 and a 5 GiB file, for 7 rounds in each host. It compared this module with one that read and wrote every file one mebibyte at a time. On the calling thread, compressing from a mapped file was 8 to 12% faster by the median, and slower in some rounds. There was no clear difference with worker threads, or when expanding. The table is in [Streaming And Memory](Streaming-And-Memory.md#speed-of-mapped-files-against-1-mib-reads). |
| Speed of clang-cl and cl.exe | This test compared two builds of libzstd 1.5.7. The first was compiled by clang-cl and includes the code for BMI2. The second was compiled by MSVC's cl.exe. Both ran at level 3 on two inputs of 128 MiB, with files and with bytes, on the calling thread and with 8 worker threads, for 7 rounds in each host. Other programs used 1.4 to 13 cores. The clang-cl build expanded 1.08 to 1.32 times as fast by the median, and was faster in 100 of the 112 rounds. For compressing, the medians were 0.90 to 1.11 times as fast, which is no clear difference. |
| Memory estimates | This test used version 0.2.0. It compared the estimates of `-MaxMemory` with the memory that `Compress-Zstd` committed, at levels 3, 19 and 22 with 0, 1, 8 and 24 worker threads, and with inputs of 64 MiB to 5 GiB. Each case ran once in each host. The largest case was measured with version 0.1.0. The measured memory was always less than the estimate, at 28 to 99.8% of it. The table is in [Streaming And Memory](Streaming-And-Memory.md#how-accurate-the-estimates-are). |

## Windows Server 2019

This was a fresh install of Windows Server 2019 Standard Evaluation 10.0.17763, without the Visual C++ Redistributable. It ran in a QEMU virtual machine with software CPU emulation, on the computer above. The tests used version 0.2.0, as the Windows 11 computer had built it.

| Item | Details |
|---|---|
| PowerShell versions | Windows PowerShell 5.1.17763.2931 on .NET Framework 4.7.3946, and PowerShell 7.6.6 on .NET 10.0.12 from its official zip file. |
| Import and use | The module was imported and used in each host. It compressed and expanded `shell32.dll`, `ntdll.dll` and the `services` file at level 19 with 4 worker threads, and `ntdll.dll` as bytes. It did the same for a file with a dictionary that it had trained, and for a file with `-MaxMemory 8MB`. Every result was identical to its source. For `$null`, it wrote the error `ZstdNoInput`. |
| Pester tests | 92 tests passed and none failed in each host, with Pester 6.2.0. The two largest tests were left out. They use a `byte[]` of 32 MiB with a time limit of 3 seconds, and a file of 512 MiB. |

## CI

The repository's CI builds the module and runs all tests in both hosts, on an x64 and on an Arm64 Windows runner, for every branch but main. For this version, all 45 Rust unit tests and all 100 Pester tests passed on both runners, in PowerShell 7.6.11 on .NET 10.0.16 and in Windows PowerShell 5.1. The Arm64 library in the package comes from CI.

## Not yet tested

- This version on Windows Server 2019. Version 0.2.0 passed its Pester tests there.
- The speed on another computer, at levels other than 3, or compared with other programs.
- Other versions of Windows, and the large-file test on Windows Server 2019 or on Arm64.
- A processor without the BMI2 instructions, on which libzstd uses its slower code.
