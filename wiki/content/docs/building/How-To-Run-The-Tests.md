---
title: How To Run The Tests
weight: 2
---

This page shows how to check the code, run the unit tests and the Pester tests, and run the large-file test. It also describes what CI runs. Source: `src/lib.rs` (`mod tests`), `tests/Zstd.Tests.ps1`, `tests/LargeFile.Gate.ps1`, `.github/workflows/ci.yml`, and cargo-pwrs's `test` command.

The output on this page is from one run of each command on Windows 11 Pro 10.0.26300 on an AMD Ryzen 9 7900X.

## Lint

This command checks the Rust code with clippy:

```text
cargo clippy --release --all-targets -- -D warnings
```

It reports no warnings and exits with code 0.

## Unit tests and the Pester suite

```text
cargo pwrs test --release
```

This command needs cargo-pwrs 1.2.0, which [Building From Source](Building-From-Source.md) installs. It does these steps:

1. It runs the Rust unit tests in `src/lib.rs`.
2. It builds the module.
3. It runs the Pester tests in `tests/Zstd.Tests.ps1`, first in PowerShell 7 and then in Windows PowerShell 5.1. The variable `PWRS_MODULE` gives the tests the path of the module folder.

cargo-pwrs downloads Pester 6.2.0 the first time, so you do not have to install it. To use another copy of Pester, set the variable `PWRS_PESTER_PATH` to its path. The command stops when a test fails in one of the hosts. These are the result lines of the run:

```text
test result: ok. 45 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 4.96s
Tests Passed: 100, Failed: 0, Skipped: 0, Inconclusive: 0, NotRun: 0
pwrs pester host=7.7.1 pester=6.2.0 passed=100 failed=0
Tests Passed: 100, Failed: 0, Skipped: 0, Inconclusive: 0, NotRun: 0
pwrs pester host=5.1.26100.10248 pester=6.2.0 passed=100 failed=0
pwrs: surface check: every cmdlet ran, every pipeline parameter took a record, every ShouldProcess cmdlet called should_process
```

Four of the Pester tests stop a command while it runs. They stop `Compress-Zstd` on a file, `Compress-Zstd -Force` on a destination that exists, `Expand-Zstd` on a file, and `New-ZstdDictionary` while it trains. Each test checks that no partial output is left. The test with `-Force` also checks that the old file has not changed. Another test searches every file of the module for paths of the computer that built it.

## The large-file check

```text
.\tests\LargeFile.Gate.ps1 -Module .\target\pwrs\Zstd -Work <folder>
```

The script makes a 5 GiB file from the files under `C:\Windows\System32`, and a second file from its first 1 GiB. It compresses and expands both files in Windows PowerShell 5.1 and in PowerShell 7, at level 3 on the calling thread and at level 19 with 8 worker threads. Each command runs in its own process. The script checks two things:

- Every expanded file is identical to its source.
- For 5 GiB, a command commits less than 1.5 times as much memory as for 1 GiB. Committed memory is memory that Windows must keep in RAM or in the page file.

The script also records the largest working set of each command. It does not check that number, because the pages of a mapped file are part of the working set while they are in use.

The `-Work` folder needs up to about 14 GB of free space. The script removes its files when it finishes, and exits with code 1 if a check fails. To run a part of the test, use `-HostName powershell` or `-HostName pwsh` for one host, and `-CaseLevel 3` or `-CaseLevel 19` for one level. The last line, such as `GATE cases=4 failures=0`, gives the number of cases that ran. These are the lines of all four cases, which were run one at a time. Each run ended with `GATE cases=1 failures=0`:

```text
CASE host=powershell level=3 threads=0 identical=True bounded=True input_growth=5.00 compress_commit_growth=1.135 expand_commit_growth=0.995
CASE host=powershell level=19 threads=8 identical=True bounded=True input_growth=5.00 compress_commit_growth=1.006 expand_commit_growth=0.995
CASE host=pwsh level=3 threads=0 identical=True bounded=True input_growth=5.00 compress_commit_growth=1.201 expand_commit_growth=0.900
CASE host=pwsh level=19 threads=8 identical=True bounded=True input_growth=5.00 compress_commit_growth=1.004 expand_commit_growth=0.908
```

[Streaming And Memory](Streaming-And-Memory.md) shows how much memory each command committed.

## In CI

`.github/workflows/ci.yml` runs for every push to a branch other than main and for every pull request, on a `windows-latest` runner and on a `windows-11-arm` runner. It does these steps:

1. It installs Rust 1.101.0 and cargo-pwrs 1.2.0. On the x64 runner, it also adds LLVM's `clang-cl` to `PATH`.
2. It checks that the committed `Cargo.lock` contains every dependency.
3. It runs clippy, and a warning is an error.
4. It runs `cargo pwrs test --release`.
5. It checks that the build did not change `Cargo.lock`.
6. It uploads the module folder that it built and tested.

The `win-arm64` library in the package on the PowerShell Gallery comes from the `windows-11-arm` job, which built and tested it from the released files.
