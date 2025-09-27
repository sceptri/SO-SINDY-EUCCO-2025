# IDea_Lab beamer: LaTeX template for presentations in IDea_Lab corporate design

This repository contains LaTeX sources (based on `beamer`) for
presentations in an IDea_Lab design.

A usage example is given in the `idea_lab_beamer.tex` file.

This template allows customizing the used fonts through

```latex
\usetheme[font=...]{idealab}
```

Valid arguments are

* `fira`: Fira Sans Book for text, Noto Sans for math font, `newtxmath` for symbols (default)
* `noto`: Noto Sans for text and math font, `newtxmath` for symbols
* `myriad`: Adobe Myriad Pro for text and math font with Euler for symbols

Fira Sans Book and Noto Sans are standard TeX fonts included in texlive 2021; Myriad Pro requires a separate installation (e.g., via <https://github.com/sebschub/FontPro>).
