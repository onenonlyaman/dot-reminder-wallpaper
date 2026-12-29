# Dot Reminder Wallpaper

A lightweight, fully offline [Windhawk](https://windhawk.net/) mod for Windows that generates minimalist daily dot-grid countdown wallpapers with **Material 3 Expressive** captions, crisp Direct2D vector icons, tonal color containers, and native multi-monitor resolution rendering.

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

- **100% Offline & Zero Dependencies**: Renders PNGs locally with native Windows Direct2D, DirectWrite, and WIC APIs. No network requests, no bundled images, and no internal Windows symbol hooks or PDB downloads.
- **Minimal Footprint**: Runs inside the primary `explorer.exe` shell process only (secondary folder windows exit immediately). Sleeps on a kernel waitable timer until local `00:00:02` and deduplicates renders using a cache key.
- **Event-Driven Updates**: Refreshes automatically on startup, daily at midnight, on resume from sleep/hibernation, on system clock/timezone changes, on display resolution changes, on Windows dark/light theme changes (in `auto` mode), and on live Windhawk settings saves.
- **DST-Safe Calendar Math**: Uses proleptic Gregorian civil day arithmetic with strict ISO date validation (including leap years).
- **Per-Monitor Native Resolution**: Queries connected displays via `IDesktopWallpaper`, renders an exact native-pixel PNG per monitor, writes atomically via ping-pong filenames inside `Wh_GetModStoragePath()`, and applies with `DWPOS_FILL` (`SystemParametersInfoW` fallback included).
- **Original Wallpaper Restoration**: Saves per-monitor original wallpaper paths and position on first run and restores them when disabled/uninstalled (`restoreOnDisable`, skipped during OS shutdown/logoff).
- **Material 3 Expressive Captions**:
  - **Expressive Pills**: Tonal capsule chips with `sparkle` title badge, accent-tinted `primaryContainer` countdown pill (`clock` / `check-circle`), progress chip with inline circular arc ring + tabular `%` + `elapsed/total`, and target-date pill (`calendar`).
  - **Expressive Banner**: Elevated rounded surface card with accent icon badge, heading, date-range subtitle, large tabular countdown, and linear rounded progress bar.
  - **Editorial**: Borderless display typography with tight tracking, uppercase metadata, inline vector icons, and mini progress ring.
  - **Classic**: Fully customizable `captionFormat` placeholder template with tabular lining figures (`tnum`) and character spacing.
- **Dynamic Font Pairing**: Populates `captionDisplayFontFamily` and `captionFontFamily` dynamically from installed system fonts via DirectWrite (`$dynamicSelect` on Windhawk 2.0+).

---

## Date Defaults

- When `startDate` is blank, it defaults to next New Year (`(currentYear + 1)-01-01`).
- When `targetDate` is blank, it defaults to `12-31` of the start year.
- When `targetDate` is explicitly set earlier than next New Year and `startDate` is blank, `startDate` resolves to `01-01` of `targetDate`'s year.

---

## Settings Reference

| Setting | Default | Description |
|---|---|---|
| `targetDate` | `""` | Target date (`YYYY-MM-DD`). Blank defaults to Dec 31 of the default start year. |
| `startDate` | `""` | Optional start date (`YYYY-MM-DD`). Blank defaults to next New Year (or Jan 1 of target year if target is earlier). |
| `title` | `""` | Optional title shown in captions and available as `{title}` in Classic mode. |
| `themeMode` | `auto` | `auto` (follow Windows app theme), `dark`, or `light`. |
| `fillMode` | `elapsed` | `elapsed` (elapsed filled, remaining dim) or `remaining` (remaining filled, elapsed dim). |
| `horizontalAlign` | `center` | `center`, `left`, or `right` (caption aligns flush to outer dot edges). |
| `showCaption` | `true` | Toggle caption rendering. |
| `captionStyle` | `expressive-pills` | `expressive-pills`, `expressive-banner`, `editorial`, or `classic`. |
| `captionPosition` | `bottom` | `bottom` or `top`. |
| `captionCornerStyle` | `pill` | `pill`, `rounded`, or `subtle`. |
| `showCaptionIcons` | `true` | Toggle native rounded Direct2D vector icons. |
| `showProgressVisual` | `true` | Toggle circular progress ring / linear rounded progress bar. |
| `captionDisplayFontFamily` | `""` | Preinstalled font for titles and hero numerals (`$dynamicSelect`). Blank auto-selects `Segoe UI Variable Display` or `captionFontFamily`. |
| `captionFontFamily` | `"Segoe UI Variable Text"` | Preinstalled font for labels, dates, and Classic captions (`$dynamicSelect`). |
| `captionEmphasisWeight` | `extrabold` | `medium`, `semibold`, `bold`, `extrabold`, or `black`. |
| `captionFontWeight` | `medium` | `light`, `regular`, `medium`, `semibold`, or `bold`. |
| `captionFontSize` | `0` | Base size in pixels (`0` scales automatically with monitor height). |
| `captionLetterSpacing` | `-1` | Display tracking in hundredths of an em (`-10` to `+20`). |
| `captionLineSpacing` | `125` | Classic multi-line height multiplier (`100`–`250%`). |
| `captionFormat` | `"{title}{sep}{remaining} {dayLabel} left{sep}{percent}%{sep}{target}"` | Template string for `classic` mode. |
| `gridColumns` | `0` | `0` for aspect-ratio-aware auto layout, or positive integer to fix columns. |
| `dotScale` | `100` | Overall grid scale percentage (`50`–`150`). |
| `showTodayHalo` | `true` | Toggle subtle translucent halo ring around today's dot. |
| `restoreOnDisable` | `true` | Restore previously active wallpaper when disabled/uninstalled. |
| `backgroundColor` | `""` | Optional `#RRGGBB` background override. |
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
  -ld2d1 -ldwrite -lwindowscodecs -lole32 -luuid -lgdi32 -luser32 -ladvapi32
```

## License

[MIT](LICENSE) © 2026 Aman Bele
