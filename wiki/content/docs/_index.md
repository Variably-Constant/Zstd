---
title: Documentation
toc: false
sidebar:
  open: true
---

The documentation has five sections. The first four follow the [Diataxis](https://diataxis.fr/) framework, which gives tutorials, how-to guides, explanations and reference pages a section each. The fifth is about building the module. Each page names the source code it describes. The module is one file, `src/lib.rs`, and its Pester tests are in `tests/Zstd.Tests.ps1`.

{{< cards >}}
  {{< card link="tutorials/" title="Tutorials" subtitle="Start here. Install the module, compress a file and expand it." icon="academic-cap" >}}
  {{< card link="how-to/" title="How-to" subtitle="One guide for each task: files, bytes, dictionaries, errors, levels and threads." icon="cog" >}}
  {{< card link="explanation/" title="Explanation" subtitle="Why the module exists, how it reads and writes files, how much memory it uses, and how frames and dictionaries work." icon="book-open" >}}
  {{< card link="reference/" title="Reference" subtitle="Every cmdlet, parameter and error, and the platforms the module was tested on." icon="document-text" >}}
  {{< card link="building/" title="Building From Source" subtitle="How to build the module and run its tests." icon="code" >}}
{{< /cards >}}
