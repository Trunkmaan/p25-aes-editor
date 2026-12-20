<!-- SPDX-License-Identifier: MIT -->

# P25 AES Codeplug Editor (test build)

This is a test build of the RadioFoundry Codeplug Editor from the `feat/p25-aes` branch. It adds P25 AES-256 keys
(key IDs in hex), a channel's transmit key and the Encrypt IDs option. It is not the official RadioFoundry site.

Open the editor: https://trunkmaan.github.io/p25-aes-editor/codeplug/

- Flash your radio with firmware built from the same branch. This page's firmware installer installs the latest
  RadioFoundry release, which does not have P25 AES.
- The editor runs entirely in your browser and talks to the radio over USB (Web Serial). Keys you enter never leave
  your computer.

These are static files built from RadioFoundry, which is MIT licensed; see `LICENSE` and `AUTHORS`.
