# Dot Reminder Wallpaper

A lightweight, fully offline, non-persistent [Windhawk](https://windhawk.net/) mod for Windows that draws a minimalist daily dot-grid countdown directly behind your desktop icons, with **Material 3 Expressive** captions, crisp Direct2D vector icons, tonal color containers, and native multi-monitor resolution rendering.

By **Aman Bele** ([@onenonlyaman](https://github.com/onenonlyaman)) · MIT License

---

## Previews

### Expressive Pills (Dark)
![Expressive Pills Dark](assets/expressive-pills-dark.png)

### Expressive Banner (Light)
![Expressive Banner Light](assets/expressive-banner-light.png)

### Editorial (Dark · Custom `#8B5CF6` Accent Seed)
![Editorial Dark Violet](assets/editorial-dark-violet.png)

### Expressive Pills · Target Reached (Light · Top Right Aligned)
![Expressive Pills Target Reached Light](assets/expressive-pills-reached-light.png)

---

## Features

- **Non-Persistent Desktop Overlay**: Draws onto a click-through child window inside `WorkerW` behind the desktop icons. Never touches your Windows wallpaper, fit mode, slideshow, or Spotlight—disappears immediately when disabled, uninstalled, or when Explorer exits.
- **100% Offline & Lightweight**: Renders per-monitor native-resolution bitmaps in memory via Direct2D, DirectWrite, and WIC, with zero network calls, zero wallpaper PNGs on disk, and zero internal symbol hooks or PDB downloads. (Installed font names are cached in Windhawk's mod storage for the font dropdowns.)
- **Event-Driven Updates**: Renders on startup and sleeps on a DST-aware waitable timer (`TzSpecificLocalTimeToSystemTime`) until local `00:00:02`. Refreshes on resume from sleep/hibernation, clock/timezone changes, display changes, Windows dark/light theme switches (in `auto` mode), and live settings updates.
- **DST-Safe Calendar Math**: Uses proleptic Gregorian civil day arithmetic with strict ISO date validation (including leap years) and caps ranges at 3,660 days (10 years).
- **Material 3 Expressive Captions**:
  - **Expressive Pills**: Tonal capsule chips with `sparkle` title badge, accent-tinted `primaryContainer` countdown pill (`clock` / `check-circle`), progress chip with inline circular arc ring + tabular `%` + `elapsed/total`, and target-date pill (`calendar`).
  - **Expressive Banner**: Elevated rounded surface card with accent icon badge, heading, date-range subtitle, large tabular countdown, and linear rounded progress bar.
  - **Editorial**: Borderless display typography with tight tracking, uppercase metadata, inline vector icons, and mini progress ring.
  - **Classic**: Customizable `captionFormat` placeholder template with tabular lining figures (`tnum`) and character spacing.
- **Dynamic Font Pairing**: Populates `captionDisplayFontFamily` and `captionFontFamily` dynamically from installed system fonts via DirectWrite (`#! $dynamicSelect: true`, compatible with Windhawk 1.x and 2.0+). Skips storage writes when the installed font list is unchanged.

---

## Date Defaults

- Blank `startDate` defaults to January 1 of the current year (or January 1 of `targetDate`'s year when `targetDate` is explicitly set).
- Blank `targetDate` defaults to December 31 of the start year.
- Date ranges are capped at 3,660 days (10 years).

---

## Settings Reference

| Setting | Default | Description |
|---|---|---|
| `targetDate` | `""` | Target date (`YYYY-MM-DD`). Blank defaults to Dec 31 of the start year. |
| `startDate` | `""` | Optional start date (`YYYY-MM-DD`). Blank defaults to Jan 1 of the current year (or target year when `targetDate` is explicitly set). |
| `title` | `""` | Optional title shown in captions and available as `{title}` in Classic mode. |
| `themeMode` | `auto` | `auto` (follow Windows mode via `SystemUsesLightTheme`), `dark`, or `light`. |
| `fillMode` | `elapsed` | `elapsed` (elapsed filled, remaining dim) or `remaining` (remaining filled, elapsed dim). |
| `horizontalAlign` | `center` | `center`, `left`, or `right` (caption aligns flush to outer dot edges). |
| `showCaption` | `true` | Toggle caption rendering. |
| `captionStyle` | `expressive-pills` | `expressive-pills`, `expressive-banner`, `editorial`, or `classic`. |
| `captionPosition` | `bottom` | `bottom` or `top`. |
| `captionCornerStyle` | `pill` | `pill`, `rounded`, or `subtle`. |
| `showCaptionIcons` | `true` | Toggle native rounded Direct2D vector icons. |
| `showProgressVisual` | `true` | Toggle circular progress ring / linear rounded progress bar. |
| `captionDisplayFontFamily` | `""` | Preinstalled font for titles and hero numerals. Blank auto-selects `Segoe UI Variable Display` or `captionFontFamily`. |
| `captionFontFamily` | `"Segoe UI Variable Text"` | Preinstalled font for labels, dates, and Classic captions. |
| `captionEmphasisWeight` | `extrabold` | `medium`, `semibold`, `bold`, `extrabold`, or `black`. |
| `captionFontWeight` | `medium` | `light`, `regular`, `medium`, `semibold`, or `bold`. |
| `captionFontSize` | `0` | Base size in pixels (`0` scales automatically with monitor height). |
| `captionLetterSpacing` | `-1` | Display tracking in hundredths of an em (`-10` to `+20`). |
| `captionLineSpacing` | `125` | Classic multi-line height multiplier (`100`–`250%`). |
| `captionFormat` | `"{title}{sep}{remaining} {dayLabel} left{sep}{percent}%{sep}{target}"` | Template string for `classic` mode. |
| `gridColumns` | `0` | `0` for aspect-ratio-aware auto layout, or positive integer to fix columns. |
| `dotScale` | `100` | Overall grid scale percentage (`50`–`150`). |
| `showTodayHalo` | `true` | Toggle subtle translucent halo ring around today's dot. |
| `backgroundColor` | `""` | Optional `#RRGGBB` overlay background override. |
| `filledDotColor` | `""` | Optional `#RRGGBB` primary dot override. |
| `dimDotColor` | `""` | Optional `#RRGGBB` dim dot override. |
| `todayColor` | `""` | Optional `#RRGGBB` today dot & M3 tonal accent seed override. |
| `captionTextColor` | `""` | Optional `#RRGGBB` primary caption ink override. |

### Classic Mode Placeholders (`captionFormat`)

`{title}`, `{remaining}`, `{elapsed}`, `{total}`, `{past}`, `{percent}`, `{percent1}`, `{target}`, `{start}`, `{today}`, `{year}`, `{targetYear}`, `{dayLabel}`, `{elapsedLabel}`, `{totalLabel}`, `{pastLabel}`, `{status}`, `{sep}` (automatically trimmed/collapsed when adjacent tokens are empty), `{nl}`.

---

## Installation

1. Install [Windhawk](https://windhawk.net/) (Windhawk 2.0+ recommended for live dynamic system font dropdowns).
2. Open Windhawk and select **Create a new mod**.
3. Replace the editor template with the contents of [`mods/dot-reminder-wallpaper.wh.cpp`](mods/dot-reminder-wallpaper.wh.cpp).
4. Click **Compile Mod**, then enable it and configure settings.

## Local Compilation Check

```powershell
& "C:\Program Files\Windhawk\Compiler\bin\clang++.exe" `
  -target x86_64-w64-mingw32 -std=c++20 -O2 -Wall -Wextra -Werror `
  -DWH_MOD -DWH_EDITING -DUNICODE -D_UNICODE -shared `
  -I"C:\Program Files\Windhawk\Compiler\include" `
  "mods\dot-reminder-wallpaper.wh.cpp" `
  -o "$env:TEMP\dot_reminder_wallpaper_check.dll" `
  -ld2d1 -ldwrite -lwindowscodecs -ld3d11 -ldcomp -lole32 -luuid -luser32 -ladvapi32
```

## License

[MIT](LICENSE) © 2026 Aman Bele
