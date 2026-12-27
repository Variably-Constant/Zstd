---
title: Error Reference
weight: 4
---

This page lists every error that the module can write. Source: `src/lib.rs`, the functions that build error records: `failed`, `budget_too_small`, `unestimated`, `empty_input`, `open_input`, `input_error`, `output_error`, `provider_path`, `matched_files`, `named_default`, `destination`, `check_destination`, `write_through_temporary`, `write_mapped_through_temporary`, `dictionary_refused`, `dictionary_from_file`, `dictionary_from_bytes`, `training_failed`, `Samples::append`, `no_input`, `not_bytes` and `Settings::from_parameters`.

The error id is the first part of `FullyQualifiedErrorId`. The second part is the name of the cmdlet's class, as in `ZstdInvalidData,Pwrs.Modules.Zstd.ExpandZstdCommand`. For an error about a file, `TargetObject` is the path of the file. For an error about bytes, it is empty. [How To Handle Errors](How-To-Handle-Errors.md) shows how a script can handle errors.

Nearly all of these errors are non-terminating: the cmdlet writes the error, and the command continues. Only `ZstdInputNotBytes` ends the command. If a dictionary cannot be loaded, the cmdlet writes one error before it reads any input, and then does nothing more.

## Error ids

| Id | Category | Cmdlets | When |
|---|---|---|---|
| `ZstdInputNotFound` | ObjectNotFound | All three | There is no file with the name in `-Path`, `-LiteralPath` or `-DictionaryPath`, or no file matches the wildcards in `-Path`. |
| `ZstdInputIsDirectory` | InvalidArgument | All three | `-Path`, `-LiteralPath` or `-DictionaryPath` is the name of a folder. |
| `ZstdReadFailed` | ReadError, or the category of the I/O error, such as PermissionDenied | All three | An input cannot be opened or read, or a file became shorter after it was opened. |
| `ZstdPathNotResolved` | InvalidArgument | All three | PowerShell cannot resolve a path, for example because there is no such drive. Another cause is a value of `-LiteralPath`, `-DestinationPath` or `-DictionaryPath` that does not resolve to exactly one path. |
| `ZstdDestinationExists` | ResourceExists | All three | The destination file exists and `-Force` was not used. |
| `ZstdDestinationIsDirectory` | InvalidArgument | All three | A folder has the name of the output file. For `New-ZstdDictionary`, this includes a `-DestinationPath` that is a folder. |
| `ZstdDestinationReused` | InvalidOperation | `Compress-Zstd`, `Expand-Zstd` | `-DestinationPath` is the name of one file, and an earlier input of the command already uses it. |
| `ZstdNoDestination` | InvalidArgument | `Expand-Zstd` | The name of the input does not end in `.zst`, so the output has no default name. `-DestinationPath` is missing or is a folder. |
| `ZstdWriteFailed` | WriteError, or the category of the I/O error | All three | The output cannot be created, written or renamed. |
| `ZstdInvalidData` | InvalidData | `Expand-Zstd` | The input is empty, ends inside a frame, or is not zstd data. A checksum that does not match gives this error too, and so does a frame that records a content size that is not the size of its content. Data in a format from before zstd 1.0 is also not accepted. |
| `ZstdDictionaryMismatch` | InvalidArgument | `Expand-Zstd` | A frame records the id of a dictionary, and a different dictionary or none was given. |
| `ZstdDictionaryInvalid` | InvalidData | `Compress-Zstd`, `Expand-Zstd` | The dictionary begins with the magic number of zstd's dictionary format, but libzstd cannot read its tables. |
| `ZstdCompressFailed` | InvalidOperation | `Compress-Zstd` | libzstd reports an error, or the memory that it needs cannot be estimated. |
| `ZstdWindowTooLarge` | LimitsExceeded | `Expand-Zstd` | The window of a frame is over 128 MiB without `-MaxMemory`, or does not fit `-MaxMemory`. A file with such a frame is written in place when that is possible, and there is then no error. There is also no error for a first `byte[]` in which every frame records its content size, because no window is needed for it. |
| `ZstdBudgetTooSmall` | LimitsExceeded | `Compress-Zstd`, `Expand-Zstd` | `-MaxMemory` is too small. For `Compress-Zstd`, the calling thread or one worker thread does not fit. For `Expand-Zstd`, the dictionary does not fit. For bytes, the result does not fit. |
| `ZstdDictionaryTrainingFailed` | InvalidOperation | `New-ZstdDictionary` | libzstd cannot train a dictionary from the samples. For example, there are fewer than 7 samples, or fewer than 8 bytes in the first three quarters of them. |
| `ZstdNoInput` | InvalidArgument | `Compress-Zstd`, `Expand-Zstd` | An input object is `$null`, or there is no input, such as in a command with only `-Dictionary`. The cmdlet still uses the other objects in the pipeline. |
| `ZstdInputNotBytes` | InvalidType | `Compress-Zstd`, `Expand-Zstd` | The bytes of an input object cannot be read. PowerShell passes only `byte[]` objects to the cmdlet, so this error is not expected. |
| `ZstdOutOfMemory` | ResourceUnavailable | All three | There is not enough memory for the input, the output, a sample or a dictionary. |
| `ZstdThreadsInvalid` | InvalidArgument | `Compress-Zstd` | `-Threads` is not a number of threads. PowerShell accepts only 0 to 256, so this error is not expected. |

## Exception types

Each category has one .NET exception type. A `catch` block can name that type, as [How To Handle Errors](How-To-Handle-Errors.md#catching-an-error-by-its-type) shows:

| Category | Exception |
|---|---|
| ObjectNotFound | `System.Management.Automation.ItemNotFoundException` |
| PermissionDenied | `System.UnauthorizedAccessException` |
| ResourceExists, ReadError, WriteError | `System.IO.IOException` |
| InvalidData | `System.IO.InvalidDataException` |
| ResourceUnavailable | `System.OutOfMemoryException` |
| InvalidArgument, InvalidType | `System.ArgumentException` |
| InvalidOperation, LimitsExceeded | `System.InvalidOperationException` |

## Error messages

A message about a file contains its path. A message about bytes contains `the input` or `the output` instead. The parts in angle brackets, such as `<path>` and `<n>`, are different in each message. A reason from libzstd is libzstd's own text, such as `Restored data doesn't match checksum`.

| Id | Message |
|---|---|
| `ZstdInputNotFound` | `Cannot find '<path>'.` |
| `ZstdInputIsDirectory` | `'<path>' is a directory, and <parameter> takes a file.` |
| `ZstdReadFailed` | `Cannot read '<path>': <reason>` |
| `ZstdPathNotResolved` | `Cannot resolve '<path>': <reason>` |
| `ZstdPathNotResolved` | `'<path>' resolves to <n> paths, and one file is needed.` |
| `ZstdDestinationExists` | `'<path>' already exists. Use -Force to replace it.` |
| `ZstdDestinationIsDirectory` | `'<path>' is a directory, and -DestinationPath takes a file.` |
| `ZstdDestinationReused` | `No output was written for '<input>': -DestinationPath '<path>' is one file, and an earlier input of this command already uses it.` |
| `ZstdNoDestination` | `'<path>' does not end in .zst, so it has no default destination. Name one with -DestinationPath.` |
| `ZstdWriteFailed` | `Cannot write '<path>': <reason>` |
| `ZstdWriteFailed` | `'<path>' does not name a file.` |
| `ZstdInvalidData` | `Cannot expand '<path>': it is not valid zstd data (<reason>).` |
| `ZstdInvalidData` | `Cannot expand '<path>': it is empty, and zstd data contains at least one frame.` |
| `ZstdDictionaryMismatch` | `Cannot expand '<path>': a frame in it needs dictionary <id>, and no dictionary was given.` |
| `ZstdDictionaryMismatch` | `Cannot expand '<path>': a frame in it needs dictionary <id>, and dictionary <id> was given.` |
| `ZstdDictionaryMismatch` | `Cannot expand '<path>': a frame in it needs dictionary <id>, and the dictionary given is raw content, which has no id.` |
| `ZstdDictionaryInvalid` | `Cannot use '<path>' as a dictionary: it begins with zstd's dictionary magic number, but libzstd cannot read its tables (<reason>).` |
| `ZstdDictionaryInvalid` | `Cannot use the bytes given to -Dictionary as a dictionary: it begins with zstd's dictionary magic number, but libzstd cannot read its tables (<reason>).` |
| `ZstdCompressFailed` | `Cannot compress '<path>': libzstd reported <reason>` |
| `ZstdCompressFailed` | `Cannot estimate the memory compressing '<path>' takes: <reason>` |
| `ZstdWindowTooLarge` | `Cannot expand '<path>': a frame in it has a window of <n> bytes, and the largest window without -MaxMemory is 134217728 bytes. To expand it, use -MaxMemory with at least <n> bytes.` |
| `ZstdWindowTooLarge` | `Cannot expand '<path>': a frame in it has a window of <n> bytes and needs <n> bytes of memory to expand, more than -MaxMemory of <n> bytes.` |
| `ZstdWindowTooLarge` | `Cannot expand '<path>': a frame in it has a window of <n> bytes, more than libzstd can expand.` |
| `ZstdBudgetTooSmall` | `Cannot compress '<path>' within -MaxMemory of <n> bytes: at level <n> on the calling thread it needs about <n> bytes.` |
| `ZstdBudgetTooSmall` | `Cannot compress '<path>' within -MaxMemory of <n> bytes: at level <n> with one worker thread it needs about <n> bytes.` |
| `ZstdBudgetTooSmall` | `Cannot expand '<path>' within -MaxMemory of <n> bytes: expanding with this dictionary needs about <n> bytes before the first frame, <n> of them for the dictionary.` |
| `ZstdBudgetTooSmall` | `Cannot expand the input within -MaxMemory of <n> bytes: it needs about <n> bytes, <n> of them for its result.` |
| `ZstdBudgetTooSmall` | `Cannot expand the input within -MaxMemory of <n> bytes: its result is <n> bytes, and the largest result that fits is <n> bytes. Two copies of the result are in memory: the one being built and the byte[] that is returned.` |
| `ZstdBudgetTooSmall` | `Cannot <compress or expand> the input within -MaxMemory of <n> bytes: its result is larger than <n> bytes, the largest that fits. Two copies of the result are in memory: the one being built and the byte[] that is returned.` |
| `ZstdDictionaryTrainingFailed` | `Cannot train a dictionary from <n> samples of <n> bytes in all: libzstd reported '<reason>'. Its trainer needs at least 7 samples, with 8 bytes or more in the first three quarters of them, and refuses 4294967295 bytes or more in all.` |
| `ZstdDictionaryTrainingFailed` | `-MaxSize <n> is not a size in bytes: <reason>` |
| `ZstdNoInput` | `No bytes were given: -InputObject takes a byte[], from the pipeline or by name.` |
| `ZstdInputNotBytes` | `-InputObject takes a byte[], and this input is a <type>.` |
| `ZstdInputNotBytes` | `-InputObject takes a byte[], and the type of this input could not be read: <reason>` |
| `ZstdInputNotBytes` | `Cannot read this byte[]: <reason>` |
| `ZstdOutOfMemory` | `Cannot hold <what> in memory: <reason>` |
| `ZstdOutOfMemory` | `Cannot load <what> as a dictionary: <reason>` |
| `ZstdThreadsInvalid` | `-Threads <n> is not a thread count: <reason>` |

Some messages can contain more text:

- With a dictionary, the messages of `ZstdWindowTooLarge` and `ZstdBudgetTooSmall` also give the number of bytes for the dictionary.
- When `Compress-Zstd` compresses a single `byte[]`, the message of `ZstdBudgetTooSmall` also gives the number of bytes for the result, and explains that two copies of it are in memory.
- When the size of the result is not known, the first message of `ZstdWindowTooLarge` ends with `, plus twice the size of its result.`
- When the id in a frame cannot be read, the message of `ZstdDictionaryMismatch` contains `needs another dictionary` instead of the id.
- When the output cannot be written and the temporary file cannot be removed, the message also gives the path of that file: `The partial output '<path>' could not be removed: <reason>`.

A frame can record a content size that is not the size of its content. The reason in the message then depends on how the frame is expanded:

- If the recorded size is too large, and the frame is expanded straight into a `byte[]` or written in place, the reason is `a frame records a content size of <n> bytes and contains <n>`.
- If the recorded size is too large, and the frame is expanded one mebibyte at a time, the reason is libzstd's `Data corruption detected`.
- If the recorded size is too small, the reason is libzstd's `Destination buffer is too small` or `Data corruption detected`.

## Errors that come from PowerShell

PowerShell checks the arguments before the cmdlet runs. An error from these checks has one of PowerShell's own ids:

| Id | When |
|---|---|
| `AmbiguousParameterSet` | Two parameters cannot be used together, such as `-InputObject` with `-DestinationPath`, or `-Dictionary` with `-DictionaryPath`. The command does not run. |
| `InputObjectNotBound` | PowerShell cannot convert an object in the pipeline to a `byte[]`, such as text or a number over 255. The command continues with the next object. |
| `MissingMandatoryParameter` | The cmdlet was started without any input, in a host that cannot prompt for `-Path`. The command does not run. |
| `ParameterArgumentValidationError` | A value is outside the range of its parameter, such as `-Level 23`, `-Threads 257` or a `-MaxMemory` under 1MB, or a path is empty. The command does not run. |
