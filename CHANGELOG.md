# Changelog

## v1.0.1 (2026-12-06)

Two slides for the SlideMage manual (Part C, "Your citation formats"): how to cite with Harvard and what the citations look like, then the reference list, both pictures compiled by SlideMage on each computer with the installed format. SlideMage adds them to the manual when the format is installed and removes them when it is uninstalled. This release needs SlideMage 1.3 or later; older SlideMage keeps offering v1.0.0.

Fixed: the format did not compile. Its field formats (titles in single quotes, the URL, DOI, pages and ISBN) wrote `#1` inside `\SMBibliographyStyle`, which TeX refuses there ("Illegal parameter number"); they now write `##1`, as SlideMage's own formats do.

## v1.0.0 (2026-11-06)

First release: the Harvard citation format for SlideMage 0.13.0 or later.

- `SlideMage_citation_harvard.tex`: biblatex's standard `authoryear` style, set to the conventions of *Cite Them Right* (Pears and Shields), adapted to SlideMage's slides (beamer's bibliography fonts and
  item icon, the footnote form of `\fullcite`).
- Tested with lualatex and biber on `@article`, `@book`, `@incollection`, `@report`, `@online` and a work with four
  authors, with `\parencite`, `\textcite`, `\cite` and `\fullcite` in a footnote.
