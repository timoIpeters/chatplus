# Changelog

All notable changes to Chat Plus are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.2] - 2026-12-03

### Changed

- No game version limit: the mod stays enabled after game updates. Checked against Farever 0.4.0.34385.

### Fixed

- Chat commands and the mod's messages work again on Farever 0.4.0.34385. They failed with "Access violation".
- Resizing the chat, `/invite` and `/friend` work again on Farever 0.4.0.34385. They failed with "Can't cast ... to hl.BaseType".

## [1.2.1] - 2026-12-03

### Changed

- Supports Farever up to 0.3.1.32082. Newer game versions disable the mod until a tested release follows.

## [1.2.0] - 2026-11-26

### Changed

- Commands of other mods follow the HLX Core convention: mods register in the Registry bucket `mods` and receive their commands on `command.execute.<id>.<name>`. Other mods can answer in the chat by publishing a text on `chat.print`.
- Mods are numbered by their id for shared commands, usually the folder name.

### Fixed

- Mods that register their commands as `Array<Dynamic>` show up in `/help`.

## [1.1.0] - 2026-11-23

### Added

- `/help` lists the commands of other mods, each mod under its own heading.
- Commands that several mods share get numbers (`/roll:1`, `/roll:2`). A plain command runs the first mod, or waits for a pick when "Auto-pick a mod for shared commands" is off.
- Headings in the mod's chat notes are shown in gold.

### Fixed

- `/clear` also removes the red error lines.

## [1.0.0] - 2026-11-21

### Added

- Timestamps in front of every player message, in the channel's color.
- Chat messages and whisper channels kept across character switches, with an optional line marking the switch.
- Resizable chat: drag its top edge, right edge or top-right corner. The size is saved.
- A closed chat stays closed across dungeons, map changes and character switches.
- Chat commands `/w`, `/invite`, `/leave`, `/ignore`, `/unignore`, `/friend`, `/clear`, `/help` and `/chatplus`.
- Address book of every player you meet, kept across game restarts, so `/w` and `/invite` find players by name.
- Settings page in Esc → Mod Settings (with Better Mod Settings).
- English and German texts, following the game's language.
- Check at start that the game still has everything the mod uses, with missing parts shown in the chat.

[1.2.2]: https://github.com/timoIpeters/chatplus/releases/tag/v1.2.2
[1.2.1]: https://github.com/timoIpeters/chatplus/releases/tag/v1.2.1
[1.2.0]: https://github.com/timoIpeters/chatplus/releases/tag/v1.2.0
[1.1.0]: https://github.com/timoIpeters/chatplus/releases/tag/v1.1.0
[1.0.0]: https://github.com/timoIpeters/chatplus/releases/tag/v1.0.0
