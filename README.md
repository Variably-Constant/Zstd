<div align="center">

# Zstd

**Zstandard (zstd) compression with libzstd compiled in, built for Windows PowerShell 5.1 and PowerShell 7 with PoWerRuSt.**

[![PowerShell Gallery](https://img.shields.io/powershellgallery/v/Zstd?style=flat-square)](https://www.powershellgallery.com/packages/Zstd)
[![Wiki](https://img.shields.io/github/actions/workflow/status/Variably-Constant/Zstd/wiki-deploy.yml?branch=main&label=wiki&style=flat-square)](https://variably-constant.github.io/Zstd/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/Variably-Constant/Zstd/blob/main/LICENSE)
[![PowerShell](https://img.shields.io/badge/PowerShell-7.4%2B%20%7C%205.1-5391FE.svg?style=flat-square)](https://learn.microsoft.com/powershell/)

**[Wiki](https://variably-constant.github.io/Zstd/)** | [Getting started](https://variably-constant.github.io/Zstd/docs/tutorials/getting-started/) | [Reference](https://variably-constant.github.io/Zstd/docs/reference/) | [Changelog](https://github.com/Variably-Constant/Zstd/blob/main/CHANGELOG.md)

PowerShell has no zstd command of its own. .NET 11, under PowerShell 7.7, adds a zstd stream class; Windows PowerShell 5.1 and PowerShell 7.6 have neither. This module adds three commands. `Compress-Zstd` compresses files and bytes, `Expand-Zstd` expands them, and `New-ZstdDictionary` trains dictionaries. The module contains libzstd 1.6.0, the reference implementation of zstd. It runs in Windows PowerShell 5.1 and in PowerShell 7.4 or later, on Windows x64 and Arm64, and is built with [PoWerRuSt](https://github.com/Variably-Constant/PWRS).

</div>

---

<details>
<summary><b>Table of contents</b></summary>

- [Features](#features)
- [Quick start](#quick-start)
- [Why Zstd](#why-zstd)
- [Cmdlets](#cmdlets)
- [Tested platforms](#tested-platforms)
- [Building from source](#building-from-source)
- [Repository layout](#repository-layout)
- [Wiki](#wiki)
- [Use of AI tools](#use-of-ai-tools)
- [License](#license)
- [Contributing](#contributing)

</details>

---

## Features

- Compresses and expands files, and bytes in the pipeline, in the standard zstd format (RFC 8878). Each output contains a checksum, which shows when the data is damaged.
- Accepts [files](https://variably-constant.github.io/Zstd/docs/how-to/how-to-compress-files/) by wildcard, by exact name with `-LiteralPath`, or piped from `Get-ChildItem`. If one file fails, the command continues with the others.
- Uses [little memory for large files](https://variably-constant.github.io/Zstd/docs/explanation/streaming-and-memory/). At level 3, a 5 GiB file needs 2 to 16 MB of committed memory in addition to PowerShell's own.
- Writes each output to a temporary file first, so a command that fails or is stopped leaves no partial output.
- Limits its memory with [`-MaxMemory`](https://variably-constant.github.io/Zstd/docs/explanation/streaming-and-memory/#the-memory-budget). If the worker threads do not all fit, compression uses fewer of them.
- Compresses and expands [bytes in memory](https://variably-constant.github.io/Zstd/docs/how-to/how-to-compress-bytes/) with `-InputObject`.
- Trains and uses [dictionaries](https://variably-constant.github.io/Zstd/docs/how-to/how-to-use-a-dictionary/), which make many small files of the same kind much smaller.
- Has [levels 1 to 22](https://variably-constant.github.io/Zstd/docs/how-to/how-to-choose-a-level-and-threads/) and up to 256 worker threads.
- Supports `-WhatIf`, `-Confirm`, `-Force` and `-PassThru` for files.
- Gives [every error](https://variably-constant.github.io/Zstd/docs/reference/error-reference/) an id, a category and a .NET exception type, so a script can handle it.
- Has built-in help. `Get-Help <cmdlet> -Online` opens the cmdlet's page in the wiki.
- Needs no other .NET libraries and no Visual C++ Redistributable.

## Quick start

```powershell
Install-Module Zstd -Scope CurrentUser
$text = 'The quick brown fox jumps over the lazy dog. ' * 20
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes($text))
'{0} bytes of text, {1} bytes compressed' -f $text.Length, $packed.Length
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packed)) -eq $text
```

```text
900 bytes of text, 68 bytes compressed
True
```

The wiki's [Getting Started](https://variably-constant.github.io/Zstd/docs/tutorials/getting-started/) page shows the next steps: it compresses a file and expands it again. The [how-to guides](https://variably-constant.github.io/Zstd/docs/how-to/) show folders of files, dictionaries, and bytes in the pipeline.

## Why Zstd

PowerShell has no zstd command of its own. `Compress-Archive` writes zip files with Deflate compression. Scripts can also use the compression classes of .NET, and each PowerShell host runs on a different .NET. Only .NET 11, which PowerShell 7.7 runs on, has a class for zstd. PowerShell 7.6 runs on .NET 10, and Windows PowerShell 5.1 runs on .NET Framework 4.8.

This module adds the same three zstd commands to all of these hosts. The wiki's [Why Zstd](https://variably-constant.github.io/Zstd/docs/explanation/why-zstd/) page gives the sources for these statements, and compares the speed of the cmdlets with ZstdSharp and Deflate.

## Cmdlets

| Cmdlet | Input | Output |
|---|---|---|
| [`Compress-Zstd`](https://variably-constant.github.io/Zstd/docs/reference/compress-zstd/) | Files in `-Path` or `-LiteralPath`, or piped from `Get-ChildItem`. Bytes in `-InputObject`. | For files, nothing by default. With `-PassThru`, a `System.IO.FileInfo` for each file that was written. For bytes, one `System.Byte[]`. |
| [`Expand-Zstd`](https://variably-constant.github.io/Zstd/docs/reference/expand-zstd/) | The same as `Compress-Zstd`. | The same as `Compress-Zstd`. |
| [`New-ZstdDictionary`](https://variably-constant.github.io/Zstd/docs/reference/new-zstddictionary/) | Sample files in `-Path` or `-LiteralPath`, or piped from `Get-ChildItem`. | Nothing by default. With `-PassThru`, the `System.IO.FileInfo` of the dictionary. |

The wiki's [reference pages](https://variably-constant.github.io/Zstd/docs/reference/) describe every parameter, its errors and the output. The [Error Reference](https://variably-constant.github.io/Zstd/docs/reference/error-reference/) lists all 20 error ids.

## Tested platforms

The module has 45 Rust unit tests and 100 Pester tests. All of them pass on Windows 11, in each PowerShell version in this table. On Windows Server 2019, version 0.2.0 passed its Pester tests, without the two largest ones.

| Platform | PowerShell versions |
|---|---|
| Windows 11 Pro 10.0.26300, x64, AMD Ryzen 9 7900X | PowerShell 7.7.1, 7.6.9, 7.5.13 and 7.4.22, Windows PowerShell 5.1.26100.10248 |
| Windows Server 2019 Standard Evaluation 10.0.17763, x64, without the Visual C++ Redistributable, with version 0.2.0 | PowerShell 7.6.6, Windows PowerShell 5.1.17763.2931 |

The 110 examples on the wiki's how-to, explanation and reference pages were run in PowerShell 7.7.1 and in Windows PowerShell 5.1, and both printed the output shown. The large-file test compressed and expanded a 5 GiB file and a 1 GiB file in both of these hosts. Every expanded file was identical to its source. For 5 GiB, each command committed at most 1.21 times as much memory as for 1 GiB.

This table compares the speed of the cmdlets with ZstdSharp.Port 0.8.8, which is zstd rewritten in C#. The cmdlets used libzstd 1.5.7. Both ran at level 3 on the calling thread, with 128 MiB of log lines and 128 MiB of DLLs:

| Work | Windows PowerShell 5.1 | PowerShell 7.6 |
|---|---|---|
| Compressing files | 1.67 times as fast | 1.23 to 1.29 times as fast |
| Expanding files | 1.24 to 1.26 times as fast | 1.03 to 1.07 times as fast, and slower in some rounds |
| Compressing bytes | 1.41 to 1.50 times as fast | 0.93 to 0.95 times as fast |

[Why Zstd](https://variably-constant.github.io/Zstd/docs/explanation/why-zstd/#speed-compared-with-zstdsharp-and-deflate) has all the results. The wiki's [Tested Platforms](https://variably-constant.github.io/Zstd/docs/reference/tested-platforms/) page lists every test with its computer and its versions.

The repository's CI builds the module and runs all tests in both hosts, on an x64 and on an Arm64 Windows runner. The Arm64 library in the package comes from CI. The module has not been tested on Windows 10, or on a processor without the BMI2 instructions.

## Building from source

You need Rust with the MSVC toolchain, and LLVM's `clang-cl` on `PATH`. rustup installs Rust 1.101.0 the first time you run a command in the repository, because `rust-toolchain.toml` names that version. You also need cargo-pwrs 1.2.0, the build tool of [PoWerRuSt](https://crates.io/crates/PoWerRuSt). These commands install cargo-pwrs, build the module, and check it:

```text
cargo install cargo-pwrs --version 1.2.0 --locked
cargo pwrs build --release
cargo clippy --release --all-targets -- -D warnings
cargo pwrs test --release
```

The module is written to `target\pwrs\Zstd`. The wiki's [Building From Source](https://variably-constant.github.io/Zstd/docs/building/building-from-source/) page describes the build, and [How To Run The Tests](https://variably-constant.github.io/Zstd/docs/building/how-to-run-the-tests/) describes each test.

## Repository layout

| Path | Role |
|---|---|
| `src/lib.rs` | The three cmdlets and their Rust unit tests. |
| `tests/Zstd.Tests.ps1` | The Pester tests, which `cargo pwrs test` runs in both hosts. |
| `tests/LargeFile.Gate.ps1` | The test with a 5 GiB file, which also measures the memory. |
| `wiki/content/docs` | The documentation: a tutorial, how-to guides, explanations, reference pages, and pages about building the module. |
| `wiki/hugo.yaml`, `wiki/go.mod`, `wiki/go.sum`, `wiki/layouts`, `wiki/i18n` | The settings of the wiki's website, which is built with Hugo and the Hextra theme. |
| `.cargo/config.toml` | The compiler options for every build. |
| `rust-toolchain.toml` | The Rust version for every build, with clippy and rustfmt. |
| `.github/workflows/ci.yml` | CI, which runs clippy and all tests on an x64 and an Arm64 Windows runner, for every push to a branch other than main and for every pull request. |
| `.github/workflows/wiki-deploy.yml` | The workflow that publishes the wiki to GitHub Pages at every push to main. |
| `Cargo.toml`, `Cargo.lock` | The Rust crate `zstd-pwsh`, and the exact versions of its dependencies. |
| `CHANGELOG.md` | The changes in each version. |
| `LICENSE` | The MIT license. |

## Wiki

The documentation is at [variably-constant.github.io/Zstd](https://variably-constant.github.io/Zstd/). It has a tutorial, six how-to guides, four explanations, five reference pages, and two pages about building and testing the module. Its source is in [`wiki/content`](https://github.com/Variably-Constant/Zstd/tree/main/wiki/content).

## Use of AI tools

The author used Claude (Anthropic) via the Claude Code CLI for code development assistance, documentation drafting and test scripting during the preparation of this repository. All design decisions and the final content were determined by the author. The Rust implementation, the unit tests and the Pester suite were verified through zero-warning `cargo clippy` passes, `cargo pwrs test` in PowerShell 7 and Windows PowerShell 5.1, and end-to-end runs of the built module on Windows 11 x64.

## License

This module has the MIT license, in [LICENSE](https://github.com/Variably-Constant/Zstd/blob/main/LICENSE). It contains this software:

- libzstd 1.6.0, which Meta licenses under BSD or GPLv2.
- The zstd, zstd-safe and zstd-sys crates, under BSD-3-Clause.
- The memmap2 crate, under MIT or Apache-2.0.

The module folder contains the notices for all software in it. `THIRD-PARTY-NOTICES.txt` in the module folder is for the .NET assemblies. The files of the same name in `runtimes\win-x64` and `runtimes\win-arm64` contain the licenses of the crates in each native library.

## Contributing

Please open issues and pull requests at [github.com/Variably-Constant/Zstd](https://github.com/Variably-Constant/Zstd). Before you open a pull request, check that `cargo clippy --release --all-targets -- -D warnings` reports no warnings, and that `cargo pwrs test --release` passes in both hosts. If you add an example to the wiki, run it in both hosts and show its output.
