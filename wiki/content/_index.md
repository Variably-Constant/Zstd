---
title: Zstd Wiki
toc: false
---

This module adds Zstandard (zstd) compression to Windows PowerShell 5.1 and to PowerShell 7.4 or later. `Compress-Zstd` and `Expand-Zstd` work with files and with bytes in memory, and `New-ZstdDictionary` trains dictionaries from sample files. The module contains libzstd 1.6.0. PowerShell has no zstd command of its own. .NET 11, under PowerShell 7.7, adds a zstd stream class; Windows PowerShell 5.1 and PowerShell 7.6 have neither.

```powershell
Install-Module Zstd -Scope CurrentUser
$text = 'The quick brown fox jumps over the lazy dog. ' * 20
$packed = Compress-Zstd -InputObject ([System.Text.Encoding]::UTF8.GetBytes($text))
'{0} bytes of text, {1} bytes compressed' -f $text.Length, $packed.Length
[System.Text.Encoding]::UTF8.GetString((Expand-Zstd -InputObject $packed)) -eq $text
```

```text
900 bytes of text, 68 bytes compressed
True
```

{{< cards >}}
  {{< card link="docs/tutorials/" title="Tutorials" subtitle="Start here. Install the module, compress a file and expand it." icon="academic-cap" >}}
  {{< card link="docs/how-to/" title="How-to" subtitle="One guide for each task: files, bytes, dictionaries, errors, levels and threads." icon="cog" >}}
  {{< card link="docs/explanation/" title="Explanation" subtitle="Why the module exists, how it reads and writes files, how much memory it uses, and how frames and dictionaries work." icon="book-open" >}}
  {{< card link="docs/reference/" title="Reference" subtitle="Every cmdlet, parameter and error, and the platforms the module was tested on." icon="document-text" >}}
  {{< card link="docs/building/" title="Building From Source" subtitle="How to build the module and run its tests." icon="code" >}}
{{< /cards >}}

## Quick links

- **Are you new here?** [Getting Started](Getting-Started.md) installs the module, compresses a file and expands it.
- **Do you need a parameter or an output type?** [Compress-Zstd](Compress-Zstd.md), [Expand-Zstd](Expand-Zstd.md) and [New-ZstdDictionary](New-ZstdDictionary.md) describe them.
- **Did you get an error?** The [Error Reference](Error-Reference.md) lists every error id, and [How To Handle Errors](How-To-Handle-Errors.md) shows how a script can handle errors.
- **How much memory does it use?** [Streaming And Memory](Streaming-And-Memory.md) shows the measurements.

## How the examples were run

Every example on the how-to, explanation and reference pages was run on Windows 11 Pro 10.0.26300 on an AMD Ryzen 9 7900X, in PowerShell 7.7.1 and in Windows PowerShell 5.1.26100.10248. The module was the release build from `cargo pwrs build --release`, made with PoWerRuSt 1.2.0 and cargo-pwrs 1.2.0. The output shown is from PowerShell 7. Windows PowerShell printed the same, apart from the differences that each page names. [Tested Platforms](Tested-Platforms.md) describes the other tests that these pages mention.

## License

MIT, in [LICENSE](https://github.com/Variably-Constant/Zstd/blob/main/LICENSE) in the repository.
