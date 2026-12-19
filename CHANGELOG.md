# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- CI builds with the oldest supported ESPHome version (2026.9.1), the current release and the
  beta, daily instead of weekly. Warnings and errors of the component show up as annotations
  on the run.

## [1.5.3] - 2026-12-19

### Fixed

- Compiles with ESPHome 2026.12 again: received timings are now a `std::span`
  (`RawTimingsView`) instead of a `std::vector`. Older ESPHome versions still work.
- No deprecation warnings for `get_name()` with ESPHome 2026.11 and newer, which will remove
  it in 2027.5. Log messages use `get_log_name()` there.
- `receiver_id` works with ESPHome before 2026.10 again, which has no
  `remote_base.add_listener()` yet (#1).

### Changed

- README: required ESPHome version (2026.9 or newer) and the tested versions.

## [1.5.2] - 2026-10-28

### Changed

- README: teaching a further Warema remote with the hub in place of the main remote, step by
  step, including reading the code of the new remote for `additional_remotes`.

## [1.5.1] - 2026-10-28

### Fixed

- Code formatted with clang-format and ruff, so the CI passes again. No functional change.

## [1.5.0] - 2026-10-28

### Added

- The learn key L of the remote is recognized: received telegrams show `LEARN` instead of
  `UNKNOWN`, events fire `learn` and `on_unassigned` passes `learn` as key. L sends the
  command bits of OPEN with the suffix `100`.
- Button platform with a `learn` button: it sends the learn key L with the codes of a cover
  for `duration` (default 5 s), like holding L on that remote, pressing again stops it. With
  the codes of the main remote it opens learn mode of the blind, e.g. to teach a further
  remote. With an own code for the cover, the hub can be taught as a further remote or as
  main channel. The button is internal by default, so only the web server of the ESP shows
  it, not Home Assistant. The README describes the learn mode of Warema EWFS receivers.
- The hub logs a random code for a new remote at startup.

## [1.4.0] - 2026-10-28

### Added

- Cover option `additional_remotes` for further remotes programmed to the same blind. Their
  keys count for the cover: it follows them, the log and the text sensor show its name,
  events with `cover_id` fire, and `on_unassigned` no longer runs for them. Sending still uses
  the cover's own codes only.

## [1.3.1] - 2026-10-26

### Changed

- Covers log their position at debug level when they start, stop, reach an end position or
  follow the remote, e.g. `'Living room' stopping at 65%`. ESPHome itself logs positions only
  at verbose level.

### Fixed

- No "took a long time for an operation" warning when sending on the ESP8266, where sending
  a telegram blocks for about 77 ms. The hub warns only above 100 ms.

## [1.3.0] - 2026-10-25

### Added

- Covers follow the keys pressed on the original remote (`follow_remote`, default on), so
  their state in Home Assistant stays right. The opposite key stops a moving cover, like the
  motor does. Nothing is sent for this.
- Cover option `members` for channels that move several blinds, e.g. "all": the members
  follow the channel, from Home Assistant or the remote, without sending anything.
- Hub trigger `on_unassigned` for received telegrams of channels without cover or event, with
  `key`, `command`, `devicecode1`, `devicecode2` and `description`, e.g. to notify about a new
  remote in Home Assistant.
- Default names for the switch ("Show Warema codes") and the text sensor ("Received Warema
  code"), so `name` can be left out.

### Changed

- The switch only shows or hides received codes in the log and the text sensor. Events and
  covers following the remote work regardless of it. Before, it turned off all receiving.

## [1.2.0] - 2026-10-25

### Added

- Event platform: fires `open`, `close`, `stop` or `function_a` to `function_c` in Home
  Assistant for each key pressed on a remote channel, given by `cover_id` or its codes.
- Received telegrams name the configured covers they address, in the log and the text sensor,
  e.g. `(cover: Bathroom)` or `(no cover configured)`.

## [1.1.0] - 2026-10-25

### Added

- Decoding of telegrams from the original remote with an optional `remote_receiver`
  (`receiver_id` on the hub). Received codes are logged, ready to copy into a cover.
- A hub without transmitter works as a receiver-only sniffer; `transmitter_id` is optional now.
- Switch platform to turn decoding of received telegrams on and off from Home Assistant.
- Text sensor platform showing the last received code in Home Assistant.
- The function keys A, B and C of the remote are recognized (`FUNCTION_A` to `FUNCTION_C`).
- Config check: a receiver with `idle` below 7 ms is rejected, it would cut the telegrams at
  their syncs.
- Cover option `reverse_delay` (default 1 s), the pause before reversing a moving cover.
- Own transmissions are recognized by content, not only by timing, so their echo is not
  reported as received even when the loop is delayed after sending.
- README: reading the codes, recommended receiver settings, setup photo, credits,
  German translation.

### Fixed

- A new command for a cover replaces its pending repetitions. Before, e.g. a STOP shortly
  after an OPEN was sent alternately with the remaining OPEN repetitions, so the blind could
  start moving again.
- Reversing a moving cover sends STOP first and the new direction after it. Warema receivers
  stop on the opposite command, so the blind stopped while Home Assistant assumed it reversed.
- Toggle after a STOP reverses the last movement. Before, it always closed the cover.
- The send queue is limited to 32 telegrams, so a flood of commands cannot exhaust the memory.
- `open_duration` and `close_duration` of 0 are rejected; they made the computed position invalid.

## [1.0.1] - 2026-10-25

No functional changes.

### Added

- GPL-3.0 license.
- CI: lint and compile for ESP32 (ESP-IDF) and ESP8266 (Arduino).
- README: hardware and wiring, disclaimer.

### Changed

- Code formatted with ESPHome's clang-format and ruff settings.

## [1.0.0] - 2026-10-25

First release as an ESPHome external component.

### Changed

- **Breaking:** The component moved to `components/warema_cover_hub/`.
- **Breaking:** `transmitter_pin` is replaced by a `remote_transmitter` and `transmitter_id`.
  Set `carrier_duty_percent: 100%` on the transmitter.
- Telegrams are sent through ESPHome's `remote_transmitter`; works with Arduino and ESP-IDF.
- `warema_cover_hub_id` on covers is optional when there is only one hub.
- Fixed pause between telegrams (telegram duration + 10 ms), safe with the non-blocking
  transmitter on the ESP32.

### Removed

- **Breaking:** The hub's `name` option.
- The `rc-switch` library.

## [0.1.0] - 2025-11-08

First tagged version, before the restructuring.

[Unreleased]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.5.3...HEAD
[1.5.3]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/tombrain/esphome-warema-cover-hub/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/tombrain/esphome-warema-cover-hub/releases/tag/v0.1.0
