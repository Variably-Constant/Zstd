---
title: How To Handle Errors
weight: 5
---

This page shows what an error from the module contains. It also shows how a script can collect errors, stop at the first one, or handle one kind of error. Source: `src/lib.rs`, the functions that build error records, among them `failed`, `open_input`, `input_error`, `output_error`, `matched_files`, `check_destination`, `destination`, `dictionary_refused` and `training_failed`.

Each error has an id and a category. The [Error Reference](Error-Reference.md) lists them. If one file fails, the command writes an error record and continues with the next file. PowerShell calls this a non-terminating error. If the dictionary cannot be loaded, the command writes one error before it reads any input, and then does nothing more.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths.

## Collecting errors and continuing

`-ErrorVariable` puts the command's error records in a variable. `-ErrorAction SilentlyContinue` stops PowerShell from showing them. In this example, one of three files is missing, and the other two are compressed:

```powershell
New-Item -ItemType Directory -Path .\in, .\out | Out-Null
'alpha' | Set-Content -Path .\in\a.txt
'beta' | Set-Content -Path .\in\b.txt
Compress-Zstd -Path .\in\a.txt, .\in\missing.txt, .\in\b.txt -DestinationPath .\out -PassThru -ErrorVariable failed -ErrorAction SilentlyContinue | Select-Object Name, Length
$failed.Count
```

```text
Name      Length
----      ------
a.txt.zst     20
b.txt.zst     19
1
```

## What an error record contains

The id is the first part of `FullyQualifiedErrorId`. `TargetObject` is the path of the file that the error is about. It is empty for an error about bytes:

```powershell
$failed[0] | Select-Object FullyQualifiedErrorId, CategoryInfo, TargetObject, @{ Name = 'Message'; Expression = { $_.Exception.Message } } | Format-List
```

```text
FullyQualifiedErrorId : ZstdInputNotFound,Pwrs.Modules.Zstd.CompressZstdCommand
CategoryInfo          : ObjectNotFound: (.\in\missing.txt:String) [Compress-Zstd], ItemNotFoundException
TargetObject          : .\in\missing.txt
Message               : Cannot find '.\in\missing.txt'.
```

## Catching an error by its type

Each kind of error has its own .NET exception type. A `catch` that names a type runs only for errors of that type. The [Error Reference](Error-Reference.md#exception-types) lists the types:

```powershell
try {
    Expand-Zstd -Path .\out\missing.zst -ErrorAction Stop
} catch [System.Management.Automation.ItemNotFoundException] {
    'no such file: ' + $_.TargetObject
} catch [System.IO.InvalidDataException] {
    'damaged: ' + $_.TargetObject
}
```

```text
no such file: .\out\missing.zst
```

## Stopping on the first error

With `-ErrorAction Stop`, the first error becomes an exception. Use `try` and `catch` to handle it:

```powershell
try {
    Compress-Zstd -Path .\in\a.txt -DestinationPath .\out -ErrorAction Stop
    'this line does not run'
} catch {
    $_.FullyQualifiedErrorId
    "$($_.CategoryInfo.Category)"
    $_.Exception.Message
}
```

```text
ZstdDestinationExists,Pwrs.Modules.Zstd.CompressZstdCommand
ResourceExists
'C:\Temp\zstd-docs\out\a.txt.zst' already exists. Use -Force to replace it.
```

## Acting on the error id

A script can test the error id to find out what went wrong. This example prints a line for each compressed file that already exists, and raises any other error again:

```powershell
'gamma' | Set-Content -Path .\in\c.txt
Compress-Zstd -Path .\in\*.txt -DestinationPath .\out -PassThru -ErrorVariable failed -ErrorAction SilentlyContinue | Select-Object Name, Length
foreach ($record in $failed) {
    switch -Wildcard ($record.FullyQualifiedErrorId) {
        'ZstdDestinationExists,*' { 'kept the existing ' + $record.TargetObject }
        default { throw $record }
    }
}
```

```text
Name      Length
----      ------
c.txt.zst     20
kept the existing C:\Temp\zstd-docs\out\a.txt.zst
kept the existing C:\Temp\zstd-docs\out\b.txt.zst
```

## Errors from parameter binding

PowerShell checks the arguments before the cmdlet runs. It checks each value against its allowed range, and it checks that the parameters may be used together. An error from these checks has one of PowerShell's own ids. A value outside its range ends the command:

```powershell
try {
    Compress-Zstd -Path .\in\a.txt -Level 23
} catch {
    $_.FullyQualifiedErrorId
    $_.Exception.Message
}
```

```text
ParameterArgumentValidationError,Pwrs.Modules.Zstd.CompressZstdCommand
Cannot validate argument on parameter 'Level'. The 23 argument is greater than the maximum allowed range of 22. Supply an argument that is less than or equal to 22 and then try the command again.
```

PowerShell converts each object in the pipeline to a `byte[]`. If it cannot convert one, it writes the error `InputObjectNotBound` and skips that object. The cmdlet still gets the others:

```powershell
$output = 'text', ([byte[]] (1, 2, 3)) | Compress-Zstd -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
(Expand-Zstd -InputObject $output) -join ','
```

```text
InputObjectNotBound,Pwrs.Modules.Zstd.CompressZstdCommand
1,2,3
```

Some parameters cannot be used together, such as `-InputObject` with `-DestinationPath`, or `-Dictionary` with `-DictionaryPath`. A command that uses both ends with the error `AmbiguousParameterSet`.
