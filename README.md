<div align="center">
<!-- <img src="assets/icon.svg" height="64"> -->

  # Vellum Theme

  A  monochrome theme with pastel accents.

  <picture style="max-width: 600px;">
    <source media="(prefers-color-scheme: dark)"
            srcset="assets/vellum-dark.webp"/>
    <source srcset="assets/vellum-light.webp"/>
    <img src="assets/vellum-light.webp"
         alt="Vellum Banner.">
  </picture>
</div>

<br>

> [!NOTE]
> Vellum is in **early development**.

Vellum keeps a neutral, cool background and uses low-saturation ANSI colors with clearly separated hues. Menus and TUIs (btop, lazygit, yazi, fzf, nvim) can tell every state apart without losing the monochrome look.

## Design principles

- **The background does not change.** `background`, `foreground`, `cursor` and `selection` are kept from the base theme.
- **Clean neutrals.** Black, White and their variants are untinted grays, so they never bleed into text colors.
- **Pastels with their own hue.** The six chromatic colors use saturation between 60% and 80%. Each has a clearly distinct hue, so blue, cyan and magenta never collapse into the same gray.
- **Three luminosity levels.** Normal, Bright and Dim share a hue and differ only in saturation and lightness.

| Variant | Saturation | Lightness |
|---|---|---|
| Normal | 75% | 70% |
| Bright | 80% | 80% |
| Dim | 60% | 60% |

| Color | Hue |
|---|---|
| Red | 0° |
| Yellow | 48° |
| Green | 107° |
| Cyan | 185° |
| Blue | 220° |
| Magenta | 290° |

## Base colors

| Role | Hex |
|---|---|
| Background | `#131315` |
| Foreground | `#e4e2e3` |
| Cursor | `#ffffff` |
| Selection background | `#424753` |
| Selection foreground | `#e4e2e3` |

## ANSI palette

### Normal

| Slot | Name | Hex | HSL |
|---|---|---|---|
| 0 | Black | `#2a2a2a` | neutral |
| 1 | Red | `#ec7979` | hsl(0, 75%, 70%) |
| 2 | Green | `#92ec79` | hsl(107, 75%, 70%) |
| 3 | Yellow | `#ecd579` | hsl(48, 75%, 70%) |
| 4 | Blue | `#799fec` | hsl(220, 75%, 70%) |
| 5 | Magenta | `#d979ec` | hsl(290, 75%, 70%) |
| 6 | Cyan | `#79e2ec` | hsl(185, 75%, 70%) |
| 7 | White | `#eff4ff` | neutral |

### Bright

| Slot | Name | Hex | HSL |
|---|---|---|---|
| 8 | Bright Black | `#595c62` | neutral |
| 9 | Bright Red | `#f5a3a3` | hsl(0, 80%, 80%) |
| 10 | Bright Green | `#b5f5a3` | hsl(107, 80%, 80%) |
| 11 | Bright Yellow | `#f5e4a3` | hsl(48, 80%, 80%) |
| 12 | Bright Blue | `#a3bef5` | hsl(220, 80%, 80%) |
| 13 | Bright Magenta | `#e7a3f5` | hsl(290, 80%, 80%) |
| 14 | Bright Cyan | `#a3eef5` | hsl(185, 80%, 80%) |
| 15 | Bright White | `#f8faff` | neutral |

### Dim

Only relevant for editors and terminals that define dedicated dim colors. Emulators without dim slots usually derive faint text by blending the foreground color with the background.

| Name | Hex | HSL |
|---|---|---|
| Dim Black | `#1f1f21` | neutral |
| Dim Red | `#d65c5c` | hsl(0, 60%, 60%) |
| Dim Green | `#76d65c` | hsl(107, 60%, 60%) |
| Dim Yellow | `#d6be5c` | hsl(48, 60%, 60%) |
| Dim Blue | `#5c85d6` | hsl(220, 60%, 60%) |
| Dim Magenta | `#c25cd6` | hsl(290, 60%, 60%) |
| Dim Cyan | `#5cccd6` | hsl(185, 60%, 60%) |
| Dim White | `#a2a5ad` | neutral |
