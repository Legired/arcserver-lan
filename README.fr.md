# ArcServer LAN

*[English](README.md)*

Serveur pour jeux d'arcade, **édition réseau local** : cartes Aime, Banapass et badges NFC, profils, records et
classements, pour une salle ou une soirée entre amis. Basé sur le fonctionnement d'ARTEMiS, réécrit en C# (.NET 8).

Ce dépôt ne contient **que les binaires** (dans les [releases](../../releases)) et la documentation.

- **Tutoriel complet (jeux pris en charge, installation, configuration LAN, émulateurs, cartes) :
  [TUTORIEL.md](TUTORIEL.md)**
- Windows : `ArcServer-LAN-<version>-win-x64.zip`, décompresser, régler `config/core.yaml`, lancer `start.bat`.
- Linux / Docker : `ArcServer-LAN-<version>-linux-x64.tar.gz` (service systemd et `docker-compose.yml` inclus).

## Jeux

Initial D Zero, Initial D 8 Infinity, 7 AAX et 6 AA, Initial D 4 / 5 export, Initial D THE ARCADE,
SEGA World Drivers Championship, Mario Kart Arcade GP DX (partiel), Wangan Midnight Maximum Tune 6 / 6R / 6RR, et
les profils par carte de Batman, Dirty Drivin', Fast & Furious, Wacky Races, Battle Gear 4 Tuned, F-Zero AX,
Club Kart, et les scores des classiques SEGA Model 2 / Model 3. Statut de chaque jeu dans le [tutoriel](TUTORIEL.md#1-jeux-pris-en-charge).

## Nouveau dans la 1.2.0

- Page **Jeux** dans l'administration : chaque jeu s'active ou se désactive, avec ses données gardées.
- Initial D 6 et 7 complétés, événements réglables sur le site (THE ARCADE, 8, 7, 6, Zero).
- Initial D THE ARCADE : l'arrêt au départ d'une course corrigé, versions 3.00 à 3.21 complétées.
- Nouveau site, classements de tous les jeux, scores des classiques SEGA (Supermodel).
- Inscription, nom et région du serveur, keychips.

Détails : [notes de version](https://github.com/Legired/arcserver-lan/releases/tag/v1.2.0-lan). Mise à jour depuis la 1.1.0 :
[tutoriel, section 10.2](TUTORIEL.md#102-mettre-à-jour-depuis-la-100-ou-la-110).

## Édition LAN

- Seules les machines du réseau local (10/8, 172.16/12, 192.168/16, loopback) sont servies ; tout le reste est refusé.
- Pas de combat en ligne (matching d'Initial D THE ARCADE et duel national d'Initial D 6 / 7 / 8 coupés, aucun relais UDP).
- Base SQLite intégrée, certificats créés au premier lancement : rien d'autre à installer.

Les jeux, leurs noms et leurs marques appartiennent à leurs éditeurs. Aucun fichier de jeu n'est inclus. Usage privé,
non commercial. Composants tiers : [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
