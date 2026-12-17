# ArcServer LAN

*[Français](README.fr.md)*

A server for arcade games, **local network edition**: Aime, Banapass and NFC badge cards, profiles, records and
rankings, for an arcade room or a game night with friends. Based on the way ARTEMiS works, rewritten in C# (.NET 8).

This repository contains **only the binaries** (in the [releases](../../releases)) and the documentation.

- **Complete guide (supported games, installation, LAN setup, emulators, cards):
  [TUTORIAL.md](TUTORIAL.md)** (in French: [TUTORIEL.md](TUTORIEL.md))
- Windows: `ArcServer-LAN-<version>-win-x64.zip`, unzip, set up `config/core.yaml`, run `start.bat`.
- Linux / Docker: `ArcServer-LAN-<version>-linux-x64.tar.gz` (systemd service and `docker-compose.yml` included).

## Games

Initial D Zero, Initial D 8 Infinity (and ID7 / ID6 card routes), Initial D 4 / 5 export, Initial D THE ARCADE,
SEGA World Drivers Championship, Mario Kart Arcade GP DX (partial), Wangan Midnight Maximum Tune 6 / 6R / 6RR, and
the per-card profiles of Batman, Dirty Drivin', Fast & Furious, Wacky Races, Battle Gear 4 Tuned, F-Zero AX and
Club Kart. Each game's status is in the [guide](TUTORIAL.md#1-supported-games).

## New in 1.1.0

- ArcServer can run on a cabinet's PC (the "master"): the `ports.store_monitor_bind` option in
  `config/id8.yaml`, with windowsloader's `SERVER_PORT_SHIFT = 10000` on each Initial D 6 / 7 / 8 cabinet.
  Not tested on a cabinet yet, and the windowsloader option is coming in a future release. See the
  [guide, section 5.1](TUTORIAL.md#51-arcserver-on-a-cabinets-pc-master). Without these settings, nothing changes.

## LAN edition

- Only machines on the local network (10/8, 172.16/12, 192.168/16, loopback) are served; everything else is refused.
- No online battles (Initial D THE ARCADE's matching is turned off, no UDP relay).
- Built-in SQLite database, certificates created on the first start: nothing else to install.

Games, names and trademarks belong to their owners. No game files are included. Private, non-commercial use.
Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
