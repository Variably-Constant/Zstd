---
title: Building From Source
weight: 1
---

This page shows how to build the module from its source. You do not need this to use the module, because [Getting Started](Getting-Started.md) installs it from the PowerShell Gallery. Source: `Cargo.toml`, `Cargo.lock`, `.cargo/config.toml`, `src/lib.rs`.

## What the build needs

- Windows on an x64 or Arm64 processor. A build makes the native library for the computer it runs on, `win-x64` or `win-arm64`. The package on the PowerShell Gallery contains both, joined with `cargo pwrs merge`.
- Rust 1.101.0 with the MSVC toolchain. `rust-toolchain.toml` names this version, and rustup installs it the first time you run a command in the repository. Your default Rust version does not change. Cargo does not build the crate with an older Rust, because `Cargo.toml` contains `rust-version = "1.101"`.
- [PoWerRuSt](https://crates.io/crates/PoWerRuSt) 1.2.0 and its build tool, cargo-pwrs 1.2.0. Cargo downloads PoWerRuSt, and the first command below installs cargo-pwrs. PWRS's [Getting Started](https://variably-constant.github.io/PWRS/docs/tutorials/getting-started/) page lists what else cargo-pwrs needs.
- On x64, LLVM's `clang-cl` on `PATH`, which compiles libzstd. On Arm64, the build uses the C compiler of the MSVC toolchain.

## Build

Run these commands in the root folder of the repository:

```text
cargo install cargo-pwrs --version 1.2.0 --locked
cargo pwrs build --release
```

The module is written to `target\pwrs\Zstd`. If the variable `CARGO_TARGET_DIR` is set, the module is written under that folder instead of `target`. The module folder contains:

- `Zstd.psd1` and `Zstd.psm1`, which are the module manifest and the script that loads the module.
- The folder `net10.0` for PowerShell 7 and the folder `netstandard2.0` for Windows PowerShell 5.1. Each contains the .NET assemblies and the help of the cmdlets.
- The native library, in `runtimes\win-x64\native` or `runtimes\win-arm64\native`.
- Two files named `THIRD-PARTY-NOTICES.txt`. The one in the module folder is for the .NET assemblies. The one in `runtimes\win-x64` or `runtimes\win-arm64` contains the licenses of the Rust crates in the native library.

`.cargo/config.toml` sets these options for every build:

- The x64 library is built for every x86-64 processor.
- The C runtime is part of the native library, on x64 and on Arm64. The module therefore does not need the Visual C++ Redistributable.
- `clang-cl` compiles libzstd on x64, with the option `-fgnuc-version`. The library then also contains faster code for processors that have the BMI2 instructions, and libzstd uses it when the processor has them. MSVC's `cl.exe` does not compile that code.

Do not set the variables `RUSTFLAGS`, `CARGO_ENCODED_RUSTFLAGS`, `CC_x86_64_pc_windows_msvc` or `CFLAGS_x86_64_pc_windows_msvc` when you build, because they replace these options.

The zstd crate compiles libzstd 1.6.0 with its worker threads and its dictionary trainer, and without support for the formats from before zstd 1.0.

`cargo pwrs test --release` runs the Rust unit tests, builds the module, and runs `tests/Zstd.Tests.ps1` in both hosts. [How To Run The Tests](How-To-Run-The-Tests.md) describes it.

## Import the built module

These commands import the module that you built, and list its cmdlets:

```powershell
Import-Module .\target\pwrs\Zstd\Zstd.psd1
Get-Command -Module Zstd
```

```text
CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Cmdlet          Compress-Zstd                                      0.3.1      Zstd
Cmdlet          Expand-Zstd                                        0.3.1      Zstd
Cmdlet          New-ZstdDictionary                                 0.3.1      Zstd
```

You can import the same folder in Windows PowerShell 5.1. The module works in the same way as the installed one, so you can now follow [Getting Started](Getting-Started.md) from its section "Compress a file".
