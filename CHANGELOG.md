# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `emote` keyboard shortcuts: `command-W` → `⌘-W`, `cmd-shift-Z` → `⌘-⇧-Z` (any of `cmd`/`command`, `cntl`, `optn`/`option`, `shft`/`shift`, with the key kept as typed)
- Interrobang substitution in every text transform (`flip`/`flip_text`, `rage_flip`, `table_flip`, `sarcasm`, `frustrated`, `confusable`, `strikethrough`, `underline`, `doubleunderline`, `italic`, `latex`, `chaos`): each `?!` or `!?` pair becomes ‽ (`?!?!` → `‽‽`, `!!?` → `!‽`). Available as `RageFlip::Interrobang.process`
- Flips turn `?` into `¿` and ‽ into the inverted interrobang ⸘
- `emote interrobangtext` (‽) and `latex '\interrobang'` (‽); `emote interrobang` still gives the ⁉️ emoji
- `latex` command that replaces LaTeX-style markup (`\int`, `\sqrt{x}`, `x^2`, `a_{n+1}`, `\frac{1}{2}`, Greek letters, relations, arrows) with Unicode symbols
- `emote` math symbols in a new `math` category: roots (`sqrt`/`radical` √, `cbrt` ∛, `fourthroot` ∜), integrals (`integral` ∫ and friends), `summation` ∑, `squared` ², `cubed` ³, `sup0`–`sup9`, `sub0`–`sub9`, and common relations like `plusminus` ±
- `emote celsius`, `fahrenheit`, `kelvin`, and `rankine` temperature unit symbols (℃ ℉ K °R)
- `italic` command that swaps letters for slanted Unicode alternatives, or script ones with `--script`
- `flip_text` command for flipping text without any emoticons
- `emote` command system with disapproval and animal+poop combinations
- `emote disapproval` outputs `(ಠ_ಠ)`
- `emote bullshit`, `catshit`, `dogshit`, `pandashit`, `horseshit`, `batshit` commands
- `emote list` to display all available emotes
- `table_flip` command with classic `(╯°□°)╯︵` and `┻━┻` emoticons

### Changed
- `latex` treats an unbraced run of digits after `^` or `_` as one script, so `2^1000` gives `2¹⁰⁰⁰` and `a_12` gives `a₁₂` (TeX would script only the first digit). Letters still take one character, and `\frac34` is unchanged.
- Text transforms now output ‽ where the input has `?!` or `!?`, and flips output `¿` for `?` (both used to pass through unchanged)
- `emote plusminus` and `emote minusplus` now return ± and ∓ instead of the compound ➕➖ / ➖➕ (`emote plus-minus` still gives ➕➖)

### Fixed
- **Windows Unicode Support**: Fixed clipboard handling of Unicode characters on Windows by implementing proper UTF-16LE encoding with BOM. This resolves issues where Unicode characters (rage flip emoticons, flipped text characters, emoji, accented characters, etc.) would not copy correctly to the Windows clipboard.

## [1.0.1] - 2025-10-04

### Added
- Persistent chaos level storage in `~/.chaos_level.txt`
- `chaos_level show` command to display current chaos level
- Chaos level minimum enforcement (cannot go below 1)

### Changed
- Chaos level now persists across terminal sessions and reboots
- Removed dependency on `CHAOS_LEVEL` environment variable

## [1.0.0] - 2025-10-03

### Added
- Version management and release automation

## [1.0.0] - 2025-10-03

### Added
- Initial release of RageFlip gem
- `rage_flip` command for upside-down text with rage emoticons
- `sarcasm` command for alternating case text
- `strikethrough` command for strikethrough formatting
- `underline` command for single underline formatting  
- `doubleunderline` command for double underline formatting
- `chaos` command for chaotic text with combining characters
- `chaos_level` command for controlling chaos intensity
- Cross-platform clipboard support (macOS, Linux, Windows)
- Comprehensive test suite
- Complete Ruby API for programmatic usage

### Features
- Unicode character mapping for upside-down text transformation
- Environment variable support for chaos level configuration
- Automatic clipboard copying for all commands
- Platform detection and appropriate clipboard tool usage