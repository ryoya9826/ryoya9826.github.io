---
layout: archive
title: "Software & Tools"
description: "Software by Ryoya Ando: LaTeX packages on CTAN (ua-jecon, ltMermaid), the overload and masyufont packages, and browser extensions."
permalink: /software/
redirect_from:
  - /latex/
---

{% include base_path %}

## LaTeX Packages
These are the LaTeX packages I developed. Version history is in each repository.

### BibTeX
- [ua-jecon / `ua-jecon.bst` and `ua-jecon.sty`](https://github.com/ryoya9826/ua-jecon) ([CTAN](https://ctan.org/pkg/ua-jecon)), v0.9.0, last modified : 2026/12/22 (README in English and Japanese; documentation in Japanese)
  - A BibTeX style for bibliographies that mix Japanese and English references, with amsrefs-like compressed labels such as `[And26]`. It extends [jecon.bst](https://github.com/ShiroTakeda/jecon-bst) by Shiro Takeda and adds the fields `arxiv`, `mrnumber`, `etranslator` and `label`; it also reads the `sortname` and `langid` fields used by biblatex. The package `ua-jecon.sty` loads `natbib` and defines `\acite` to print these labels.
  - Japanese entries need upLaTeX or LuaLaTeX with upBibTeX.

### Macros
- [ltMermaid / `mermaid.sty` and `ltmermaid.sty`](https://github.com/ryoya9826/ltMermaid) ([CTAN](https://ctan.org/pkg/ltmermaid)), v1.2.1, last modified : 2026/12/04 (README in English; documentation in English and Japanese)
  - Lets you write Mermaid diagrams directly in a LaTeX source. The diagrams are rendered by the Mermaid CLI (`mmdc`) and included as vector PDFs; unchanged diagrams are not rendered again.
  - `mermaid` works with pdfLaTeX / XeLaTeX / upLaTeX / LuaLaTeX, and `ltmermaid` is for LuaLaTeX only. Both need `-shell-escape` and the Mermaid CLI, and run on Linux, macOS and Windows.

- [overload / `overload.sty`](https://github.com/ryoya9826/overload), v2.0, last modified : 2026/11/25 (README in English and Japanese; documentation in Japanese)
  - Lets one command name take a different definition for each number of arguments (0–9), e.g. `\hoge{a}` and `\hoge{a}{b}`. Bodies are registered with `\newoverload`, `\renewoverload` and `\addoverload`.
  - Works with pdfLaTeX, LuaLaTeX, XeLaTeX, pLaTeX and upLaTeX, and needs no other packages.

### Fonts
- [masyufont / `masyufont.sty`](https://github.com/ryoya9826/masyufont), v0.2, last modified : 2026/11/26 (README and documentation in Japanese)
  - Selects the Japanese, Latin and math fonts together by preset name, e.g. `\masyufont[xits]{IPA}`, so the same source gives the same fonts on LuaLaTeX and (u)pLaTeX. You can also register your own presets.
  - Works with LuaLaTeX, pLaTeX and upLaTeX, and assumes a BXJS document class.

## Browser Extensions
- [Blur Focus / `chrome-extension-blur`](https://github.com/ryoya9826/chrome-extension-blur) (README in Japanese)
  - A Chrome extension that blurs the elements you pick on a web page and shows them only while you hover over them. Useful for hiding personal information during screen sharing or in screenshots.
  - Settings are saved per site, and nothing is sent outside the browser. The UI is in English and Japanese.
