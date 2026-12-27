---
title: How To Compress Bytes
weight: 3
---

This page shows how to compress and expand bytes in memory with the `-InputObject` parameter of `Compress-Zstd` and `Expand-Zstd`. Source: `src/lib.rs`, `CompressZstd::take_record` and `finish_piped`, `ExpandZstd::take_record` and `finish_piped`, `expand_whole`, and `Compression` and `Expansion`.

When you give a cmdlet bytes, it returns one `byte[]`, an array of bytes, when the pipeline ends. The result is kept in memory until then, and no file is written.

The examples were run in order in PowerShell 7.7.1 and in Windows PowerShell 5.1. Both printed the output shown.

## Text

`-InputObject` accepts a `byte[]`. To compress text, first convert it to bytes with a text encoding such as UTF-8. After you expand the bytes, convert them back to text:

```powershell
$text = 'The quick brown fox jumps over the lazy dog. ' * 20
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes($text))
'{0} bytes of text, {1} bytes compressed, as a {2}' -f $text.Length, $packed.Length, $packed.GetType().FullName
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packed)) -eq $text
```

```text
900 bytes of text, 68 bytes compressed, as a System.Byte[]
True
```

## Between bytes and files

Compressed files and compressed bytes have the same format. Both are zstd frames, and a frame is one complete piece of zstd data. You can compress bytes in memory, write the frame to a file, and expand the file:

```powershell
[System.IO.File]::WriteAllBytes("$PWD\hello.txt.zst", (Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('hello from bytes'))))
Expand-Zstd -Path .\hello.txt.zst
Get-Content .\hello.txt
```

```text
hello from bytes
```

You can also compress a file, read the compressed file as bytes, and expand the bytes:

```powershell
Set-Content -Path .\notes.txt -Value 'notes from a file'
Compress-Zstd -Path .\notes.txt
$expanded = Expand-Zstd -InputObject ([System.IO.File]::ReadAllBytes("$PWD\notes.txt.zst"))
[System.Text.Encoding]::UTF8.GetString($expanded).TrimEnd()
```

```text
notes from a file
```

## How the bytes arrive

PowerShell sends objects through the pipeline one at a time. This page calls each of them a record. When you pipe an array, PowerShell sends each element as a record of its own. So `$bytes | Compress-Zstd` sends one record for each byte, and each record arrives as a `byte[]` with one element. To send the whole array as one record, use `-InputObject $bytes`, or put a comma in front of the array: `, $bytes | Compress-Zstd`. The three commands below compress the same data. Their frames differ in size by one byte:

```powershell
[byte[]] $bytes = [System.Text.Encoding]::UTF8.GetBytes('abc' * 1000)
$whole = Compress-Zstd -InputObject $bytes
$piped = , $bytes | Compress-Zstd
$each = $bytes | Compress-Zstd
[pscustomobject]@{ Sent = '-InputObject $bytes'; Records = 1; FrameBytes = $whole.Length }
[pscustomobject]@{ Sent = ', $bytes | Compress-Zstd'; Records = 1; FrameBytes = $piped.Length }
[pscustomobject]@{ Sent = '$bytes | Compress-Zstd'; Records = $bytes.Length; FrameBytes = $each.Length }
```

```text
Sent                     Records FrameBytes
----                     ------- ----------
-InputObject $bytes            1         24
, $bytes | Compress-Zstd       1         24
$bytes | Compress-Zstd      3000         23
```

The frame made from 3000 records expands to the same 3000 bytes:

```powershell
(Expand-Zstd -InputObject $each).Length
```

```text
3000
```

A single record is compressed in one piece and is not copied. Its length is known before the work starts, so the header at the start of the frame records the content size. When there is more than one record, the cmdlet passes each record to libzstd as it arrives. The total length is not known when the frame starts, so the header has no content size. [Zstd Frames](Zstd-Frames.md) shows both headers.

If you pipe several arrays, the cmdlet joins them in order and writes one frame:

```powershell
$parts = [System.Text.Encoding]::UTF8.GetBytes('first part, '), [System.Text.Encoding]::UTF8.GetBytes('second part')
$frame = $parts | Compress-Zstd
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $frame))
```

```text
first part, second part
```

`Expand-Zstd` uses the content size when a frame records it. If every frame in the first record has one, the cmdlet makes a single `byte[]` of the final length. libzstd expands the data straight into that array, and the cmdlet returns it. In all other cases, the cmdlet passes each record to libzstd as it arrives and adds each piece of output to the result. Both ways return the same bytes.

## Seeing the sizes

`-Verbose` shows the size before and after. For compression, it also shows the level and the number of worker threads:

```powershell
$frame = Compress-Zstd -InputObject $bytes -Level 19 -Verbose
$back = Expand-Zstd -InputObject $frame -Verbose
```

```text
VERBOSE: Compressed 3000 bytes to 24 bytes at level 19 with 0 worker threads.
VERBOSE: Expanded 24 bytes to 3000 bytes.
```

## Empty input, numbers and text

An empty `byte[]` compresses to a frame with no content. That frame expands to an empty `byte[]`:

```powershell
$empty = Compress-Zstd -InputObject ([byte[]]::new(0))
$empty.Length
(Expand-Zstd -InputObject $empty).Length
```

```text
13
0
```

PowerShell converts each record to a `byte[]` before it passes the record to the cmdlet. A number from 0 to 255 becomes a `byte[]` with one element:

```powershell
$small = 1, 2, 3 | Compress-Zstd
(Expand-Zstd -InputObject $small) -join ','
```

```text
1,2,3
```

PowerShell cannot convert text to a `byte[]`. For such a record, PowerShell writes its own error, `InputObjectNotBound`, and does not pass the record to the cmdlet. The other records in the pipeline are still compressed. If no record at all is passed to a cmdlet, the cmdlet writes no output and no error.

```powershell
'text' | Compress-Zstd -ErrorVariable refused -ErrorAction SilentlyContinue
$refused.FullyQualifiedErrorId
```

```text
InputObjectNotBound,Pwrs.Modules.Zstd.CompressZstdCommand
```

PowerShell does pass a `$null` record to the cmdlet. The cmdlet writes the error `ZstdNoInput` for it and continues with the other records:

```powershell
$joined = ([byte[]] (1, 2)), $null, ([byte[]] (3)) | Compress-Zstd -ErrorVariable refused -ErrorAction SilentlyContinue
$refused.FullyQualifiedErrorId
(Expand-Zstd -InputObject $joined) -join ','
```

```text
ZstdNoInput,Pwrs.Modules.Zstd.CompressZstdCommand
1,2,3
```

## Several frames

The input of `Expand-Zstd` can contain several frames. The cmdlet expands them in order into one `byte[]`:

```powershell
$frames = (Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('one '))) + (Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('two')))
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject ([byte[]] $frames)))
```

```text
one two
```

## -WhatIf and bytes

`-WhatIf` and `-Confirm` apply when a cmdlet writes files. With bytes, no file is written, so `-WhatIf` has no effect and the frame is still returned:

```powershell
$whatIf = Compress-Zstd -InputObject $bytes -WhatIf
$whatIf.Length
```

```text
24
```

The [Compress-Zstd](Compress-Zstd.md) and [Expand-Zstd](Expand-Zstd.md) references describe every parameter and show which ones you can use with `-InputObject`.
