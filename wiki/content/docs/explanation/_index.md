---
title: Explanation
weight: 3
sidebar:
  open: true
---

These pages explain why the module exists and how it works.

{{< cards >}}
  {{< card link="why-zstd/" title="Why Zstd" subtitle="What PowerShell and .NET offer for compression, what the module adds, and how fast it is compared with ZstdSharp and Deflate." >}}
  {{< card link="streaming-and-memory/" title="Streaming And Memory" subtitle="How the cmdlets read and write files, how much memory they use on a 5 GiB file, and how -MaxMemory limits it." >}}
  {{< card link="zstd-frames/" title="Zstd Frames" subtitle="What a zstd frame contains, and how the input of a pipeline becomes one frame." >}}
  {{< card link="dictionaries/" title="Dictionaries" subtitle="What a dictionary is, which two kinds the module accepts, and how a frame records the one it needs." >}}
{{< /cards >}}
