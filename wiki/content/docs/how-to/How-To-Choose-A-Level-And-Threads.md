---
title: How To Choose A Level And Threads
weight: 6
---

This page shows how `-Level` and `-Threads` change the output of `Compress-Zstd`, and how `-MaxMemory` limits the number of threads. Source: `src/lib.rs`, `Settings`, `compress`, `compress_stable`, `fit` and `report_fit`.

`-Level` is a number from 1 to 22. The default is 3, which is also libzstd's own default. At a higher level, libzstd searches harder for repeated data, which takes more time and more memory. [Streaming And Memory](Streaming-And-Memory.md) gives the memory and the speed measured at levels 3 and 19 on a 5 GiB file.

`-Threads` is a number from 0 to 256. The default is 0. The cmdlet then compresses on the thread it runs on, which these pages call the calling thread. With 1 or more, libzstd starts that many worker threads, and they do the compression.

The examples were run in order in PowerShell 7.7.1 and in Windows PowerShell 5.1. Both printed the output shown.

## Sizes by level

These commands make a log of 20000 lines:

```powershell
$random = [System.Random]::new(42)
$words = -split 'GET POST PUT DELETE /api/users /api/orders /api/items /login /health 200 201 204 304 400 404 500'
1..20000 | ForEach-Object {
    '12:{0:d2}:{1:d2} {2} {3} {4} {5}ms' -f ($_ % 60), ($_ * 7 % 60), $words[$random.Next(0, 4)], $words[$random.Next(4, 9)], $words[$random.Next(9, 16)], $random.Next(1, 900)
} | Set-Content -Path .\app.log
[byte[]] $log = [System.IO.File]::ReadAllBytes("$PWD\app.log")
$log.Length
```

```text
693509
```

This example compresses the log at eight levels:

```powershell
foreach ($level in 1, 3, 6, 9, 12, 15, 19, 22) {
    [pscustomobject]@{ Level = $level; Bytes = (Compress-Zstd -InputObject $log -Level $level).Length }
}
```

```text
Level  Bytes
-----  -----
    1 147471
    3 140990
    6 130753
    9 122105
   12 115608
   15 101429
   19  92214
   22  92214
```

For this file, level 22 gives the same size as level 19. The sizes depend on the data, so test the levels on your own files.

## Worker threads

For this file, the output is the same on the calling thread and with 1, 2 and 8 worker threads. The last column shows the first 16 hex digits of each frame's SHA-256 hash:

```powershell
function Get-Sha256([byte[]] $Bytes) {
    (Get-FileHash -InputStream ([System.IO.MemoryStream]::new($Bytes)) -Algorithm SHA256).Hash.Substring(0, 16)
}
foreach ($threads in 0, 1, 2, 8) {
    $frame = Compress-Zstd -InputObject $log -Level 19 -Threads $threads
    [pscustomobject]@{ Threads = $threads; Bytes = $frame.Length; Sha256 = Get-Sha256 $frame }
}
```

```text
Threads Bytes Sha256
------- ----- ------
      0 92214 D886A68EF95CEDC3
      1 92214 D886A68EF95CEDC3
      2 92214 D886A68EF95CEDC3
      8 92214 D886A68EF95CEDC3
```

With worker threads, libzstd splits a larger input into parts and compresses several parts at the same time. libzstd calls each part a job. This example joins 20 copies of the log into 14 MB of data. At level 3 that is several jobs:

```powershell
$buffer = [System.IO.MemoryStream]::new()
foreach ($copy in 1..20) { $buffer.Write($log, 0, $log.Length) }
[byte[]] $big = $buffer.ToArray()
$big.Length
foreach ($threads in 0, 1, 2, 8) {
    $frame = Compress-Zstd -InputObject $big -Threads $threads
    [pscustomobject]@{ Threads = $threads; Bytes = $frame.Length; Sha256 = Get-Sha256 $frame }
}
```

```text
13870180

Threads  Bytes Sha256
-------  ----- ------
      0 142266 7692D2043EFE1DB7
      1 229005 BDE792736B7CEB73
      2 229005 BDE792736B7CEB73
      8 229005 BDE792736B7CEB73
```

The number of worker threads did not change the output: 1, 2 and 8 workers wrote identical frames. A test with two inputs of 128 MiB gave the same result for 1, 2, 8 and 24 workers at levels 3 and 19. A test with the first 32 MiB of those inputs gave the same result at level 22.

The calling thread wrote a smaller frame than the workers did. This data repeats every 693509 bytes. The calling thread can refer back to the copy before the one it is compressing. A job can refer back to only a small part of the data before it, so it finds fewer repeats. All of these frames expand to the same bytes.

Worker threads also need more memory. On a 1 GiB file, `-Threads 8` at level 19 committed about 1.4 GB, and level 3 on the calling thread committed 2 to 8 MB. Committed memory is memory that Windows must keep in RAM or in the page file. Both numbers leave out what PowerShell itself had committed. [Streaming And Memory](Streaming-And-Memory.md) describes the measurement.

## Worker threads within a memory budget

With `-MaxMemory`, the cmdlet estimates the memory before it starts to compress, and uses as many of the worker threads as fit. libzstd allocates the input buffers of all its workers when it starts. Their size depends on the level and on the number of workers, and not on the size of the input. Workers at a high level therefore need a lot of memory even for a small input. `-Verbose` shows the level, the number of worker threads and the estimate:

```powershell
Compress-Zstd -InputObject $big -Level 19 -Threads 8 -MaxMemory 1TB -Verbose 4>&1 |
    Where-Object { $_ -is [System.Management.Automation.VerboseRecord] } | ForEach-Object Message
```

```text
Within -MaxMemory of 1099511627776 bytes: level 19 with 8 worker threads. Estimated memory: 500564126 bytes, plus twice its result of at most 13924360 bytes.
Compressed 13870180 bytes to 93325 bytes at level 19 with 8 worker threads.
```

The estimate for 8 workers at level 19 is about 500 MB for an input of 14 MB. Most of that is libzstd's input buffers.

If the worker threads do not all fit, the cmdlet uses fewer of them and writes a warning. The warning gives both numbers of threads, the budget and the estimate. `-WarningVariable` collects the warning, even with `-WarningAction SilentlyContinue`:

```powershell
$frame = Compress-Zstd -InputObject $big -Level 19 -Threads 8 -MaxMemory 400MB -WarningVariable warned -WarningAction SilentlyContinue
$warned.Message
$frame.Length
```

```text
Compressing the input with 4 worker threads instead of 8, because more do not fit -MaxMemory of 419430400 bytes. Estimated memory: 362152094 bytes, plus twice its result of at most 13924360 bytes.
93325
```

The frame from 4 workers is 93325 bytes, the same size as the frame from 8.

If not even one worker fits, or the calling thread does not fit, the cmdlet writes the error `ZstdBudgetTooSmall`. The [Compress-Zstd reference](Compress-Zstd.md) shows an example.

## Out of range

PowerShell checks the value of `-Threads` before the cmdlet runs. A value over 256 is an error:

```powershell
try {
    Compress-Zstd -InputObject $log -Threads 257
} catch {
    $_.FullyQualifiedErrorId
}
```

```text
ParameterArgumentValidationError,Pwrs.Modules.Zstd.CompressZstdCommand
```
