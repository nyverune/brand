<p align="center">
  <img src="assets/banners/nyverune-banner.svg" alt="Nyverune Brand Banner" width="100%" />
</p>

<h1 align="center">Nyverune Brand</h1>

<p align="center">
  <strong>Official brand identity, visual guidelines, semantic color tokens, logos, and design assets for Nyverune</strong>
</p>

<p align="center">
  <a href="https://github.com/nyverune/brand"><img src="assets/badges/ecosystem-nyverune.svg" alt="Ecosystem: Nyverune" height="28" /></a>
  <a href="https://github.com/nyverune/brand"><img src="assets/badges/built-with-nyverune.svg" alt="Built with Nyverune" height="28" /></a>
  <a href="https://github.com/nyverune/brand"><img src="assets/badges/styled-with-nyverune.svg" alt="Styled with Nyverune" height="28" /></a>
  <a href="https://github.com/nyverune/brand"><img src="assets/badges/theme-nyverune.svg" alt="Theme: Nyverune" height="28" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-A855F7?style=for-the-badge" alt="MIT License" height="28" /></a>
</p>

---

**Nyverune** is an aesthetic and design system crafted for modern **developer tools and infrastructure**. Rather than targeting a single surface, Nyverune unifies terminals, editors, desktop shells, web apps, and physical hardware under one coherent visual language:

- **Developer Tools & Frameworks**: Reactive terminal frameworks ([`nyrui`](https://github.com/nyverune/nyrui)), source analyzers ([`nyscope`](https://github.com/nyverune/nyscope)), and SSH identity managers ([`nysh`](https://github.com/nyverune/nysh)).
- **Editors & Desktop Environments**: AI-native Neovim ([`nyvim`](https://github.com/nyverune/nyvim)), Wayland/Hyprland compositors, and Quickshell widgets ([`dotfiles`](https://github.com/nyverune/dotfiles)).
- **Web Component Libraries & GUIs**: Component design systems, developer portals, dashboards, and documentation engines.
- **Languages & Compilers**: Syntax highlight palettes, diagnostics, error formatters, and language toolchains.
- **Hardware & Firmware**: Custom ergonomic split keyboards ([`nyverune-corne`](https://github.com/nyverune/nyverune-corne)), microcontrollers, and 1-bit OLED displays.

---

## 1. Core Color Tokens (TrueColor / 24-bit RGB)

Nyverune defines 14 core semantic color tokens:

| Token | Hex | Preview | Role & Usage |
| :--- | :--- | :---: | :--- |
| `background` | `#100D16` | ![](https://img.shields.io/badge/-%20-100D16?style=flat-square) | Obsidian base background canvas |
| `foreground` | `#F6F0FC` | ![](https://img.shields.io/badge/-%20-F6F0FC?style=flat-square) | Primary high-contrast reading text |
| `surface` | `#181224` | ![](https://img.shields.io/badge/-%20-181224?style=flat-square) | Elevated cards, panels, keycaps |
| `surface_muted` | `#21182B` | ![](https://img.shields.io/badge/-%20-21182B?style=flat-square) | Recessed containers, inputs, codeblocks |
| `primary` | `#A855F7` | ![](https://img.shields.io/badge/-%20-A855F7?style=flat-square) | Signature Neon Violet, focus, primary CTAs |
| `secondary` | `#FF5CB8` | ![](https://img.shields.io/badge/-%20-FF5CB8?style=flat-square) | Dream Pink, selection marker `▸`, badges |
| `accent` | `#C084FC` | ![](https://img.shields.io/badge/-%20-C084FC?style=flat-square) | Luminous lilac, interactive keybind triggers |
| `muted` | `#8B8297` | ![](https://img.shields.io/badge/-%20-8B8297?style=flat-square) | Subtitles, secondary text, shell output |
| `selection` | `#4C3268` | ![](https://img.shields.io/badge/-%20-4C3268?style=flat-square) | Row selection background, dividers |
| `border` | `#2E2242` | ![](https://img.shields.io/badge/-%20-2E2242?style=flat-square) | Inactive borders, framing |
| `error` | `#FF5C72` | ![](https://img.shields.io/badge/-%20-FF5C72?style=flat-square) | Destruction `✗`, auth failures, errors |
| `warning` | `#FFC36B` | ![](https://img.shields.io/badge/-%20-FFC36B?style=flat-square) | Caution `!`, pending checks, diagnostics |
| `success` | `#75D6A3` | ![](https://img.shields.io/badge/-%20-75D6A3?style=flat-square) | Validation `✓`, authenticated states |
| `info` | `#72B7FF` | ![](https://img.shields.io/badge/-%20-72B7FF?style=flat-square) | Links, paths, hostnames, diagnostics |

---

## 2. Fallback Palette for Non-RGB Terminals (ANSI 16 / 256)

For environments without 24-bit TrueColor support (serial consoles, basic terminal emulators, microcontrollers):

| Token | ANSI 16 Color | Code (16) | Code (256) | Approximation |
| :--- | :--- | :---: | :---: | :--- |
| `background` | Black | `0` | `233` | `#121212` |
| `foreground` | Bright White | `15` | `255` | `#EEEEEE` |
| `surface` | Black | `0` | `234` | `#1C1C1C` |
| `surface_muted` | Bright Black | `8` | `235` | `#262626` |
| `primary` | Magenta | `5` | `135` | `#AF5FFF` |
| `secondary` | Bright Magenta | `13` | `205` | `#FF5FAF` |
| `accent` | Bright Cyan | `14` | `183` | `#D7AFFF` |
| `muted` | Bright Black | `8` | `245` | `#8A8A8A` |
| `selection` | Bright Black | `8` | `60` | `#5F5F87` |
| `border` | Bright Black | `8` | `238` | `#444444` |
| `error` | Red | `1` | `203` | `#FF5F5F` |
| `warning` | Yellow | `3` | `215` | `#FFAF5F` |
| `success` | Green | `2` | `114` | `#87D787` |
| `info` | Blue | `4` | `75` | `#5FAFFF` |

ANSI shell script ready to source: [`tokens/ansi/nyverune.sh`](tokens/ansi/nyverune.sh).

---

## 3. Token Formats (Copy & Paste)

All token files are generic and self-contained:

| Format | Files |
| :--- | :--- |
| **CSS / SCSS** | [`tokens/css/nyverune.css`](tokens/css/nyverune.css) · [`tokens/scss/_nyverune.scss`](tokens/scss/_nyverune.scss) |
| **Tailwind CSS** | [`tokens/tailwind/tailwind.preset.js`](tokens/tailwind/tailwind.preset.js) |
| **TOML** | [`tokens/toml/nyverune.toml`](tokens/toml/nyverune.toml) · [`tokens/toml/alacritty.toml`](tokens/toml/alacritty.toml) |
| **Lua** | [`tokens/lua/nyverune.lua`](tokens/lua/nyverune.lua) · [`tokens/lua/wezterm.lua`](tokens/lua/wezterm.lua) |
| **JSON / YAML** | [`tokens/json/nyverune.json`](tokens/json/nyverune.json) (RGB, HSL, ANSI 16/256) · [`tokens/yaml/nyverune.yaml`](tokens/yaml/nyverune.yaml) |
| **Shell / Multiplexer** | [`tokens/ansi/nyverune.sh`](tokens/ansi/nyverune.sh) · [`tokens/zsh/nyverune.zsh-theme`](tokens/zsh/nyverune.zsh-theme) · [`tokens/kdl/nyverune.kdl`](tokens/kdl/nyverune.kdl) |

---

## 4. Official Badges

Use these vector badges in GitHub READMEs, documentation, and project websites:

| Badge | Preview | Markdown Code |
| :--- | :---: | :--- |
| **Built with Nyverune** | ![](assets/badges/built-with-nyverune.svg) | `[![Built with Nyverune](https://raw.githubusercontent.com/nyverune/brand/main/assets/badges/built-with-nyverune.svg)](https://github.com/nyverune/brand)` |
| **Styled with Nyverune** | ![](assets/badges/styled-with-nyverune.svg) | `[![Styled with Nyverune](https://raw.githubusercontent.com/nyverune/brand/main/assets/badges/styled-with-nyverune.svg)](https://github.com/nyverune/brand)` |
| **Theme: Nyverune** | ![](assets/badges/theme-nyverune.svg) | `[![Theme Nyverune](https://raw.githubusercontent.com/nyverune/brand/main/assets/badges/theme-nyverune.svg)](https://github.com/nyverune/brand)` |
| **Ecosystem: Nyverune** | ![](assets/badges/ecosystem-nyverune.svg) | `[![Ecosystem Nyverune](https://raw.githubusercontent.com/nyverune/brand/main/assets/badges/ecosystem-nyverune.svg)](https://github.com/nyverune/brand)` |

---

## 5. Official Design Assets & Logos

All vector assets live in [`assets/`](./assets/) and are unified around the canonical Diamond Rune emblem:

| Asset | File | Description |
| :--- | :--- | :--- |
| **Horizontal Logo** | [`assets/logos/nyverune-logo.svg`](assets/logos/nyverune-logo.svg) | Canonical emblem + wordmark |
| **Vertical Logo** | [`assets/logos/nyverune-logo-vertical.svg`](assets/logos/nyverune-logo-vertical.svg) | Centered stacked lockup |
| **Monochrome White** | [`assets/logos/nyverune-logo-white.svg`](assets/logos/nyverune-logo-white.svg) | Clean white vector logo |
| **Monochrome Dark** | [`assets/logos/nyverune-logo-dark.svg`](assets/logos/nyverune-logo-dark.svg) | Clean obsidian vector logo |
| **Emblem Icon** | [`assets/icons/nyverune-icon.svg`](assets/icons/nyverune-icon.svg) | Standalone cybernetic diamond rune icon |
| **Wordmark** | [`assets/wordmarks/nyverune-wordmark.svg`](assets/wordmarks/nyverune-wordmark.svg) | Vector geometric wordmark |
| **Banner** | [`assets/banners/nyverune-banner.svg`](assets/banners/nyverune-banner.svg) | 1280×640 social preview & repository card |
| **Favicon** | [`assets/favicons/favicon.svg`](assets/favicons/favicon.svg) | Canonical 64×64 vector icon |
| **Pixel OLED** | [`assets/oled/oled-logo-128x32.svg`](assets/oled/oled-logo-128x32.svg) | 128×32 pixel-art OLED logo |

---

## 6. Visual Guidelines & Component Recipes

Detailed design philosophy, component recipes (web components, TUIs, diagnostic dialogs), and the **Three Golden Rules** are documented in [**`GUIDELINES.md`**](GUIDELINES.md).

---

## Nyverune Ecosystem

| Repository | Role |
| :--- | :--- |
| [**`nyverune/nyrui`**](https://github.com/nyverune/nyrui) | Declarative Rust TUI & dual-interface CLI framework |
| [**`nyverune/nysh`**](https://github.com/nyverune/nysh) | SSH identity & Git repository manager built with Nyrui |
| [**`nyverune/nyscope`**](https://github.com/nyverune/nyscope) | Lightweight source code size & hotspot analyzer built with Nyrui |
| [**`nyverune/nyvim`**](https://github.com/nyverune/nyvim) | AI-native Neovim distribution integrating `agy`, `nyscope`, `nysh`, and LazyGit |
| [**`nyverune/dotfiles`**](https://github.com/nyverune/dotfiles) | Arch Linux + Hyprland + Quickshell Wayland desktop environment |
| [**`nyverune/nyverune-corne`**](https://github.com/nyverune/nyverune-corne) | Custom 42-key Corne (crkbd) QMK firmware, combos, OLED & SVG diagrams |

---

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Nyverune.
