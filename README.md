# 365 Day & Night – Monthly Accessible Themes

**Give VS Code a new look every month: 48 themes designed for accessibility, with measured contrast, that switch between day and night in one click or on their own. These themes are listed in the [VS Code documentation](https://code.visualstudio.com/docs/configure/accessibility/accessibility#_recommended-themes-for-color-vision-accessibility) under "Recommended themes for color vision accessibility".**

![VS Code documentation section 'Recommended themes for color vision accessibility' listing 365 Day & Night](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/vscode-docs-listing.png)

*[Source: VS Code documentation, captured on 2026-12-02](https://code.visualstudio.com/docs/configure/accessibility/accessibility#_recommended-themes-for-color-vision-accessibility)*

[![Visual Studio Marketplace Version](https://vsmarketplacebadges.dev/version-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?subject=Marketplace&style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext)
[![Installs](https://vsmarketplacebadges.dev/installs-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext)
[![Downloads](https://vsmarketplacebadges.dev/downloads-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext)
[![Rating](https://vsmarketplacebadges.dev/rating-short/mickaellherminez.365-daynight-vscode-theme-ext.svg?style=flat)](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext&ssr=false#review-details)
[![Open VSX downloads](https://img.shields.io/open-vsx/dt/mickaellherminez/365-daynight-vscode-theme-ext?label=Open%20VSX%20downloads)](https://open-vsx.org/extension/mickaellherminez/365-daynight-vscode-theme-ext)
[![CI status](https://img.shields.io/github/actions/workflow/status/mickaellherminez/365-daynight-vscode-theme-ext/ci.yml?branch=main&label=CI)](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/mickaellherminez/365-daynight-vscode-theme-ext)](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/blob/main/LICENSE)
[![Listed in the VS Code documentation](https://img.shields.io/badge/VS%20Code%20docs-listed-0A66C2)](https://code.visualstudio.com/docs/configure/accessibility/accessibility#_recommended-themes-for-color-vision-accessibility)
[![Accessibility audit report](https://img.shields.io/badge/accessibility%20audit-report-0A66C2)](docs/AUDIT.md)

```sh
code --install-extension mickaellherminez.365-daynight-vscode-theme-ext
```

Or install it from the [Marketplace](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext) or [Open VSX](https://open-vsx.org/extension/mickaellherminez/365-daynight-vscode-theme-ext). Requires VS Code 1.96 or later.

Preview every month and variant, and read the audit as charts, on [the website](https://365daynight.mickaellherminez.net).

*Read this page in: [Français](docs/README_fr.md) · [Español](docs/README_es.md) · [Deutsch](docs/README_de.md) · [Português](docs/README_pt.md) · [Русский](docs/README_ru.md) · [中文](docs/README_zh.md) · [日本語](docs/README_ja.md) · [हिंदी](docs/README_hi.md) · [العربية](docs/README_ar.md)*

![Demo in VS Code: the arrows of the status bar button change the month from October to December, a click on the button switches from Light to Dark, and a link in its tooltip applies High Contrast](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/demo-months.gif)

## Why choose it

### 🗓️ A new look every month

Frost in January, young shoots in March, a lagoon in July, autumn leaves in October, a polar night in December. The whole window follows the season: editor, sidebar, tabs, terminal, status bar, chat, Git graph and merge editor.

**The proof:** 12 months with 4 themes each, Light, Dark, High Contrast and High Contrast Light, and more than 480 colors in every theme. [See them all](#the-12-months).

### 👁️ Built to stay readable

Text reaches a contrast of at least 4.5:1 (WCAG AA) in Light and Dark themes, and 7:1 (WCAG AAA) for all text in High Contrast themes, except selected lines in the debug console (4.5:1). Syntax colors, errors and Git changes stay distinct in color blindness simulations, and comments, deprecated and invalid code also differ by italics, strikethrough or underline.

**The proof:** every theme must pass an automated audit of more than 250 checks before each release, and [the full report](docs/AUDIT.md) gives the results of each theme and the limits of the audit. Color blindness is checked with simulations, so feedback from real eyes is very welcome: [join the call for testers](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/47).

### 🌗 Day and night, without thinking about it

Click the status bar button to switch between Light and Dark. Or let the extension follow the clock, with hours you choose, or the appearance of your system.

**The proof:** automatic mode is off by default, so your theme only changes if you ask for it. Your selected month and your manual choices are respected.

## The 12 months

![Preview of the 48 themes: a Light, Dark, High Contrast and High Contrast Light version for each month from January to December](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/year.png)

| Month | Mood | Month | Mood |
| --- | --- | --- | --- |
| January | Frost | July | Lagoon |
| February | Lavender mist | August | Warm sand |
| March | Young shoots | September | Grape harvest |
| April | April showers | October | Autumn leaves |
| May | Flowering meadow | November | Mist and undergrowth |
| June | Long days | December | Polar night |

The [complete guide](docs/GUIDE.md#the-12-months) lists the colors of each theme.

## How to use it

On Mac, use `Cmd` instead of `Ctrl`.

| To… | Do this |
| --- | --- |
| **Pick a theme** | Press `Ctrl+K` then `Ctrl+T`, and type **365** |
| **Switch between Light and Dark** | Click `LGT` or `DRK` in the status bar, bottom right |
| **Change the month** | Click the arrows around it: `‹ 10 DRK ›` |
| **Come back to the current month** | Run `365: Back to the current month` from the Command Palette (`Ctrl+Shift+P`) |
| **Use high contrast** | Run `365: Apply High Contrast theme` or `365: Apply High Contrast Light theme` |
| **Leave high contrast** | Run `365: Apply Light theme` or `365: Apply Dark theme` |
| **Turn on automatic mode** | Open the settings (`Ctrl+,`), search for **365DayNight** and check **Enable** |
| **Add a keyboard shortcut** | Press `Ctrl+K` then `Ctrl+S`, type **365**, double-click a command and press your keys. None is set by default |

### Automatic mode

The first time you use a 365 theme, the extension asks once whether you want automatic switching. Nothing changes unless you choose.

![Demo in VS Code: after picking November Light in the theme picker, a notification offers to follow the clock, to follow the system or to do nothing, and clicking Follow the clock confirms that automatic switching is on](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/demo-first-use.gif)

You can then choose your hours. A new time applies about 2 seconds after you stop typing.

![Demo in VS Code: in the settings, 365 Day Night: Enable is checked, then changing Night Start to a past time switches the theme to Dark, and setting it back to 19:00 switches to Light](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/main/assets/screenshots/demo-auto.gif)

**➡️ The [complete guide](docs/GUIDE.md) details everything:** [automatic mode and its hours](docs/GUIDE.md#automatic-day-and-night-switching), [following your system](docs/GUIDE.md#follow-your-system), [all the commands](docs/GUIDE.md#commands) and [all the settings](docs/GUIDE.md#settings).

## Accessibility

- **Readable text:** WCAG AA in Light and Dark themes, AAA for all text in High Contrast themes, except selected lines in the debug console.
- **Color blindness:** syntax colors and alerts are simulated for protanopia, deuteranopia and tritanopia.
- **Not color alone:** comments, parameters and attributes are in *italics*, deprecated code is ~~struck through~~, invalid code is underlined.
- **Keyboard and screen readers:** High Contrast themes have a strong focus outline, and each part of the status bar button has its own spoken label.

Something hard to read? [Tell us about it](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/new/choose). [More details](docs/GUIDE.md#accessibility) and [the full audit report](docs/AUDIT.md).

## New look in 1.0

Every theme was redesigned in version 1.0.0, and your selected theme, settings and shortcuts are kept. Prefer the previous look? [Here is how to go back](docs/GUIDE.md#new-look-and-how-to-go-back).

## FAQ

**How do I automatically switch VS Code between a light and a dark theme?**
Install the extension and set `"365DayNight.enable": true`. The Light theme is applied from 7:00 to 19:00 and the Dark theme at night. You can change these hours with `365DayNight.dayStart` and `365DayNight.nightStart`.

**Can VS Code follow the light or dark mode of my system with these themes?**
Yes. Set `"365DayNight.enable": true` and `"365DayNight.mode": "system"`. Your system decides between Light and Dark, and the extension keeps the themes on the current month.

**Is there a color blind friendly VS Code theme?**
Yes. All the themes are tested with protanopia, deuteranopia and tritanopia simulations, and comments, deprecated and invalid code also differ by italics, strikethrough or underline.

**Will the extension change my theme without asking?**
No. Automatic mode is off by default. Without it, the theme only changes when you pick one or click the status bar button. The first time you use a 365 theme, a notification offers it, and nothing changes unless you pick an option.

**Can I use only one theme, for example October Dark?**
Of course. Pick it in the theme picker (`Ctrl+K Ctrl+T`) and leave automatic mode off.

**What are the High Contrast themes for?**
They are designed for low vision, bright environments or long coding sessions. They use AAA contrast (7:1) for all text (4.5:1 for selected lines in the debug console), visible borders and a strong focus outline. Each month has two: High Contrast, on a dark background, and High Contrast Light, on a light background for bright environments.

**How do I try a new version before everyone else?**
When a pre-release exists, open the extension page in the Extensions view and click **Switch to Pre-Release Version**. VS Code then installs the pre-release and its updates. To go back to the release version, click **Switch to Release Version** on the same page. Feedback on a pre-release is welcome in the [GitHub issues](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues). A [call for testers](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/47) is open, with a short list of things to check.

## Installs and downloads

[![Chart of the daily running totals of the extension: installs, updates and downloads on the Visual Studio Marketplace, and downloads on Open VSX. The exact numbers are in downloads.csv.](https://raw.githubusercontent.com/mickaellherminez/365-daynight-vscode-theme-ext/stats/downloads.png)](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/blob/stats/downloads.csv)

Running totals per day, updated every day from the public numbers of the Visual Studio Marketplace and Open VSX. Downloads and updates count events, not users. The exact numbers are in [downloads.csv](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/blob/stats/downloads.csv).

## Enjoying the themes?

⭐ A review on the [Marketplace](https://marketplace.visualstudio.com/items?itemName=mickaellherminez.365-daynight-vscode-theme-ext&ssr=false#review-details) or on [Open VSX](https://open-vsx.org/extension/mickaellherminez/365-daynight-vscode-theme-ext/reviews) helps other developers find them.

Bug, unreadable color or idea? [Open an issue](https://github.com/mickaellherminez/365-daynight-vscode-theme-ext/issues/new/choose). Want to contribute? See [CONTRIBUTING.md](CONTRIBUTING.md). Release notes are in the [CHANGELOG](CHANGELOG.md).

[MIT](LICENSE) © Mickaël Lherminez
