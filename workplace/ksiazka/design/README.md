# Book theme

Page decoration for the Książka Kucharska book, after Susanoo, the Japanese god of storms and the sea.

| File | Role |
|---|---|
| `przepisnik-theme.sty` | Palette, double page frame, seigaiha wave band along the bottom, page number in a white disc on the band, storm-wind spirals in the top corners; `\themebigwaves` fills the whole page with pale waves and plain corners (title page), `\themenonumber` hides the page number |
| `preview.tex` | Standalone two-page preview for tuning the theme (`lualatex preview.tex` in this folder) |

Tuning knobs at the top of the `.sty`: colours (`accent` and its tints), `\themeinset` (frame distance from the paper edge), `\themewaveheight`, `\themewaveradius`, `\themeswirl`, `\themenumradius`, title-page wave shades `titlewavedark` / `titlewavelight`.
The running head (chapter name between accent rules) and the title panel are set in `../md2tex.py`.
The book loads the theme through `../latexmkrc`, which puts this folder on `TEXINPUTS`.
