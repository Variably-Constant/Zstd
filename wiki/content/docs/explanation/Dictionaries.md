---
title: Dictionaries
weight: 4
---

This page explains what a dictionary is, which two kinds the module accepts, and how a frame records the dictionary it needs. Source: `src/lib.rs`, `Dictionary`, `given_dictionary`, `refusal` and `NewZstdDictionary`.

## What a dictionary does

zstd makes data smaller by finding parts that repeat. It writes a repeated part as a reference to the earlier copy. At the start of an input there is no earlier data. A small input, such as a few hundred bytes of JSON, therefore has few repeats and becomes only a little smaller.

A dictionary is extra data that is available from the start. The compressor can refer to it from the first byte. The expander needs the same dictionary, because the references point into it. A dictionary trained from samples contains what the samples have in common, such as field names and repeated values.

The examples were run in order in PowerShell 7.7.1 and in Windows PowerShell 5.1. Both printed the same text with different line breaks. These commands make 300 small JSON files and train a dictionary from them:

```powershell
New-Item -ItemType Directory -Path .\samples | Out-Null
foreach ($i in 1..300) {
    $role = ('reader', 'writer', 'admin')[$i % 3]
    $active = ($i % 2 -eq 0).ToString().ToLower()
    '{{"id":{0},"name":"user{0}","email":"user{0}@example.com","role":"{1}","active":{2},"quota":{3}}}' -f $i, $role, $active, ($i * 37 % 1000) |
        Set-Content -Path ".\samples\user$i.json"
}
New-ZstdDictionary -Path .\samples\*.json -DestinationPath .\users.dict -Verbose
```

```text
VERBOSE: Performing the operation "New Dictionary" on target "Destination: C:\Temp\zstd-docs\users.dict".
VERBOSE: Training a dictionary of at most 112640 bytes from 300 samples of 30002 bytes in all.
VERBOSE: Wrote dictionary 1027205458, 21971 bytes, to 'C:\Temp\zstd-docs\users.dict'.
```

## Two kinds

The module accepts two kinds of dictionary. You can give either kind as a file with `-DictionaryPath`, or as bytes with `-Dictionary`. The first bytes of the dictionary show which kind it is.

The first kind is a dictionary in zstd's format. `New-ZstdDictionary` writes this kind. It begins with a fixed number, `0xEC30A437`, which is called the magic number and marks the format. A four-byte id follows. Both are stored with the lowest byte first. After the id come tables that prepare libzstd for this kind of data, and then the content that frames can refer to:

```powershell
[byte[]] $dictionary = [System.IO.File]::ReadAllBytes("$PWD\users.dict")
[System.BitConverter]::ToString($dictionary, 0, 4)
[System.BitConverter]::ToUInt32($dictionary, 4)
```

```text
37-A4-30-EC
1027205458
```

The second kind is raw content, which is any other data. A frame can refer to it as if it came just before the input. Raw content has no id and no tables.

## A frame names its dictionary

When a frame is compressed with a dictionary in zstd's format, the header at the start of the frame records the dictionary's id. The fifth byte of the header is the descriptor byte, which shows which fields follow. In this frame it is `27`, which means that a four-byte dictionary id follows. The id is `52 E9 39 3D`. Read with the lowest byte first, that is 1027205458:

```powershell
[byte[]] $one = [System.IO.File]::ReadAllBytes("$PWD\samples\user42.json")
[byte[]] $frame = Compress-Zstd -InputObject $one -Dictionary $dictionary
[System.BitConverter]::ToString($frame, 0, 10)
```

```text
28-B5-2F-FD-27-52-E9-39-3D-62
```

When you expand the frame, this id is compared with the id of the dictionary you give. If the dictionary is missing or has a different id, `Expand-Zstd` writes the error `ZstdDictionaryMismatch`. The message gives the id that the frame needs:

```powershell
Expand-Zstd -InputObject $frame -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.Exception.Message
```

```text
Cannot expand the input: a frame in it needs dictionary 1027205458, and no dictionary was given.
```

A frame compressed with raw content records no id, so nothing in the frame shows that a dictionary was used. Without the raw content, the references in the frame point to data that is not there, and libzstd reports that the data is corrupt:

```powershell
[byte[]] $raw = [System.Text.Encoding]::UTF8.GetBytes('{"id":0,"name":"user0","email":"user0@example.com","role":"reader","active":true,"quota":0}')
[byte[]] $withRaw = Compress-Zstd -InputObject $one -Dictionary $raw
[System.BitConverter]::ToString($withRaw, 0, 6)
Expand-Zstd -InputObject $withRaw -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.Exception.Message
```

```text
28-B5-2F-FD-24-62
Cannot expand the input: it is not valid zstd data (Data corruption detected).
```

The descriptor byte of this frame is `24`. It means that no dictionary id follows.

## What each saves

This table shows the size of one JSON file. It also shows the compressed size without a dictionary, with one similar JSON text as raw content, and with the trained dictionary:

```powershell
[pscustomobject]@{
    Record         = $one.Length
    Plain          = (Compress-Zstd -InputObject $one).Length
    RawContent     = $withRaw.Length
    Trained        = $frame.Length
}
```

```text
Record Plain RawContent Trained
------ ----- ---------- -------
    98    96         42      44
```

The frame made with raw content is the smallest here, for two reasons. The JSON text used as raw content is nearly the same as the file, and the frame has no four-byte id. The trained dictionary works for all the files. All 300 files compress to 12241 bytes with it, and to 29675 bytes without it, as [How To Use A Dictionary](How-To-Use-A-Dictionary.md) shows.

## Checked before use

The cmdlets check a dictionary in zstd's format before they read any input. libzstd loads the dictionary, compresses an empty input with it, and expands an empty frame with it. If libzstd cannot read the dictionary's tables, the cmdlet writes the error `ZstdDictionaryInvalid` and does nothing more. Raw content has no tables, so there is nothing to check. [How To Use A Dictionary](How-To-Use-A-Dictionary.md) shows this error and the error for a wrong dictionary.
