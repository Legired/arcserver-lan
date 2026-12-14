# ArcServer LAN

Serveur pour jeux d'arcade, **édition réseau local** : cartes Aime, Banapass et badges NFC, profils, records et
classements, pour une salle ou une soirée entre amis. Basé sur le fonctionnement d'ARTEMiS, réécrit en C# (.NET 8).

Ce dépôt ne contient **que les binaires** (dans les [releases](../../releases)) et la documentation.

- **Tutoriel complet (jeux pris en charge, installation, configuration LAN, émulateurs, cartes) :
  [TUTORIEL.md](TUTORIEL.md)**
- Windows : `ArcServer-LAN-<version>-win-x64.zip`, décompresser, régler `config/core.yaml`, lancer `start.bat`.
- Linux / Docker : `ArcServer-LAN-<version>-linux-x64.tar.gz` (service systemd et `docker-compose.yml` inclus).

## Jeux

Initial D Zero, Initial D 8 Infinity (et routes carte ID7 / ID6), Initial D 4 / 5 export, Initial D THE ARCADE,
SEGA World Drivers Championship, Mario Kart Arcade GP DX (partiel), Wangan Midnight Maximum Tune 6 / 6R / 6RR, et
les profils par carte de Batman, Dirty Drivin', Fast & Furious, Wacky Races, Battle Gear 4 Tuned, F-Zero AX,
Club Kart. Statut de chaque jeu dans le [tutoriel](TUTORIEL.md#1-jeux-pris-en-charge).

## Nouveau dans la 1.1.0

- ArcServer peut tourner sur le PC d'une borne (le « master ») : option `ports.store_monitor_bind` dans
  `config/id8.yaml`, avec `SERVER_PORT_SHIFT = 10000` de windowsloader sur chaque borne Initial D 6 / 7 / 8.
  Pas encore testé sur borne, et l'option windowsloader arrive dans une prochaine release. Voir le
  [tutoriel, section 5.1](TUTORIEL.md#51-arcserver-sur-le-pc-dune-borne-master). Sans ces réglages, rien ne change.

## Édition LAN

- Seules les machines du réseau local (10/8, 172.16/12, 192.168/16, loopback) sont servies ; tout le reste est refusé.
- Pas de combat en ligne (matching d'Initial D THE ARCADE coupé, aucun relais UDP).
- Base SQLite intégrée, certificats créés au premier lancement : rien d'autre à installer.

---

## English

**ArcServer LAN** is an arcade game server (Aime / Banapass / NFC cards, profiles, records) for a local network
only: no online play, and only private-network clients are served. This repository holds the binaries (see
Releases) and the documentation; the full guide is in French: [TUTORIEL.md](TUTORIEL.md). Quick start: unzip, set
`server.hostname` in `config/core.yaml` to the server's LAN IP, run `start.bat` (Windows) or `start.sh` /
`docker compose up -d --build` (Linux).

Games, names and trademarks belong to their owners. No game files are included. Private, non-commercial use.
Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
