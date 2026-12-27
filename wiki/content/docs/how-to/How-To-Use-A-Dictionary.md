---
title: How To Use A Dictionary
weight: 4
---

This page shows how to train a dictionary from sample files, and how to compress and expand with it. Source: `src/lib.rs`, `NewZstdDictionary`, `Dictionary`, `given_dictionary` and `refusal`.

zstd makes data smaller by finding parts that repeat. A small file has few repeats, so it does not become much smaller on its own. A dictionary contains the parts that many files of one kind have in common. You train it from samples of those files. `Compress-Zstd` can then refer to the dictionary, and `Expand-Zstd` needs the same dictionary to expand the result. [Dictionaries](Dictionaries.md) explains the format and the ids.

The examples were run in order, in an empty folder, in PowerShell 7.7.1 and in Windows PowerShell 5.1. The output shown is from PowerShell 7.7. Windows PowerShell 5.1 printed the same text with different column widths and line breaks.

## Samples

These commands make 300 small JSON files:

```powershell
New-Item -ItemType Directory -Path .\samples | Out-Null
foreach ($i in 1..300) {
    $role = ('reader', 'writer', 'admin')[$i % 3]
    $active = ($i % 2 -eq 0).ToString().ToLower()
    '{{"id":{0},"name":"user{0}","email":"user{0}@example.com","role":"{1}","active":{2},"quota":{3}}}' -f $i, $role, $active, ($i * 37 % 1000) |
        Set-Content -Path ".\samples\user$i.json"
}
Get-Content .\samples\user42.json
```

```text
{"id":42,"name":"user42","email":"user42@example.com","role":"reader","active":true,"quota":554}
```

## Train

Each file in `-Path` is one sample. The dictionary is written to the file in `-DestinationPath`. `-MaxSize` sets its largest size in bytes, and the default is 112640:

```powershell
New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\users.dict -PassThru -Verbose | Select-Object Name, Length
```

```text
VERBOSE: Performing the operation "New Dictionary" on target "Destination: C:\Temp\zstd-docs\users.dict".
VERBOSE: Training a dictionary of at most 112640 bytes from 300 samples of 30002 bytes in all.
VERBOSE: Wrote dictionary 1027205458, 21971 bytes, to 'C:\Temp\zstd-docs\users.dict'.

Name       Length
----       ------
users.dict  21971
```

The number 1027205458 in the last verbose line is the dictionary's id. Every frame compressed with this dictionary records that id.

## What it saves

This example compresses one file without the dictionary and with it:

```powershell
[byte[]] $one = [System.IO.File]::ReadAllBytes("$PWD\samples\user42.json")
[pscustomobject]@{
    Record         = $one.Length
    Plain          = (Compress-Zstd -InputObject $one).Length
    WithDictionary = (Compress-Zstd -InputObject $one -DictionaryPath .\users.dict).Length
}
```

```text
Record Plain WithDictionary
------ ----- --------------
    98    96             44
```

## Files

Both cmdlets have the parameter `-DictionaryPath` for the dictionary file. They use its name exactly as you write it. This example compresses all 300 samples without the dictionary and with it, and then expands them with it:

```powershell
New-Item -ItemType Directory -Path .\plain, .\packed, .\unpacked | Out-Null
Compress-Zstd -Path .\samples\*.json -DestinationPath .\plain
Compress-Zstd -Path .\samples\*.json -DestinationPath .\packed -DictionaryPath .\users.dict
Expand-Zstd -Path .\packed\*.zst -DestinationPath .\unpacked -DictionaryPath .\users.dict
[pscustomobject]@{
    Files          = (Get-ChildItem .\unpacked).Count
    Samples        = [long] (Get-ChildItem .\samples | Measure-Object Length -Sum).Sum
    Plain          = [long] (Get-ChildItem .\plain | Measure-Object Length -Sum).Sum
    WithDictionary = [long] (Get-ChildItem .\packed | Measure-Object Length -Sum).Sum
}
```

```text
Files Samples Plain WithDictionary
----- ------- ----- --------------
  300   30002 29675          12241
```

This command counts the expanded files that are different from their originals. There are none:

```powershell
@(Get-ChildItem .\samples | Where-Object { (Get-FileHash $_.FullName).Hash -ne (Get-FileHash ".\unpacked\$($_.Name)").Hash }).Count
```

```text
0
```

This example compresses the same files the dictionary was trained from, so the result is better than you can expect for other files. Train from some of your files and use the dictionary for all of them.

## Bytes

`-Dictionary` accepts the dictionary as a `byte[]`. You can use it with files and with `-InputObject`:

```powershell
[byte[]] $dictionary = [System.IO.File]::ReadAllBytes("$PWD\users.dict")
$packed = Compress-Zstd -InputObject $one -Dictionary $dictionary
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packed -Dictionary $dictionary))
```

```text
{"id":42,"name":"user42","email":"user42@example.com","role":"reader","active":true,"quota":554}
```

## A missing or wrong dictionary

A frame that was compressed with a dictionary records the dictionary's id. If you expand it without that dictionary, the cmdlet writes the error `ZstdDictionaryMismatch`. The message gives the id that the frame needs:

```powershell
Expand-Zstd -InputObject $packed -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
```

```text
ZstdDictionaryMismatch,Pwrs.Modules.Zstd.ExpandZstdCommand
Cannot expand the input: a frame in it needs dictionary 1027205458, and no dictionary was given.
```

This example uses a different dictionary, trained from the same samples with a smaller `-MaxSize`. The message gives both ids:

```powershell
New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\small.dict -MaxSize 4096 -PassThru | Select-Object Name, Length
Expand-Zstd -InputObject $packed -DictionaryPath .\small.dict -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.Exception.Message
```

```text
Name       Length
----       ------
small.dict   4096
Cannot expand the input: a frame in it needs dictionary 1027205458, and dictionary 1389198831 was given.
```

## Any file as a raw content dictionary

You can use any file as a dictionary. If its bytes do not begin with the number that marks a zstd dictionary, they are used as raw content. `Compress-Zstd` can then refer to those bytes as if they came just before the data. Raw content has no id, so a frame made with it does not record one:

```powershell
[byte[]] $raw = [System.IO.File]::ReadAllBytes("$PWD\samples\user1.json")
$packedRaw = Compress-Zstd -InputObject $one -Dictionary $raw
$packedRaw.Length
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packedRaw -Dictionary $raw))
```

```text
54
{"id":42,"name":"user42","email":"user42@example.com","role":"reader","active":true,"quota":554}
```

## Samples piped to New-ZstdDictionary

You can pipe sample files from `Get-ChildItem`, as you can with the other two cmdlets:

```powershell
Get-ChildItem .\samples -Filter *.json | New-ZstdDictionary -DestinationPath .\piped.dict -PassThru | Select-Object Name, Length
```

```text
Name       Length
----       ------
piped.dict  21971
```

## When training or loading fails

libzstd builds the dictionary from the first three quarters of the samples and tests it on the rest. It needs at least 7 samples, with 8 bytes or more in those first three quarters. With less than that, the cmdlet writes the error `ZstdDictionaryTrainingFailed` and no file. The message contains libzstd's reason:

```powershell
New-ZstdDictionary -Path .\samples\user1.json, .\samples\user2.json -DestinationPath .\few.dict -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
Test-Path .\few.dict
```

```text
ZstdDictionaryTrainingFailed,Pwrs.Modules.Zstd.NewZstdDictionaryCommand
Cannot train a dictionary from 2 samples of 188 bytes in all: libzstd reported 'Src size is incorrect'. Its trainer needs at least 7 samples, with 8 bytes or more in the first three quarters of them, and refuses 4294967295 bytes or more in all.
False
```

A dictionary in zstd's format contains tables. libzstd reads them before the cmdlet reads any input. This example overwrites the tables in a copy of `users.dict`:

```powershell
[byte[]] $broken = $dictionary.Clone()
for ($i = 8; $i -lt 200; $i++) { $broken[$i] = 0xFF }
[System.IO.File]::WriteAllBytes("$PWD\broken.dict", $broken)
Compress-Zstd -InputObject $one -DictionaryPath .\broken.dict -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.FullyQualifiedErrorId
$failed.Exception.Message
```

```text
ZstdDictionaryInvalid,Pwrs.Modules.Zstd.CompressZstdCommand
Cannot use 'C:\Temp\zstd-docs\broken.dict' as a dictionary: it begins with zstd's dictionary magic number, but libzstd cannot read its tables (Dictionary is corrupted).
```

The command does nothing after this error. With files, it reads no input file and writes no output file.

You can use `-Dictionary` or `-DictionaryPath`, but not both in one command. PowerShell reports this before the cmdlet runs:

```powershell
try {
    Compress-Zstd -InputObject $one -Dictionary $raw -DictionaryPath .\users.dict
} catch {
    $_.FullyQualifiedErrorId
}
```

```text
AmbiguousParameterSet,Pwrs.Modules.Zstd.CompressZstdCommand
```

The [New-ZstdDictionary](New-ZstdDictionary.md), [Compress-Zstd](Compress-Zstd.md) and [Expand-Zstd](Expand-Zstd.md) references describe every parameter.
