---
title: Explanation
weight: 3
sidebar:
  open: true
---

The why behind the module, and what follows from how it is built.

{{< cards >}}
  {{< card link="why-zstd/" title="Why Zstd" subtitle="What PowerShell and .NET offer for compression, what the module adds, and how fast it runs compared with ZstdSharp and Deflate." >}}
  {{< card link="streaming-and-memory/" title="Streaming And Memory" subtitle="How files, bytes and samples move through the cmdlets, what that costs in memory, measured on a 5 GiB file, and how -MaxMemory bounds it." >}}
  {{< card link="zstd-frames/" title="Zstd Frames" subtitle="What a zstd frame records, and how pipeline records become one." >}}
  {{< card link="dictionaries/" title="Dictionaries" subtitle="What a dictionary is, the two kinds the module takes, and how a frame names the one it needs." >}}
{{< /cards >}}
