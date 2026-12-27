# Changelog

This file lists the changes in each version of the Zstd module. Each
release is one commit in the repository's history, so the commit log
shows only the versions.

## 0.3.1

### Fixed

- The native library no longer contains file paths of the computer that
  built it.
- The help of `-LiteralPath` now shows that the parameter accepts pipeline
  input by property name. The parameter always accepted it.

### Added

- A test searches every file of the module for paths of the computer that
  built it. It runs with every build.

## 0.3.0

### Added

- A script can catch an error by its .NET type. A missing file is an
  `ItemNotFoundException`, the same type `Get-Item` uses. Damaged zstd
  data is an `InvalidDataException`. The wiki's Error Reference lists
  every type. Before, every error was a `Pwrs.PwrsException`. The error
  ids and categories did not change.

### Fixed

- `New-ZstdDictionary` no longer crashes PowerShell when the samples are
  very small, such as eight files of one byte each. It now writes the
  error `ZstdDictionaryTrainingFailed`. It needs at least 7 samples, with
  8 bytes or more in the first three quarters of them. The error message,
  the help and the wiki now contain this rule.
- `Compress-Zstd` no longer crashes PowerShell when it is stopped while
  it uses both `-Threads` and a dictionary. It now waits for its worker
  threads to finish before it frees the dictionary.
- `Expand-Zstd` no longer has the security problem CVE-2026-124851. With
  data made for the purpose, the expanded output could contain leftover
  memory of the PowerShell process. Versions 0.1.0 to 0.2.1 have this
  problem, because they use libzstd 1.5.7. libzstd 1.6.0 fixes it.

### Changed

- The error messages, the help and the wiki use simpler words and shorter
  sentences. The error ids did not change. If a script compares the text
  of a message, use the error id instead.
- The module contains libzstd 1.6.0, from zstd 0.14.6, zstd-safe 8.5.0 and
  zstd-sys 2.2.1. The compressed output did not change. This was tested
  with a log at every level, with `shell32.dll` at levels 1, 3, 9 and 19
  and with 4 worker threads, with a raw content dictionary, and with three
  trained dictionaries. Each output was identical to the output of 0.2.0.
- One error message has a different reason. It is for a frame that records
  a larger content size than it has, ends with an empty block, and is
  expanded 1 MiB at a time. The message now contains libzstd's own reason,
  `Data corruption detected`. The error id is still `ZstdInvalidData`.
- The module is built with PoWerRuSt 1.2.0 and cargo-pwrs 1.2.0. In
  Windows PowerShell 5.1, import Zstd before other modules built with
  PoWerRuSt 1.0.0 or 1.1.0, such as SecureFetch 0.2.0. If the other module
  is imported first, the import of Zstd fails with
  `pwrs_module_init failed with status 4 (runtime ABI 1)`, and the other
  module still works. In PowerShell 7 the order does not matter.
- Every build uses Rust 1.101.0. `rust-toolchain.toml` names this version,
  and rustup installs it the first time a command runs in the repository.
  The crate declares `rust-version = "1.101"`.

## 0.2.1

### Added

- The module is signed with Authenticode, by Variably Constant, and its
  package has a signed catalog, `Zstd.cat`. The code is 0.2.0's.

## 0.2.0

### Added

- `Get-Help -Online` opens each cmdlet's page in the wiki:
  `Compress-Zstd`, `Expand-Zstd` and `New-ZstdDictionary` declare it as
  their `HelpUri`.
- `-Path` on all three cmdlets is marked `[SupportsWildcards()]`, so
  `Get-Help` reports that it accepts wildcard characters, which it
  expands. `-LiteralPath` is not marked.

### Changed

- The module is built on PoWerRuSt 1.0.0 with cargo-pwrs 1.0.0, where
  0.1.0 was built on 0.3.0. In a session that shows as follows:
  - In Windows PowerShell 5.1 the module cannot share a session with a
    module built with PoWerRuSt 0.8.0 or earlier, in either order. Zstd
    0.1.0 and SecureFetch 0.1.0 are two such modules. Imported after
    SecureFetch 0.1.0, Zstd 0.2.0 fails with
    `Could not load type 'Pwrs.RustJobSourceAdapter'`. When Zstd 0.2.0
    comes first, SecureFetch 0.1.0 fails instead, with
    `Method 'get_PwrsCmdletId' ... does not have an implementation`.
    PowerShell 7 imports them in either order. Zstd 0.2.0 and
    SecureFetch 0.2.0 import together in either order, in both hosts.
  - If the same version of Zstd is already loaded from another folder, for
    example because another module contains it, a second import does
    nothing, and the loaded commands stay. If another version is loaded,
    the import stops with `PwrsOtherVersionLoaded`.
  - `-Debug` shows the verbose records and warnings, and prompts after
    each of them whether to continue, as a compiled cmdlet does.
  - An exception that comes back through a cmdlet's output, such as a
    later command's throw, ends the command with that exception, for every
    value of `-ErrorAction`.
  - `-DestinationPath $null` has the same effect as no `-DestinationPath`.
  - The notices beside the native library give each crate's page on
    crates.io: `Source: https://crates.io/crates/<name>/<version>`.
- zstd 0.14.3, with zstd-safe 8.2.0 and zstd-sys 2.1.2, still compiling
  libzstd 1.5.7, and memmap2 0.9.12. zstd-safe 8.2.0 no longer turns on
  libzstd's stable input, so compressing a file or a single `byte[]`
  makes its libzstd context through zstd-sys, and libzstd still reads the
  input in place.
- `.github/workflows/ci.yml` installs cargo-pwrs 1.0.0 and no longer
  saves Pester, since `cargo pwrs test` fetches Pester 6.2.0 into its
  toolchain.
- Two wiki pages are renamed: Where It Has Been Run is now Tested
  Platforms, and Frames And Records is now Zstd Frames. Their old
  addresses redirect to the new ones.
- The page Streaming And Memory describes that Windows PowerShell 5.1
  commits 3 to 4 MB by itself about 10 seconds after its process starts.
  No `-MaxMemory` estimate counts this memory. The table of estimates was
  measured after that moment, except its 5 GiB row, which is from 0.1.0.

### Fixed

- The cards on the wiki's section pages link to the lowercase paths that
  Hugo publishes, so they no longer give error 404 on GitHub Pages.

## 0.1.0

### Added

- The crate, scaffolded with `cargo pwrs new` from cargo-pwrs 0.2.1: a
  PowerShell module named `Zstd`, built from the crate `zstd-pwsh` on
  PoWerRuSt 0.3.0 and the zstd crate 0.14, which compiles libzstd 1.5.7
  into the module with its worker threads enabled, and the memmap2 crate
  0.9, which maps files into memory. The crate is in Rust's 2024 edition
  and declares `rust-version = "1.98"`, so Cargo refuses to build it with
  an older Rust.
- PoWerRuSt comes from crates.io at 0.3.0, pinned in `Cargo.lock`, and
  the module is built with cargo-pwrs 0.3.0, which writes
  `THIRD-PARTY-NOTICES.txt` into the module folder: at its root for the
  assemblies PWRS compiles, and under each `runtimes/<rid>` with the
  license and license files of each crate compiled into that native
  library.
- libzstd is built without its decoders for the formats before zstd 1.0
  (the zstd crate's `legacy` feature), keeping its worker threads and its
  dictionary trainer; `Expand-Zstd` refuses such data with
  `ZstdInvalidData`. The zstd crate's `experimental` feature gives the
  module libzstd's memory estimates and its stable buffers.
- `.github/workflows/ci.yml` builds the module from the committed lock,
  runs clippy and `cargo pwrs test` on an x64 and an Arm64 Windows runner
  (`windows-latest` and `windows-11-arm`), with cargo-pwrs 0.3.0, Pester
  6.2.0 saved for both hosts and, on x64, LLVM's `clang-cl` put on
  `PATH`, and uploads each runner's module folder.
- The package contains a native library for `win-x64` and one for
  `win-arm64`. The Arm64 one is the library the `windows-11-arm` job
  built and tested from the released commit, joined to the x64 folder
  with `cargo pwrs merge`.
- `.cargo/config.toml` makes every build of this repository the x86-64
  baseline with the C runtime linked in statically, so the native library
  imports only `KERNEL32.dll`, `ntdll.dll` and
  `api-ms-win-core-synch-l1-2-0.dll` and needs no Visual C++
  Redistributable. CI leaves `RUSTFLAGS` unset, since it would replace
  those flags. The same file names LLVM's `clang-cl`, which has to be on
  `PATH`, as the C compiler for libzstd in the x64 build, with
  `-fgnuc-version`, under which libzstd compiles its BMI2 code paths
  beside the baseline ones and picks them at run time on a CPU that has
  BMI2. The Arm64 build links the C runtime statically as well, with
  the toolchain's own C compiler.
- The module manifest names Mark Newton as the author, Variably
  Constant as the company and `(c) 2026 Mark Newton` as the copyright.
  Its description lists what each cmdlet does and the platforms and hosts
  the module runs on. It names PoWerRuSt, which the module is built with,
  and links this repository, PWRS and PoWerRuSt on crates.io. ProjectUri is
  this repository, LicenseUri its `LICENSE`, IconUri PWRS's logo, and
  the release notes point at this file. The tags are `powershell`,
  `zstd`, `zstandard`, `compression` and `Windows`, besides the `pwrs`
  tag cargo-pwrs adds.
- `Compress-Zstd`, which compresses files (`-Path`) or the bytes piped
  to it (`-InputObject`), each into one zstd frame that contains a
  content checksum. `-Level` takes 1 to 22 and defaults to 3, libzstd's
  own default; `-Threads` takes 0 to 256 worker threads and defaults to
  0, compression on the calling thread.
- `Expand-Zstd`, which expands every frame in a file or in the bytes
  piped to it, in order. Input that is empty, ends inside a frame, holds
  bytes after a frame that do not begin another, fails a frame's
  checksum, or has a frame whose header records a content size other than
  what it holds is refused with the error id `ZstdInvalidData`. A frame whose
  header names a dictionary other than the one given, if any, is refused
  with `ZstdDictionaryMismatch`, whose message names the id the frame
  needs and what was given.
- `-DictionaryPath` (a file, named as written) and `-Dictionary` (a
  `byte[]`) on both cmdlets, for files and bytes, in six parameter sets
  so the binder refuses the two together. Bytes in zstd's dictionary
  format are checked by libzstd both ways before any input is read, and
  refused with `ZstdDictionaryInvalid` when it refuses their tables; any
  other bytes are used as raw content.
- `New-ZstdDictionary`, which trains a dictionary with libzstd's trainer
  from the sample files `-Path` or `-LiteralPath` names, or that are piped
  to it, each file one sample, and writes it to `-DestinationPath`. `-MaxSize` takes 256 to 2147483647 bytes and
  defaults to 112640, the zstd command line tool's default; `-Force`
  replaces an existing file, `-PassThru` writes the dictionary's
  `FileInfo`, and `-WhatIf` and `-Confirm` work. If a sample cannot be
  read, the cmdlet writes an error record for it and trains on the others.
  If libzstd cannot train, such as from fewer than 7 samples, the error id
  is `ZstdDictionaryTrainingFailed`.
- On files, `-Path` takes wildcards and several paths, `-LiteralPath`
  (aliases `PSPath` and `LP`) takes names as written, and a file piped
  from `Get-ChildItem` or `Get-Item` binds to `-LiteralPath` by its
  `PSPath`. `-DestinationPath`, `-Force` and `-PassThru` belong to the
  `Path` and `LiteralPath` sets, and the binder refuses them beside
  `-InputObject`. Each file is handled on its own. If one fails, the
  cmdlet writes an error record for it and continues with the others. Each
  is written to a temporary file beside its destination that is renamed
  onto it only when complete. A file is compressed from a map of it, one
  mebibyte at a time, or read in 1 MiB steps when Windows cannot map it. A
  file is expanded in 1 MiB steps; one with a
  frame whose window does not fit that way is written in place instead,
  through maps of the file and of a temporary file of its content size,
  which takes a frame of any window, when every frame records its content
  size. The destination is the file beside itself as `name.zst`, or
  as the name without `.zst` when expanding (`ZstdNoDestination` for a
  name without it), a folder given as `-DestinationPath` under that
  name, or the one file `-DestinationPath` names, which only the first
  input of a command may take (`ZstdDestinationReused`). An existing
  destination is replaced only with `-Force`; `-WhatIf`, `-Confirm` and
  `-PassThru`, which writes each file written as `Get-Item` gives it,
  work on files. A frame written from a file records the content size.
- On bytes, `-InputObject` is declared `byte[]`, so the binder converts
  each record (a number from 0 to 255 to a `byte[]` of one) or refuses it
  with its own `InputObjectNotBound` error, and takes an empty
  `byte[]`. A `byte[]` another command wrote, which arrives wrapped in a
  `PSObject`, binds as the array itself rather than element by element.
  `-InputObject` is not mandatory: a `$null` record, or the bytes set
  chosen with no `-InputObject` given, gets `ZstdNoInput`, and the other
  records are used as if the `$null` had not been sent. A single record is
  held without being copied, through a pinned borrow, and compressed in
  one piece with the content size in
  its frame; from a second record on, every record is fed to libzstd as
  it arrives and the frame records no content size. `Expand-Zstd`
  expands a first record whose frames all record their content size
  straight into a `byte[]` of the size they add up to, which the host
  makes and which is the one written, and takes a frame of any window
  that way; other bytes, the first record when the host cannot make the
  array, and the records after the first are fed to libzstd as they
  arrive. Either way the result is written as one `byte[]` when the
  pipeline ends. When no record is passed to the cmdlet, it writes no
  output and no error.
- `-MaxMemory` on `Compress-Zstd` and `Expand-Zstd`: the most memory, in
  bytes, the command may commit, 1MB or more. It counts what libzstd
  takes, from libzstd's own estimates, a dictionary, the command's own
  buffers and what the host commits while it runs, the page tables of a
  file's map (4 KB for each 2 MiB of the file), and on bytes the result:
  once when a single record is expanded straight into the `byte[]`
  written, and otherwise twice, as it is built and as the `byte[]`
  written. A file whose map does not fit is read a mebibyte at a time
  instead, and is not written in place. Compression uses as many of the `-Threads` worker
  threads as fit, estimated before any work starts, with a warning when
  that is fewer than asked for, and is refused with `ZstdBudgetTooSmall`
  when the calling thread, or one worker, does not fit. Expansion refuses
  a frame expanded in 1 MiB steps whose window does not fit, when its
  file cannot be written in place, with
  `ZstdWindowTooLarge`, before libzstd is given it. On bytes it refuses a
  result that would not fit, or stops one that becomes too large for the
  budget, with `ZstdBudgetTooSmall`. Without `-MaxMemory`, such a frame may have a
  window of up to 128 MiB, libzstd's own limit, and compression uses the
  worker threads asked for. `New-ZstdDictionary` takes no budget.
- Every failure is an error record with a `Zstd` error id and a
  category; the wiki's Error Reference lists them.
- `tests/Zstd.Tests.ps1`, a Pester suite that `cargo pwrs test` runs on
  Pester 6.2.0 in PowerShell 7 and in Windows PowerShell 5.1, and Rust
  unit tests of the stream and training functions in `src/lib.rs`, among
  them compression and expansion with a trained dictionary and with raw
  content. Three of the suite's tests stop a command with
  `PowerShell.Stop()` partway through a file and check that neither the
  destination nor the temporary file is left, and that a file already at
  the destination survives a stopped `-Force` run; a fourth stops
  `New-ZstdDictionary` during training and checks that no dictionary is
  written.
- `tests/LargeFile.Gate.ps1`, which runs a 5 GiB file built from the
  files under `C:\Windows\System32`, and its first 1 GiB, through both
  cmdlets in both hosts, compares every expansion with its source byte
  for byte, and bounds each process's peak commit on 5 GiB at less than
  one and a half times its peak on 1 GiB, recording its peak working set
  beside it.
- The documentation: a wiki under `wiki/content`, for the PowerShell
  user first and organized by the Diataxis framework, with a tutorial
  that installs the module from the PowerShell Gallery, six how-to
  guides, four explanations, a reference page for each cmdlet, one for
  the error ids and one for where the module has been run, and a section
  on building from source and running the tests. Every example in it
  ran in Windows PowerShell 5.1 and PowerShell 7 against the module
  built from this source, and the output it shows is from that run.
  `wiki/` holds the Hugo site the pages are laid out for, with the
  Hextra theme, which `.github/workflows/wiki-deploy.yml` builds with
  Hugo 0.166.0 and deploys to GitHub Pages at
  variably-constant.github.io/Zstd on every push to main. `README.md`
  gives the features, a quick start and where the module has been run,
  and links into the wiki.
