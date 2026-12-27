---
title: Streaming And Memory
weight: 2
---

This page explains how the cmdlets read and write files, bytes and samples, how much memory that uses, and how `-MaxMemory` limits the memory. Source: `src/lib.rs`, `compress_stable`, `expand_mapped`, `expand_whole`, `expand_direct`, `direct_fits`, `go_on_from`, `compress`, `expand`, `map_input`, `write_through_temporary`, `write_mapped_through_temporary`, `CompressZstd::compress_file`, `ExpandZstd::expand_file`, `fitting`, `calling_thread_estimate`, `workers_estimate`, `page_tables`, `in_place_needs`, `Compression`, `Expansion` and `Samples`; `tests/LargeFile.Gate.ps1` for the measurements.

This page uses these terms:

- A mebibyte (MiB) is 1048576 bytes, and a gibibyte (GiB) is 1024 mebibytes. A megabyte (MB) is 1000000 bytes.
- Committed memory is memory that Windows must keep in RAM or in the page file. It is the memory that `-MaxMemory` limits.
- The working set of a process is the part of its memory that is in RAM at the moment.
- The window is the most recent part of the data, which libzstd keeps in memory. libzstd copies repeated parts from it when it expands a frame.
- The calling thread is the thread that the cmdlet runs on. Worker threads are the extra threads that libzstd starts when you use `-Threads`.

## Files are mapped into memory

`Compress-Zstd` maps a file into memory. The program can then read the file as if it were in memory, and Windows loads each part from the disk when it is needed. The cmdlet gives libzstd one more mebibyte of the file at a time. On the calling thread, libzstd reads the mapped file directly and needs no input buffer. Worker threads copy their input into buffers of their own. The output is written one mebibyte at a time.

`Expand-Zstd` reads a file one mebibyte at a time, and libzstd keeps the window in memory. The header at the start of each frame gives the size of the window. A window can be too large for this: larger than 128 MiB or, with `-MaxMemory`, too large for the budget. The cmdlet then writes the file in place, if every frame in it records the size of its content. It adds up those sizes, makes a temporary file of that length, and maps both files into memory. libzstd writes straight into the mapped output and reads the earlier output from it, so it needs no extra memory for the window.

If Windows cannot map a file, `Compress-Zstd` reads it one mebibyte at a time instead and writes a verbose message. If a file has to be written in place but cannot be, `Expand-Zstd` writes an error. The sections below describe both cases.

Both cmdlets check whether the pipeline is stopping before each mebibyte of input. If you press Ctrl+C, or a script calls `PowerShell.Stop()`, the cmdlet stops at the next mebibyte.

A mapped file uses memory in two ways:

- The pages of the file are part of the working set while they are in use. They are not committed memory, because Windows can remove them from RAM and read them from the file again.
- The page tables are committed memory. Windows uses them to find the pages of the file. They need 4 KiB for each 2 MiB of the file, which is 1/512 of its size.

When you compress a large file, or write one in place, the working set therefore grows with the file. The committed memory grows only by the page tables. The level and the worker threads need memory in addition to that.

## Output goes through a temporary file

Each output is written to a temporary file first. The temporary file is in the same folder as the destination, so at the end it only has to be renamed. The cmdlet renames it when the output is complete. For `Expand-Zstd`, that is when every frame has been expanded and its checksum matches. A file written in place is flushed to the disk before the rename. For a file written one mebibyte at a time, the cmdlet does not wait until Windows has written it to the disk.

If the command fails or is stopped, the cmdlet removes the temporary file. The destination is then as it was before the command. With `-Force`, this means that the old file is still there and has not changed. The Pester suite tests this. It stops both cmdlets in the middle of a file.

## Measured memory use

`tests/LargeFile.Gate.ps1` measured both cmdlets in both hosts. It used a 5 GiB file made from the files under `C:\Windows\System32`, and the first 1 GiB of that file. Each command ran in its own process, on Windows 11 Pro 10.0.26300 on an AMD Ryzen 9 7900X, while other programs were running. Every expanded file was identical to its source.

The table shows the most memory that each process committed, in MB. The memory that PowerShell had committed after it imported the module is not included. The number in parentheses is the largest working set of the process:

| Command | Windows PowerShell 5.1, 1 GiB | 5.1, 5 GiB | PowerShell 7.7, 1 GiB | 7.7, 5 GiB |
|---|---|---|---|---|
| `Compress-Zstd`, level 3, on the calling thread | 2.0 (1166) | 11.3 (5461) | 7.6 (1181) | 16.0 (5470) |
| `Expand-Zstd` of that output | 2.0 (95) | 2.1 (94) | 6.7 (115) | 3.7 (107) |
| `Compress-Zstd -Level 19 -Threads 8` | 1391.4 (2369) | 1399.7 (6742) | 1396.5 (2389) | 1401.3 (6759) |
| `Expand-Zstd` of that output | 8.2 (101) | 8.3 (101) | 10.7 (122) | 10.5 (113) |

At level 3 on the calling thread, compressing committed 2 to 8 MB for 1 GiB and 11 to 16 MB for 5 GiB. The page tables are the part that grows with the file, by 2 MB for each GiB. At level 19 with 8 worker threads, compressing committed about 1.4 GB for both sizes. The worker threads copy their input into buffers, and the size of the buffers depends on the level and on the number of workers. Expanding committed 2 to 7 MB for the level 3 output and 8 to 11 MB for the level 19 output, which has a window of 8 MiB. These numbers did not grow with the file.

The working set grew with the file only when compressing. For 5 GiB it was about 5.5 GB at level 3 and 6.8 GB at level 19, because the pages of a mapped file are part of it while they are in use. When expanding, it was 122 MB or less.

The level 3 output was 424.2 MB for 1 GiB and 1910.3 MB for 5 GiB. The level 19 output was 343.8 MB and 1536.5 MB. The source file was made again for each case from the current files under `C:\Windows\System32`, so the outputs in the two hosts differ by up to 0.1 MB.

### Speed of mapped files against 1 MiB reads

This test compared two modules. The first is this module, which compresses from a mapped file and expands one mebibyte at a time. The second read and wrote every file one mebibyte at a time. Both compiled libzstd with MSVC's cl.exe.

Each module compressed and expanded a 5 GiB file made as described above, at level 3 on the calling thread and at level 19 with 8 worker threads. The test had 7 rounds in each host. In each round, each module ran in its own process, and the order changed from round to round. It ran on Windows 11 Pro 10.0.26200 on an AMD Ryzen 9 7900X while other programs were running. The load from those programs was measured every 5 seconds. Its median was 4.7 busy cores in Windows PowerShell 5.1 and 6.2 to 7.5 in PowerShell 7.6. The highest single measurement was 23.

The table shows the median speed in MB of the file per second. A ratio is the speed of this module divided by the speed of the other module in the same round. The table shows the median of the 7 ratios, with the lowest and the highest in brackets:

| Command | 5.1, a mebibyte at a time | 5.1, this module | Ratio | 7.6, a mebibyte at a time | 7.6, this module | Ratio |
|---|---|---|---|---|---|---|
| `Compress-Zstd`, level 3, on the calling thread | 315.3 | 346.9 | 1.12 [0.91-1.65] | 320.8 | 354.9 | 1.08 [0.82-1.18] |
| `Expand-Zstd` of that output | 678.0 | 897.9 | 1.00 [0.52-2.50] | 903.8 | 902.0 | 0.98 [0.78-2.37] |
| `Compress-Zstd -Level 19 -Threads 8` | 25.7 | 24.3 | 0.97 [0.80-1.31] | 25.3 | 23.9 | 0.97 [0.86-1.08] |
| `Expand-Zstd` of that output | 571.2 | 501.5 | 1.07 [0.36-1.40] | 700.3 | 681.9 | 1.07 [0.79-1.83] |

On the calling thread, compressing from a mapped file was 8 to 12% faster by the median, and slower in some rounds. With worker threads there was no clear difference, because the workers copy their input in both modules. Expanding also showed no clear difference between the modules.

Another test compared two ways to expand a file: writing every file in place, and writing one mebibyte at a time. Writing in place was 29 to 43% slower. The flush to the disk before the rename caused 0.8 to 1.6 seconds of the difference. For this reason, the module writes a file in place only when a frame's window is too large for the other way.

## The memory budget

`-MaxMemory` is the most memory that a command may commit, in bytes. The smallest value is 1 MB. The cmdlets count this memory:

- The memory for libzstd, from libzstd's own estimates. For compression, it depends on the level, the number of worker threads and the size of the input. For expanding one mebibyte at a time, it depends on the window in the frame's header. For writing in place, or straight into a `byte[]`, it is a small fixed amount, because no window is needed.
- The dictionary, if you use one. The command keeps a copy of its bytes, and libzstd keeps a copy that it has prepared for use.
- The page tables of a mapped file. They need 4 KiB for each 2 MiB of the file, and 4 KiB more, because a map can start between two 2 MiB boundaries. If the page tables do not fit, the file is not mapped. `Compress-Zstd` then reads the file one mebibyte at a time and writes a verbose message. `Expand-Zstd` then does not write the file in place.
- The memory of the command itself. This is a buffer of one mebibyte for the input, another for the output, and 2 MiB for what PowerShell commits while the command runs. Each worker thread adds 1 MiB for its stack and its own data.
- The result, when you use `-InputObject`. It counts once when the input is a single `byte[]` and every frame in it records its content size, because libzstd then expands it straight into the `byte[]` that is returned. In all other cases it counts twice, because the cmdlet builds the result in memory first and then copies it into the `byte[]` that is returned.

One amount is not counted. Windows PowerShell 5.1 commits 3 to 4 MB by itself about 10 seconds after its process starts, even when it runs no command. If a command runs at that moment in a new session, the process commits that much more than the estimate.

`Compress-Zstd` compares the estimate with the budget before it starts to compress:

- If the worker threads do not all fit, it uses fewer of them and writes a warning.
- If not even one worker fits, or the calling thread does not fit, it writes the error `ZstdBudgetTooSmall`.
- For a single `byte[]`, it counts the largest size that the frame can have. libzstd calculates that size from the length of the input.
- If the pipeline sends more than one object, the size of the frame is not known in advance. If the frame becomes too large for the budget, the command stops with the error `ZstdBudgetTooSmall`.
- A file is mapped only if its page tables fit the budget together with the calling thread or at least one worker. Otherwise the cmdlet makes the estimate again for reading the file one mebibyte at a time. If that does not fit either, the message of `ZstdBudgetTooSmall` gives the smaller of the two estimates.

`Expand-Zstd` checks each frame before libzstd expands it:

- For a file that is expanded one mebibyte at a time, it checks the memory for the frame's window. If the window does not fit, it writes the file in place. For that, every frame in the file must record its content size, and the page tables of both files must fit the budget. If the file cannot be written in place, the cmdlet writes the error `ZstdWindowTooLarge`.
- For a single `byte[]` in which every frame records its content size, it checks the size of the result once, before any of it is expanded. If the result does not fit, it writes the error `ZstdBudgetTooSmall`. The window can have any size up to 2 GiB, because libzstd does not keep one here.
- For all other bytes, it checks each frame when the frame arrives. If the window does not fit, it writes the error `ZstdWindowTooLarge`. If the header records a content size that does not fit, it writes the error `ZstdBudgetTooSmall`. If the result becomes too large for the budget while it is built, the command stops with the same error.

The dictionary is counted in all of these cases.

### How accurate the estimates are

This test compared the estimates with the memory that `Compress-Zstd` committed. Each case compressed the start of a 5 GiB file made as described above, in a new process in each host. `-MaxMemory` had its largest value, so the verbose stream showed the estimate and nothing was limited. Each command started 12 seconds after its process, when Windows PowerShell 5.1 had already committed its own 3 to 4 MB. The process read its committed memory before the command. After the command, it read the highest value that Windows had recorded for it. It did nothing else during the command.

The module compiled libzstd with clang-cl. The test ran on Windows 11 Pro 10.0.26200 on an AMD Ryzen 9 7900X. Other programs kept the processors 7 to 83% busy at the start of the cases. The table shows MB. The measured numbers are the highest committed memory, without the memory that PowerShell had committed before the command:

| Level | Worker threads | Input | Estimate | Measured, 5.1 | Measured, 7.6 |
|---|---|---|---|---|---|
| 3 | 0 | 64 MiB | 5.8 | 2.6 | 1.6 |
| 3 | 1 | 64 MiB | 73.9 | 44.6 | 43.7 |
| 3 | 8 | 64 MiB | 182.8 | 141.4 | 140.7 |
| 3 | 24 | 192 MiB | 489.6 | 278.3 | 316.7 |
| 19 | 0 | 64 MiB | 89.7 | 86.7 | 86.2 |
| 19 | 1 | 64 MiB | 292.2 | 254.8 | 254.4 |
| 19 | 8 | 256 MiB | 1333.3 | 1324.9 | 1324.7 |
| 19 | 24 | 768 MiB | 3790.1 | 3685.1 | 3770.6 |
| 22 | 0 | 128 MiB | 744.2 | 742.6 | 742.0 |
| 22 | 1 | 512 MiB | 3700.8 | 3636.6 | 3635.5 |
| 22 | 8 | 4 GiB | 17832.8 | 17317.5 | 17308.2 |
| 22 | 24 | 5 GiB | 29401.4 | 28757.9 | 28756.1 |

These numbers were measured with version 0.2.0, which contains libzstd 1.5.7. libzstd 1.6.0 gives the same estimates to within 64 bytes. That was checked for 64 MiB at levels 3, 19 and 22 with 0, 1 and 8 worker threads. The 5 GiB row was measured with version 0.1.0, from the start of its process. Version 0.1.0 also contains libzstd 1.5.7 and gives the same estimates. The other level 22 rows of the two versions differ by 0.15% at most.

The measured memory was always less than the estimate. It was 87 to 99.8% of the estimate at levels 19 and 22, and 28 to 77% at level 3. Each case ran once in each host. The two hosts differ by up to 85.5 MB for the same case, at level 19 with 24 worker threads. The estimates count the most memory that libzstd can use at one time, such as an output buffer for every job. They also count 4 MiB for the command itself, which is a large part of the smallest estimates.

## Window size when expanding

When `Expand-Zstd` expands a frame one mebibyte at a time, it needs memory for the window. The frame's header gives the size of the window. Without `-MaxMemory`, the largest window is 128 MiB, which is libzstd's own limit. This is enough for all frames that this module writes, because its largest window is 128 MiB, at level 22. With `-MaxMemory`, the largest window is the largest one that fits the budget, up to 2 GiB. libzstd cannot expand a frame with a window over 2 GiB.

A file with a larger window is written in place when every frame in it records its content size. No memory is then needed for the window. Otherwise the cmdlet writes the error `ZstdWindowTooLarge`, and without `-MaxMemory` the message gives a value of `-MaxMemory` that is enough. Bytes whose frames record their content size are expanded straight into the `byte[]` that is returned, so they need no memory for the window either.

## Bytes stay in memory

With `-InputObject`, the input is one or more `byte[]` objects that are already in memory. The cmdlet builds the output in memory and returns it as one `byte[]` when the pipeline ends.

`Compress-Zstd` compresses a single `byte[]` in one piece and does not copy it. If the pipeline sends more than one object, the cmdlet passes each object to libzstd as it arrives, so the input is never collected in one array. The output is complete at the end. The cmdlet then copies it into the `byte[]` that it returns, so two copies are in memory at that moment. `-MaxMemory` counts both.

If every frame in the first `byte[]` records its content size, `Expand-Zstd` expands it straight into the result. PowerShell makes a `byte[]` of the right length, libzstd writes into it, and the cmdlet returns it. Only one copy of the result is then in memory. This is not possible when PowerShell cannot make an array of that length. It is also not possible when libzstd cannot add up the content sizes, for example because the data ends inside a frame. The cmdlet then passes the data to libzstd one mebibyte at a time and writes a verbose message with the reason.

If more objects follow the first one, the cmdlet copies the result so far. It then passes each object to libzstd as it arrives. From that point, `-MaxMemory` counts the result twice.

## Samples are read into memory

`New-ZstdDictionary` reads all samples into one buffer, because libzstd's trainer needs them in that form. The dictionary is also built in memory, with at most `-MaxSize` bytes. All samples together must have fewer than 4294967295 bytes. This cmdlet has no `-MaxMemory` parameter.
