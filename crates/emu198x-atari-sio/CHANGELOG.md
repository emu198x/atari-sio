# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/emu198x/atari-sio/compare/emu198x-atari-sio-v0.1.1...emu198x-atari-sio-v0.1.2) - 2026-12-30

### Performance

- let the compiler fold the SIO bus's per-cycle work into the machine's loop

## [0.1.1] - 2026-11-30

### Changed

- Released from its own repository, [emu198x/atari-sio](https://github.com/emu198x/atari-sio), with its history. Adds tests for bytes past the command frame, a drive plugged in mid-frame, and a disk for a drive number the bus lacks; no change in behaviour.

## 0.1.0

### Added

- The Atari 8-bit SIO bus at byte granularity: command frames, the
  acknowledge, complete and error replies, checksums, and disk drives that
  answer from numbered sectors with a write-protect tab.
- First release under the `emu198x-atari-sio` name. Until now the crate was
  `atari-sio`, versioned with the Emu198x suite and unpublished.
