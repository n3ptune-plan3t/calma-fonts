# calma

A small personal fork of Ubuntu Sans and Ubuntu Sans Mono.

![calma](posters/04-calma-cover.png)

## What Changed

- **Calma Sans:** Barred capital `I` (with aligned accents), tighter line spacing, weight-matched underlines, and `← ↑ → ↓` arrows.
- **Calma Mono:** Trimmed some letters horizontally by 5% and centered them, nudged some slightly left off the right edge, descending lowercase `χ (chi)` (static & variable), slightly wider hyphen `-`, weight-matched underlines, and `← ↑ → ↓` arrows.
- **Calma Serif:** Low-contrast serif (`Regular`–`Bold`, `Italic`, `Bold Italic`) with merged single outlines and vertical beaks.
- Moved post.underlinePosition from `-138` (upstream Ubuntu's value) to `-230` and raised `OS 2.usWinDescent` to `>= 325`

## Install

```bash
mkdir -p ~/.local/share/fonts/calma
cp -r fonts/* ~/.local/share/fonts/calma/
fc-cache -fv
```

## Posters

![Calma Hero](posters/01-calma-hero.png)
![Calma Specimen](posters/02-calma-specimen.png)
![Calma Weights](posters/03-calma-weights.png)
![Calma All_in_One](posters/05-the-quick-brown-fox.png)

## Credits & License

Based on Ubuntu Sans and Ubuntu Sans Mono by Canonical Ltd. and Dalton Maag. See [`CREDITS.md`](CREDITS.md).
Licensed under the Ubuntu Font Licence v1.0 — see [`LICENCE.txt`](LICENCE.txt).
