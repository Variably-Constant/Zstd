---
title: Zstd Frames
weight: 3
aliases:
  - /docs/explanation/frames-and-records/
---

This page explains what a zstd frame contains, and how the input of a PowerShell pipeline becomes one frame. Source: `src/lib.rs`, `compress`, `Compression`, `CompressZstd::take_record` and `Expansion`; the frame format is RFC 8878, section 3.1.

## A frame

zstd data is one frame, or several frames one after another. Each frame begins with a header. The header starts with four fixed bytes, `28 B5 2F FD`, called the magic number. The next byte is the descriptor byte. Its bits show which fields follow. This page uses three of the fields:

- The checksum flag. When it is set, the frame ends with a checksum, which is four bytes computed from the content. The expander computes them again to find out whether the data is damaged. Every frame this module writes has a checksum.
- The content size, which is the length of the data before compression. A frame records it when the length was known before the compression started. A frame without a content size is also complete. Its length is known after it has been expanded.
- The dictionary id, which is the id of the dictionary that the frame was compressed with. A frame records it when the dictionary was in zstd's format. A zero, or no field at all, means that there is no id.

The examples read these fields from real frames. They were run in order in PowerShell 7.7.1 and in Windows PowerShell 5.1, and both printed the output shown. This function reads a frame header by the rules of RFC 8878:

```powershell
function Get-ZstdFrameHeader([byte[]] $Frame) {
    $descriptor = $Frame[4]
    $singleSegment = ($descriptor -band 0x20) -ne 0
    $at = 5
    if (-not $singleSegment) { $at++ }
    $idBytes = @(0, 1, 2, 4)[$descriptor -band 3]
    $id = [long] 0
    for ($i = 0; $i -lt $idBytes; $i++) { $id += [long] $Frame[$at + $i] -shl (8 * $i) }
    $at += $idBytes
    $sizeBytes = @(0, 2, 4, 8)[$descriptor -shr 6]
    if ($sizeBytes -eq 0 -and $singleSegment) { $sizeBytes = 1 }
    $size = $null
    if ($sizeBytes -gt 0) {
        $size = [long] 0
        for ($i = 0; $i -lt $sizeBytes; $i++) { $size += [long] $Frame[$at + $i] -shl (8 * $i) }
        if ($sizeBytes -eq 2) { $size += 256 }
    }
    [pscustomobject]@{
        Magic        = [System.BitConverter]::ToString($Frame, 0, 4)
        Checksum     = ($descriptor -band 4) -ne 0
        ContentSize  = $size
        DictionaryId = $id
    }
}
```

## One pipeline record or many

PowerShell sends objects through the pipeline one at a time. This page calls each of them a record. This example compresses the same 13 bytes twice, first as one record and then as one record for each byte:

```powershell
[byte[]] $text = [System.Text.Encoding]::UTF8.GetBytes('hello, frames')
Get-ZstdFrameHeader (Compress-Zstd -InputObject $text)
Get-ZstdFrameHeader ($text | Compress-Zstd)
```

```text
Magic       Checksum ContentSize DictionaryId
-----       -------- ----------- ------------
28-B5-2F-FD     True          13            0
28-B5-2F-FD     True                        0
```

Both frames have a checksum. Only the first one records the content size.

`Compress-Zstd` keeps the first record until a second one arrives or the pipeline ends. If there is only one record, the cmdlet compresses that `byte[]` in one piece and does not copy it. It gives libzstd the length first, so the header records it. If a second record arrives, the cmdlet starts a frame and passes each record to libzstd as it arrives. The length is not known when that frame starts, so its header has no content size. Both frames have the same content, and `Expand-Zstd` returns the same bytes for both.

## A file's frame

The length of a file is known when the file is opened, so its frame also records the content size:

```powershell
Set-Content -Path .\notes.txt -Value ('note ' * 100)
Compress-Zstd -Path .\notes.txt
Get-ZstdFrameHeader ([System.IO.File]::ReadAllBytes("$PWD\notes.txt.zst"))
(Get-Item .\notes.txt).Length
```

```text
Magic       Checksum ContentSize DictionaryId
-----       -------- ----------- ------------
28-B5-2F-FD     True         502            0
502
```

`Compress-Zstd` compresses exactly as many bytes as the file had when it was opened. If another program adds bytes to the file during the compression, those bytes are not compressed. If another program makes the file shorter during the compression, the cmdlet writes the error `ZstdReadFailed`.

## Several frames in one input

The input can contain several frames, one after another. `Expand-Zstd` expands them in order into one output:

```powershell
$first = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('first frame, '))
$second = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes('second frame'))
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject ([byte[]] ($first + $second))))
```

```text
first frame, second frame
```

If the bytes after a frame do not begin another frame, the cmdlet writes an error and no output:

```powershell
[byte[]] $stray = $first + [byte[]] (1, 2, 3)
Expand-Zstd -InputObject $stray -ErrorVariable failed -ErrorAction SilentlyContinue
$failed.Exception.Message
```

```text
Cannot expand the input: it is not valid zstd data (Unknown frame descriptor).
```

The text in parentheses is libzstd's own message. [Dictionaries](Dictionaries.md) shows a frame that records a dictionary id.
