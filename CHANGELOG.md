# Lynx Theme Pro

✨ **Step Into the Light** ✨

A complete and versatile theme collection designed for optimal coding experience in both dark and bright environments. Lynx Theme Pro ships carefully calibrated colors, a 1280+ SVG icon pack, and an experimental Glassmorphism blur engine — built for excellent visibility and comfort in any lighting condition.

## Features

- **8 Beautiful Theme Variants**: Dark, Light, Night, Ghibli, Fury, Kiro, NVIM, and Blur 🧪
- **1280+ SVG Icons**: Three file/folder styles plus a dedicated System icon set
- **Universal Compatibility**: Perfect for coding in any lighting environment
- **Eye Comfort**: Warm, accessible palettes for extended coding sessions
- **Professional Design**: Thoughtfully crafted for long, focused work

  Discover more extensions [here](https://gohit.xyz/extensions)

## Changelog

Following VS Code best practices, Lynx Theme Pro uses semantic versioning for all releases.

<br>
<!-- --- -->

## [6.0.0] - 12/28/2026
 - [NEW] Theme called `09_Lynx-Rust-theme.json` and siport torust
 - [BETTER] 8 themes 
 
---

## [5.4.0] - 11/18/2026

### Rust support 🦀

- **TOML syntax colors**: all 8 themes now color `.toml` files (`Cargo.toml`, `clippy.toml`, `rustfmt.toml`, etc.). Each part — `[table]`, `[[array]]` tables, keys, strings, numbers, booleans, dates, escapes, and punctuation — gets a color from that theme's own palette.
  - Requires the **Even Better TOML** extension (`tamasfe.even-better-toml`). VS Code has no built-in TOML support, so without it `.toml` files stay plain text.
- **New Rust file icons (Style A)**: `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `rustfmt.toml`, and `rust-toolchain.toml`.
- **New Rust folder icons (Style A)**: `.cargo`, `crates`, `brand`, and `packaging`.

### Fixed

- **Style A**: `.clauderc`, `claude.json`, `claude.config.js`, `claude.config.json`, and `.claude.json` now show the Claude icon (previously no icon).
- **Style C**: `.snap` files now show the camera icon (previously no icon), and corrected the zip icon paths.

---
## [5.3.8] - 2026-11-09

- ADD new icon for ".atmignore"
- Better glass theme


---
## [5.3.6] - 2026-08-14
- **Lynx-cons-dark**: add new icon to `globals.css`.

---
## [5.3.5] - 2026-06-20
- **Lynx-cons-dark**: add icon and delete. skill, package, extension"/s".

---
## [5.3.3] - 2026-06-20

### Improved
- **Lynx Dark Theme**: Improved general colors.
- **Lynx NVIM Theme**: Added new minimap colors.

---
## [5.3.2] - 2026-06-17

### Added
- **New Icons**: F1 Icons.
- **Better**: Themes 01 to 07 & README.md.
- **New**: banner.webp.

---
## [5.2.2] - 2026-06-07

### Added
- **New Icons**: assets, shared, main.ts
- **Better**:  theme 1, button green

---
## [5.2.1] - 2026-05-27

### Added
- **New Icons**: Licence, GRAY THEME, SKILL.md , json skill
- **Better**:  color 1, 3 and 8
- **Better**:  url banner

---
## [5.1.1] - 2026-05-09

### Added
- **New Icons**: NOTES.md, CLAUDE.md, AGENTS.md,  agetns/ global.css

---
## [5.1.0] - 2026-05-09

### Added

- **Lynx Liquid Theme**: Upgraded Theme 08 to "Liquid Glass" (formerly "Blur") with enhanced transparent UI styling.
- **Icons**: Improved various icons for better clarity in light mode.
- **TypeScript Migration (Critical)**: Successfully migrated the extension's codebase from JavaScript to TypeScript for improved type safety, structural integrity, and maintainability.
- **Extended Localization**: Added Hindi and Arabic language support to the `README` files, expanding our multi-language documentation.
- **Custom Icons**: Designed and integrated premium custom SVG icons for `AGENTS.md`, `DESIGN.md`, and `CLAUDE.md` files to enhance file explorer visuals.
- **Developer Documentation**: Added `AGENTS.md` to document build commands, architecture, and core project conventions.

### Changed

- **Package Configuration Refactored**: Reorganized the `package.json` structure to improve readability, moving scripts and `devDependencies` after the `contributes` section.
- **Engine Requirements**: Updated the minimum VS Code engine requirement to `1.75.0`.

### Fixed

- **International Readme Fixes**: Standardized document headers and fixed spacing issues in all internationalized `README` files.
- **Issue Links**: Updated issue reporting links across documentation and package config to point to the correct new issue creation page.

---
## [5.0.0] - 2026-04-25

### Added

- **Lynx Blur Theme**: New theme variant (Theme 08) featuring cross-platform blur support for Linux, macOS, and Windows.
- **Full Multi-Language Support**: Documentation and extension now support 9 languages (ES, EN, ZH, DE, FR, JA, KO, PT, RU) for a global audience.
- **Translation Naturalization**: Refined all translated documents to ensure professional and native-sounding phrasing.
- **Style Fixes**: Resolved unwanted strikethrough decorations in markdown across all theme variants.

- **Documentation Overhaul**:
  - Redesigned **README** with a dynamic, professional language selector.
  - New high-level **Architecture** guide (`ARCHITECTURE.md`) detailing the hybrid engine logic.
  - Formalized **Contributing** guidelines and **Code of Conduct** for community standards.

---
## [4.4.1] - 2026-04-22

### Improved

- Refined **Lynx Fury Theme** (Theme 05) with aesthetic enhancements and better color balance.
- Enhanced gray icon set for improved clarity and consistent visual weight.
- Optimized dark mode color palette for better visibility and reduced eye strain.

### Added

- Added explorer arrows to the icon set for better navigation and folder state indication.

---
## [4.4.0] - 2026-04-20

### Added

- Introduced **Lynx Fury Theme** as a new dark variant with a bold, high-contrast visual identity.

### Changed

- Replaced **Lynx Coffee Theme** with **Lynx Fury Theme** in the active theme lineup.
- Maintained the catalog at 7 total theme variants after the lineup change.
- Updated release metadata and version references for `4.4.0`.

### Improved

- Refined Fury UI colors across title bar, side bar, activity bar, editor widgets, minimap, and scrollbars.
- Enhanced syntax readability with tuned comment and keyword colors.

---
## [4.3.0] - 2026-04-20

### Improved

- Modernized visual styling across the theme collection for a cleaner and more consistent interface.
- Refined key UI surfaces including menus, banners, activity bar, editor states, widgets, and selections.
- Improved syntax readability with better import/module path highlighting and token emphasis updates.

### Changed

- Refreshed older icons with updated designs for better consistency and clarity.
- Standardized icon tones and visual weight across existing icon sets.
- Refactored theme structure and formatting for improved maintainability.

### Added

- Added new icons to expand file and folder coverage across more project types.

---
## [4.2.0] - 2026-04-20

### Improved

- Refined the overall aesthetics across all themes for a cleaner and more consistent coding experience.
- Polished visual consistency in selection and interface accents.

### Changed

- Removed the Test theme from the current lineup.
- Theme count is now 7 variants.
- A new theme variant is planned for an upcoming release.

---
## [4.1.0] - 2026-02-16

  - new icons folders [state, settings, colors, screen]
  - new global.css Icon
  - better dark mode lines .md

---
## [4.0.2] - 2026-02-13

- New icons for (tabs)
- Updated name and description
- new icon for - skeleton

---
## [4.0.0] - 2026-02-07

- Better naming and improved icons
- New verified colors, tested theme
- Updated links

---
## [3.8.0] - 2026-01-25

- Material Icons support
- Improved icon set
- Updated architecture

---
## [3.3.25] - 2026-01-25

- support to `Expo`
- add Icons
- add new theme `8`

---
## [3.3.3] - 2025-12-04

- new update plus
- @gohitx

## [3.3.1] - 2025-10-13

### Improved

- Enhanced color schemes across all theme variants for better contrast and readability, optimizing syntax highlighting and UI elements for extended coding sessions.
- Updated repository links and documentation references for improved accessibility and easier navigation to resources and support materials.


---
## [3.3.0] - 2025-10-12

### Added

- **Dual Icon Pack System**: Introduced two distinct icon pack styles for enhanced personalization:
  - **Style A**: Original Lynx icon design with classic visual identity
  - **Style B**: New alternative icon pack with modern aesthetic
  - Users can now choose their preferred icon pack style through VS Code settings for a customized visual experience in the file explorer
- New icon support for cloud services and AI platforms including:
  - Cloud service icons (AWS, Azure, GCP, etc.)
  - Kiro platform icons
  - Google Gemini icons
  - Additional AI/ML service icons for improved visual identification

---

## [3.2.2] - 2025-10-04

### Fixed

- Corrected button color inconsistencies across all theme variants, ensuring proper contrast ratios and visual hierarchy for primary, secondary, hover, and active states in both dark and light modes.


---

## [3.2.1] - 2025-10-03

### Improved

- Enhanced SCSS icons for better visual clarity and distinction in the file explorer, applying modern styling and improved color contrast for easier file identification.
- Refined button colors across all theme variants for improved visual hierarchy and user interaction, including primary, secondary, and hover states with optimized contrast ratios for better accessibility and modern aesthetic appeal.
- Updated floating AI input colors for enhanced readability and modern appearance, including background, foreground, and border styling for better integration with the editor interface.
- Modified loading line/progress bar colors to provide clearer visual feedback during AI operations, with improved contrast and animation visibility across all theme variants.
- Refined bracket pair colors (`{}`) in NVIM theme for better code structure visualization and improved nesting level distinction with optimized color contrast.

---

## [3.1.0] - 2025-09-03

### Improved

- Enhanced README box background with subtle gradients and improved contrast for better readability and a more polished appearance across all theme variants.
- Refined terminal text colors, including foreground and background shades, to boost visibility, reduce eye strain, and ensure optimal readability in both dark and light environments.

---

## [3.0.3] - 2025-09-02

### Improved

- Enhanced Git-related colors for better visibility in diff views, including added (green), modified (yellow), and deleted (red) lines, to improve code review experience across all theme variants.
- Refined README file colors, such as headings, links, and code blocks, for enhanced readability and aesthetic appeal in markdown previews, ensuring consistent contrast and comfort in both dark and light modes.

---

## [3.0.2] - 2025-09-01

### Changed

- Updated the color of AI suggestions appearing in the code (editor) from green to transparent blue for improved visibility and reduced distraction, without affecting the panel display.

### Improved

- Enhanced Prettier icon color for better visibility and distinction in the editor interface, applying a more vibrant and recognizable hue to improve user experience when using the Prettier extension.
- Updated warning colors to a darker yellow shade approaching orange (e.g., `#D97706`) across relevant UI elements like `list.warningForeground`, `minimap.warningHighlight`, and `notificationsWarningIcon.foreground` for improved contrast and reduced eye strain in warning scenarios.
- Refined terminal text color to `#ffffff` for enhanced readability and clarity in the terminal panel, ensuring better visibility in dark environments.

### Fixed

- Minor adjustments to color consistency in warning-related elements to align with the updated darker yellow-orange palette.

---

## [3.0.0] - 2025-08-28

### Added

- **Lynx NVIM Theme**: New theme variant inspired by Neovim aesthetics, featuring a sleek dark palette optimized for terminal-like coding environments. Includes enhanced syntax highlighting for better code readability and a focus on minimalistic design elements for distraction-free development.

### Improved

- Enhanced all 6 existing theme variants (Dark, Light, Night, Ghibli, Coffee, and KIRO) with modern refinements:
  - Updated color palettes for improved contrast and eye comfort during long coding sessions
  - Refined syntax highlighting with more distinct and intuitive color schemes
  - Optimized background and foreground colors to reduce strain in extended work periods
  - Improved accessibility with better WCAG compliance for text readability
  - Fine-tuned UI elements (e.g., status bars, sidebars, and tabs) for a more polished, professional look
- Comprehensive README improvements:
  - Added detailed installation and setup guides for all theme variants
  - Included screenshots and visual previews of each theme
  - Expanded feature descriptions with tips for long-work productivity
  - Added troubleshooting section for common theme-related issues
  - Updated contribution guidelines and links to the new NVIM theme documentation

### Changed

- Minor adjustments to theme metadata for better VS Code integration and performance
- Updated theme descriptions to emphasize modern design and long-session comfort

### Fixed

- Resolved minor color inconsistencies across theme variants for uniform user experience
- Fixed potential rendering issues in high-contrast environments

---

## [2.8.1] - 2025-08-11

### Improved

- Enhanced comment colors for better readability and distinction in all theme variants, especially in dark mode
- Refined the status bar color (bottom bar) after running the project, making it more noticeable in dark mode
- Improved JavaScript icons for greater clarity and visual appeal
- Adjusted color palette to use more distinct tones, reducing confusion between similar elements while coding

---

## [2.7.3] - 2025-08-03

### Changed

- Updated `"terminalCursor.foreground"` color to green (`#57b689`) for improved visibility in all theme variants:
  - Lynx Dark Theme Pro
  - Lynx Light Theme Pro
  - Lynx Night Theme Pro
  - Lynx Ghibli Theme Pro
  - Lynx Coffee Theme Pro
  - Lynx KIRO Theme Pro
- The terminal cursor now adapts to a consistent green shade across all six themes for better contrast and user experience

---

## [2.7.2] - 2025-08-03

### Added

- New folder icon for directories named `gif` and `gifs`, improving visual identification of folders containing GIF files

### Changed

- Made the folder icon for "icon/icons" more turquoise, updating its color from blue for better distinction

---

## [2.7.1] - 2025-08-02

### Changed

- Updated Lynxjs icons to higher quality SVG versions for improved clarity and scalability
- Changed the "JS" or "JavaScript" logo to a new, modern design

### Added

- Introduced dark mode support for AstroJS/Astro for a better coding experience in low-light environments
- Added a new dark mode icon for "SVG" to enhance visibility in dark themes

---

## [2.6.0] - 2025-08-01

### Improved

- Enhanced scrollbar colors for better visibility and user experience:

  - Updated scrollbar slider background with improved transparency
  - Refined hover and active states for smoother interactions
  - Optimized shadow effects for better depth perception

- Improved editor find/search functionality colors:
  - Enhanced find match background and border colors for better contrast
  - Refined find match highlight colors for improved readability
  - Optimized find range highlight background for clearer selection visibility

### Added

- New minimap and overview ruler enhancements:
  - `editorOverviewRuler.findMatchForeground`
  - `minimap.findMatchHighlight`
  - `editorOverviewRuler.rangeHighlightForeground`

---

## [2.5.0] - 2025-07-28

### Changed

- Refactored codebase for improved structure and readability
- Added more descriptive comments throughout the code
- Reorganized code sections for better maintainability
- Refactored all theme variants for improved consistency, readability, and overall user experience
- Enhanced and fine-tuned each of the 6 themes with additional improvements and optimizations

### Added

- Added `ARCHITECTURE.md` to document the project's structure and design decisions
- Added `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md` files to guide community contributions and maintain project standards

---

## [2.1.1] - 2025-07-26

### Added

- **Lynx KIRO Theme**: New theme inspired by KIRO aesthetics, designed to provide a unique and modern coding experience

### Changed

- Minor documentation update to include the new Lynx KIRO theme

### Fixed

- Minor formatting corrections in configuration files

---

## [2.1.0] - 2025-07-25

### Added

- New section in the README highlighting useful extensions from the Lynx ecosystem
- Minor documentation improvements for easier navigation and feedback contribution

### Fixed

- 🐛 Resolved icon issue by updating the JSON configuration path from `./icon-themes/lynx-pro-icons.json` to `./icon-themes/lynx-icons.json`
- Minor formatting corrections in documentation files

---

## [2.0.9] - 2025-07-24

### Changed

- Cleaned up the `assets` folder by removing unused images: `banner-before.png`, `icon2.png`, and `support.png`
- Renamed `lynx-pro-icons.json` to `lynx-icons.json` in the `/icons-theme` directory

### Added

- Added `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md` files to the project

---

## [2.0.6] - 2025-07-23

### Added

- New ⭐️ icon added to the README to highlight the project
- Full icon set integration for improved visual consistency

### Changed

- Repository name updated from **"Lynx Theme"** to **"Lynx Theme Pro"**

### Fixed

- Minor bugs fixed to improve overall stability
- Theme variant switching experience optimized

---

## [2.0.0] - 2025-06-18

### Added

- Complete icon set integration for enhanced visual consistency
- Improved theme variant switching experience

### Fixed

- Night Theme: Complete refactor for better readability and eye comfort
- Enhanced color accuracy across all theme variants

---

## [1.9.6] - 2025-06-17

### Added

- **Lynx Coffee Theme Pro**: New warm, coffee-inspired variant perfect for cozy coding sessions
- **Lynx Night Theme Pro**: Enhanced dark variant optimized for late-night coding

### Fixed

- Dark Theme: Improved syntax highlighting and contrast ratios
- Light Theme: Better text visibility and reduced eye strain
- Ghibli Theme: Enhanced color palette consistency and readability

---

## [1.1.1] - 2025-06-15

### Changed

- Complete code refactoring for improved performance and maintainability
- Enhanced README documentation with better installation and usage instructions

### Added

- Prettier integration support for better code formatting experience

---

## [0.6.0] - 2025-05-31

### Added

- **Ghibli Theme**: New theme variant inspired by Studio Ghibli aesthetics

### Fixed

- Light Theme: Improved readability and contrast adjustments

---

## [0.2.2] - 2025-04-24

### Added

- **Lynx Light Theme**: Professional light variant for bright environment coding

---

## [0.0.2] - 2025-04-22

### Added

- **Lynx Dark Theme Pro**: Enhanced dark theme with professional color scheme and improved syntax highlighting

---

## [0.0.1] - 2025-03-13

### Initial Release

- Initial release of Lynx Theme Pro
- Basic dark theme implementation
- Core theme infrastructure and settings
