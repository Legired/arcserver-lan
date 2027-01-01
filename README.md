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

Initial D Zero, Initial D 8 Infinity, 7 AAX and 6 AA, Initial D 4 / 5 export, Initial D THE ARCADE,
SEGA World Drivers Championship, Mario Kart Arcade GP DX (partial), Wangan Midnight Maximum Tune 6 / 6R / 6RR, and
the per-card profiles of Batman, Dirty Drivin', Fast & Furious, Wacky Races, Battle Gear 4 Tuned, F-Zero AX and
Club Kart, and the scores of the SEGA Model 2 / Model 3 classics. Each game's status is in the [guide](TUTORIAL.md#1-supported-games).

## New in 1.2.0

- **Games** page in the administration: each game can be turned on or off, with its data kept.
- Initial D 6 and 7 completed, events set on the website (THE ARCADE, 8, 7, 6, Zero).
- Initial D THE ARCADE: the stop at the start of a race is fixed, versions 3.00 to 3.21 completed.
- New website, rankings for every game, scores of the SEGA classics (Supermodel).
- Sign-up, server name and region, keychips.

Details: [release notes](https://github.com/Legired/arcserver-lan/releases/tag/v1.2.0-lan). Updating from 1.1.0:
[guide, section 10.2](TUTORIAL.md#102-updating-from-100-or-110).

## LAN edition

- Only machines on the local network (10/8, 172.16/12, 192.168/16, loopback) are served; everything else is refused.
- No online battles (Initial D THE ARCADE's matching and Initial D 6 / 7 / 8's national duel are off, no UDP relay).
- Built-in SQLite database, certificates created on the first start: nothing else to install.

Games, names and trademarks belong to their owners. No game files are included. Private, non-commercial use.
Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
