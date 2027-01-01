# ArcServer LAN : le tutoriel complet

*[English](TUTORIAL.md)*

ArcServer est un serveur pour jeux d'arcade : il garde les cartes des joueurs (Aime, Banapass, badges NFC),
leurs profils et leurs records, et répond aux bornes à la place des serveurs d'origine qui n'existent plus.
Il reprend le fonctionnement d'[ARTEMiS](https://gitea.tendokyu.moe/Hay1tsme/artemis), réécrit en C# (.NET 8),
avec des jeux en plus.

Cette **édition LAN** est faite pour une salle, un garage ou une soirée entre amis : tout reste sur ton réseau
local.

- Seules les machines de ton réseau local sont servies : `10.x.x.x`, `172.16.x.x` à `172.31.x.x`, `192.168.x.x`,
  `127.0.0.1` et les adresses link-local. Toute connexion venant d'Internet est refusée, sur tous les ports
  (HTTP, Aime, bases des jeux, UDP).
- Pas de combat en ligne : le matching en ligne d'Initial D THE ARCADE répond « pas d'adversaire », le duel
  national d'Initial D 6, 7 et 8 est coupé, et aucun relais UDP n'est ouvert. Le serveur n'envoie rien sur
  Internet. Les combats en magasin (bornes reliées entre elles en LAN) ne passent pas par le
  serveur et restent possibles.
- Les en-têtes `X-Forwarded-For` sont ignorés (pas de proxy, pas de nom de domaine public).
- Les certificats et clés nécessaires sont créés tout seuls au premier lancement (pas besoin d'OpenSSL).
- La base de données est un simple fichier SQLite : rien à installer.

---

## Sommaire

1. [Jeux pris en charge](#1-jeux-pris-en-charge)
2. [Ce qu'il te faut](#2-ce-quil-te-faut)
3. [Installation](#3-installation) : Windows, Linux, Docker
4. [Configuration du serveur](#4-configuration-du-serveur)
5. [Ports et pare-feu](#5-ports-et-pare-feu) : et [ArcServer sur le PC d'une borne](#51-arcserver-sur-le-pc-dune-borne-master)
6. [Premier lancement et vérifications](#6-premier-lancement-et-vérifications)
7. [Brancher les jeux](#7-brancher-les-jeux) : windowsloader, linuxloader, Flycast, Dolphin, bornes réelles
8. [Cartes, badges NFC et lecteurs](#8-cartes-badges-nfc-et-lecteurs)
9. [Le site web et l'administration](#9-le-site-web-et-ladministration) : comptes, page Jeux, événements, nom et région, keychips
10. [Sauvegarde, mise à jour, MariaDB](#10-sauvegarde-mise-à-jour-mariadb)
11. [Dépannage](#11-dépannage)
12. [Licences](#12-licences)

---

## 1. Jeux pris en charge

Statuts : **OK** = joué sur de vraies bornes, de la carte jusqu'au serveur. **OK sur PC** = le vrai jeu joué sur un
PC avec windowsloader contre cette édition (carte neuve, course, résultat gardé), pas encore sur une borne. **Partiel** = la carte et le profil
marchent, certaines fonctions sont seulement acquittées. **Non testé** = le code est là mais n'a pas été essayé
sur une borne.

### SEGA / Namco (ALL.Net)

| Jeu | Code jeu | Module | Statut | Remarques |
|---|---|---|---|---|
| Initial D Arcade Stage Zero | SDDF | `idz` | OK | UserDB binaire, news de la borne |
| Initial D Arcade Stage 8 Infinity | SBZZ | `id8` | OK | server box UDP, base de la salle (STORE_DB), carte de 2 Ko gardée sur le serveur, classements, événements réglés sur le site. Rejoué avec la 1.2.0 |
| Initial D Arcade Stage 7 AAX | SBYD | `id8` | OK sur PC | toutes les demandes du jeu ont une réponse, carte gardée sur le serveur, place au contre-la-montre |
| Initial D Arcade Stage 6 AA | SBUU | `id8` | OK sur PC | toutes les demandes du jeu ont une réponse, carte gardée sur le serveur ; course d'histoire jouée, contre-la-montre non essayé |
| Initial D Arcade Stage 4 / 5 (versions export) | SBJJ, SBPF, SBNK, SBML, SBTS, SBQZ, SBRY | `id45` | OK | protocole INID, la carte est gardée sur le serveur |
| Initial D THE ARCADE (1.50 à 3.21, saisons 1 à 5) | SDGT | `idac` | OK sur PC (3.00) | **sans combat en ligne** dans cette édition ; demande les données IDAC d'ARTEMiS (voir 4.3) et le port 271 |
| SEGA World Drivers Championship | SDDS | `swdc` | OK | pas de serveur de matching : pas de courses en réseau |
| Mario Kart Arcade GP DX | SBZB | `mkdx` | Partiel | carte Banapass, profil, avatar ; les autres requêtes sont acquittées et notées dans le log |
| Wangan Midnight Maximum Tune 6 / 6R / 6RR | SBWJ | `wangan` | OK | carte Banapass, serveur protobuf HTTPS sur son propre port (9002) |

Wangan Midnight Maximum Tune 5 / 5DX+ ne sont pas servis par cette édition.

### Jeux sans réseau d'origine : profils par carte (module `rawthrills`)

Ces jeux n'avaient pas de serveur. L'émulateur lit la carte posée sur le lecteur et range le fichier de profil
du jeu sur ArcServer, sous le code de la carte : le profil suit le joueur d'une borne à l'autre.

| Jeu | Émulateur | Statut | Remarques |
|---|---|---|---|
| Batman (Raw Thrills) | windowsloader | OK | le code PIN du clavier est tapé à partir de la carte Aime |
| Dirty Drivin' | windowsloader | OK | code PIN remplacé par la carte |
| The Fast and the Furious / Drift / SuperCars | windowsloader | OK | code PIN remplacé par la carte |
| Wacky Races | windowsloader | OK | mot de passe remplacé par la carte |
| Battle Gear 4 Tuned | windowsloader | OK | serveur NESYS (voitures, plaques) ; règles de progression maison, l'original est inconnu |
| F-Zero AX | Dolphin + pont FZeroCard | OK | carte Triforce rangée sur le serveur |
| Club Kart | Flycast + pont ClubKartCard | OK | carte magnétique rangée sur le serveur |
| Wangan Midnight Maximum Tune 3 / 3DX+ | linuxloader | Non testé | cartes magnétiques ; envoi au serveur pas encore vérifié |

### Classiques SEGA Model 2 / Model 3 (module `supermodel`), nouveau en 1.2.0

Daytona USA, Sega Rally, Scud Race et les autres jeux Model 2 et Model 3 lancés par Supermodel : les meilleurs scores
de toutes les bornes sont réunis dans les tableaux du jeu et sur le site. Il faut une version de Supermodel qui a
l'option `-score-server` (voir 7.6) ; la version officielle ne l'a pas. Non testé dans l'édition LAN.

**Limite commune :** pour lire de vrais badges, il faut un émulateur qui gère un lecteur NFC (windowsloader,
linuxloader, Flycast ou Dolphin avec leur pont carte). Sans lecteur, windowsloader peut aussi poser une carte
virtuelle (un numéro tapé dans ses options).

---

## 2. Ce qu'il te faut

- **Un PC serveur** allumé pendant les parties : Windows 10/11 64 bits, ou Linux 64 bits (Debian, Ubuntu…),
  ou n'importe quelle machine avec Docker. Un vieux PC ou un mini-PC suffit (200 Mo de RAM).
- **Une IP fixe** pour ce PC sur ton réseau (réservation DHCP dans ta box, ou IP manuelle). Dans ce tutoriel,
  on prend **`192.168.1.50`** comme exemple : remplace-la partout par la tienne.
  - Windows : `ipconfig` dans une invite de commandes, ligne « Adresse IPv4 ».
  - Linux : `ip -4 addr`.
- **Les bornes ou PC de jeu sur le même réseau** (même box ou même switch).
- Pour les cartes réelles : un lecteur NFC (voir [section 8](#8-cartes-badges-nfc-et-lecteurs)).

Rien d'autre : le runtime .NET est inclus dans les archives Windows et Linux.

---

## 3. Installation

Télécharge l'archive de ton système dans la [page des releases](../../releases) :

| Archive | Pour |
|---|---|
| `ArcServer-LAN-<version>-win-x64.zip` | Windows 10/11 64 bits |
| `ArcServer-LAN-<version>-linux-x64.tar.gz` | Linux 64 bits, natif ou Docker |

Chaque archive contient :

```
ArcServer(.exe)          le serveur
config/                  les réglages (core.yaml + un fichier par jeu)
data/                    la base SQLite, créée au premier lancement
titles/idac/data/        à remplir pour Initial D THE ARCADE (voir 4.3)
titles/idac/data-arcserver/  nos fichiers d'événements d'IDAC, à copier par-dessus
TUTORIEL.md, TUTORIAL.md ce tutoriel, en français et en anglais
ArcServerManager.exe     (Windows) le serveur dans une fenêtre, au choix à la place de start.bat
start.bat / start.sh     lancement
open-firewall.bat        (Windows) ouvre les ports
arcserver.service        (Linux) service systemd
Dockerfile, docker-compose.yml   (Linux) Docker
```

### 3.1 Windows

1. Décompresse le zip dans un dossier simple, par exemple `C:\ArcServer` (évite `Program Files`).
2. Ouvre `config\core.yaml` avec le Bloc-notes et mets l'IP de ton PC à `hostname:` (voir [section 4](#4-configuration-du-serveur)).
3. Clic droit sur `open-firewall.bat` > **Exécuter en tant qu'administrateur** : les ports sont ouverts pour le
   réseau **privé**. Vérifie que ton réseau Windows est bien en « Privé » (Paramètres > Réseau et Internet >
   propriétés de la connexion).
4. Double-clic sur `start.bat`. La fenêtre affiche le log ; la laisser ouverte pendant les parties.

`ArcServerManager.exe` fait la même chose dans une fenêtre en français : démarrer, arrêter, journal, joueurs, cartes,
jeux. Il modifie les mêmes réglages. N'utilise pas les deux en même temps. Il est moins essayé que `start.bat`.

Pour lancer ArcServer au démarrage de Windows : un raccourci vers `start.bat` dans `shell:startup`
(Win+R, taper `shell:startup`), ou une tâche planifiée « À l'ouverture de session ».

Si Windows SmartScreen bloque l'exe : « Informations complémentaires » > « Exécuter quand même » (l'exe n'est pas
signé).

### 3.2 Linux (natif)

```sh
sudo mkdir -p /opt/arcserver
sudo tar -xzf ArcServer-LAN-<version>-linux-x64.tar.gz -C /opt/arcserver --strip-components=1
sudo useradd --system --home /opt/arcserver arcserver
sudo chown -R arcserver: /opt/arcserver
sudo nano /opt/arcserver/config/core.yaml      # hostname: l'IP du serveur
```

Le port 80 est un port « privilégié ». Deux solutions :

- **Service systemd** (recommandé, il donne le droit d'ouvrir le port 80) :

  ```sh
  sudo cp /opt/arcserver/arcserver.service /etc/systemd/system/
  sudo systemctl daemon-reload
  sudo systemctl enable --now arcserver
  journalctl -u arcserver -f        # voir le log
  ```

- **À la main** : `sudo setcap cap_net_bind_service=+ep /opt/arcserver/ArcServer` puis `./start.sh`.

Pare-feu (si `ufw` est actif), en n'autorisant que ton réseau local :

```sh
sudo ufw allow from 192.168.1.0/24 to any port 80,271,8080,8443,9002,10000,22345,51783 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 2468:33030 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 2469:51784 proto udp
# seulement si ArcServer tourne sur le PC d'une borne (section 5.1) :
sudo ufw allow from 192.168.1.0/24 to any port 61783 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 61457,61784 proto udp
```

### 3.3 Docker

Sur une machine Linux avec Docker et Docker Compose :

```sh
mkdir arcserver && cd arcserver
tar -xzf ../ArcServer-LAN-<version>-linux-x64.tar.gz --strip-components=1
nano config/core.yaml          # hostname: l'IP de la machine Docker
docker compose up -d --build
docker logs -f arcserver-lan
```

Le conteneur utilise le **réseau host** : les bornes parlent directement aux ports de la machine, UDP compris,
sans relais. Les dossiers `config/`, `cert/`, `logs/`, `data/` et `titles/` restent sur la machine (volumes) : on
peut recréer le conteneur sans rien perdre.

Docker Desktop sous Windows ou macOS ne gère pas bien le réseau host : sur ces systèmes, prends plutôt l'archive
Windows native.

---

## 4. Configuration du serveur

Tous les réglages sont dans `config/`. Ce sont des fichiers YAML : l'indentation compte (des espaces, jamais de
tabulations). Redémarre ArcServer après chaque modification.

### 4.1 `core.yaml` : l'essentiel

| Clé | Valeur | À quoi ça sert |
|---|---|---|
| `server.listen_address` | `0.0.0.0` | écouter sur toutes les cartes réseau |
| `server.hostname` | **IP LAN du serveur** | l'adresse donnée aux bornes : **à changer** |
| `server.port` | `80` | serveur titre et ALL.Net (HTTP) |
| `server.name` | `ArcServer` | nom du serveur, montré par les jeux et le site (30 caractères, sans accent) ; aussi sur la page « Nom et région du serveur » |
| `server.region_id` / `region_name` | `1` / `JAPAN` | région montrée par les jeux ; aussi sur la même page |
| `server.is_develop` | `False` | `True` = log très détaillé (plus lent) |
| `server.allow_unregistered_serials` | `True` | accepter toutes les bornes sans les déclarer |
| `server.allow_user_registration` | `True` | créer un compte à la première carte posée |
| `access.admins` | vide | les administrateurs du site, séparés par des virgules (voir 9.1) |
| `access.mode` | `audit` | `audit` : toutes les bornes sont servies ; `enforce` : seulement celles dont le keychip est accepté (voir 9.5) |
| `database.protocol` | `sqlite` | ou `mysql` pour MariaDB (voir 10.3) |
| `database.name` | `data/arcserver` | fichier `data/arcserver.db` |
| `frontend.enable` / `port` | `True` / `8080` | site web de gestion |
| `frontend.secret` | vide | clé des sessions du site. Vide : une clé neuve à chaque démarrage, il faut se reconnecter après. Sinon 32 octets en base64 (Linux : `openssl rand -base64 32`) |
| `billing.port` / `bind_port` | `8443` / `8443` | facturation HTTPS des jeux SEGA |
| `aimedb.port` | `22345` | serveur des cartes Aime |
| `aimedb.key` | `Copyright(C)SEGA` | clé du protocole Aime (ne pas changer) |

Si tu changes un port, change-le aussi dans les émulateurs et dans le pare-feu.

### 4.2 Un fichier par jeu

Chaque jeu a son fichier, avec au minimum `server.enable: True`. Pour couper un jeu, le plus simple est la page
**Jeux** du site (voir 9.2) ; on peut aussi mettre `False` ici :

| Fichier | Jeu(x) | Réglages utiles |
|---|---|---|
| `idz.yaml` | Initial D Zero | `server.news` (texte affiché sur la borne), ports `userdb` 10000, `match` 10010, `echo` 10020 |
| `id8.yaml` | Initial D 8 / 7 / 6 | ports `store_monitor` 51457 (UDP), `store_monitor_bind` (= `store_monitor` par défaut), `store_db` 51783 (TCP), `store_db_bind` (= `store_db` en natif) ; `timing.first_byte_wait_ms` ; `games: id6: False` (ou `id7`, `id8`) coupe un seul des trois |
| `id45.yaml` | Initial D 4 / 5 export | `export_country` : CHN, HKG, KOR, MYS, SGP ou TWN (pas JPN, refusé par ces versions) |
| `idac.yaml` | Initial D THE ARCADE | saisons, événements, manches ; le plus simple est la page Événements du site (voir 9.3) |
| `swdc.yaml` | SEGA World Drivers Championship | rien à changer |
| `mkdx.yaml` | Mario Kart Arcade GP DX | rien à changer |
| `wangan.yaml` | Wangan Midnight MT6 / 6R / 6RR | `server.port` 9002, `game.shop_name`, `game.country` |
| `rawthrills.yaml` | profils par carte, Battle Gear 4 | `bg4.shop_name`, `bg4.shop_area`, `bg4.plate_area` (texte ASCII sur les plaques) |
| `supermodel.yaml` | Classiques SEGA (Supermodel) | rien à changer |

Ce qui est réglé sur le site passe avant ces fichiers (il est gardé dans `data/`, avec la base).

Toute clé peut aussi être donnée par une variable d'environnement `CFG_<fichier>_<section>_<clé>`, par exemple
`CFG_core_server_hostname=192.168.1.50` (pratique en Docker).

### 4.3 Initial D THE ARCADE : les données

IDAC a besoin des fichiers de données d'ARTEMiS (`timeRelease_v*.json`, `avatarGacha.json`…), qui ne sont pas
fournis ici. Récupère le dossier `titles/idac/data` du dépôt
[ARTEMiS](https://gitea.tendokyu.moe/Hay1tsme/artemis) et copie son contenu dans `titles/idac/data/` à côté
d'ArcServer. Copie **ensuite** le contenu de `titles/idac/data-arcserver/` (fourni) par-dessus : ce sont nos rounds et
nos événements des versions récentes. Sans les données d'ARTEMiS, le log affiche « TimeRelease file not found » au
démarrage de la borne.

Le log peut aussi signaler quelques fichiers de tampons ou de rounds absents (`9th_Play_Stamp`, `round_S1R1`…) : ils ne
sont ni chez ARTEMiS ni ici. L'événement en question est simplement sauté.

**Port 271.** Le jeu contrôle l'adresse de son serveur : avec une autre, il s'arrête au départ d'une course (2.50 et
plus). ArcServer lui donne donc toujours `http://sdac-gm01.sega-initiald.net:271` et écoute ce port tout seul. Il n'y a
rien à régler, mais le port TCP 271 doit être libre et ouvert dans le pare-feu. windowsloader envoie ce nom à
ArcServer ; pour une vraie borne ou un autre loader, voir 7.5.

### 4.4 Certificats

Au premier lancement, l'édition LAN crée dans `cert/` :

- `billing.key` : la clé qui signe les réponses de facturation ;
- `server.pem` / `server.key` : le certificat HTTPS de la facturation (port 8443) ;
- `title.pem` / `title.key` : le certificat HTTPS du serveur titre ;
- Wangan Midnight fabrique le sien en mémoire si `cert/title.pem` manque.

Ils sont auto-signés, au nom de `server.hostname`. Si tu changes d'IP, supprime `cert/server.*` et
`cert/title.*` : ils seront refaits au prochain lancement. Tu peux aussi y mettre tes propres fichiers, ils ne
sont jamais écrasés.

Initial D 8 sur une **vraie** borne parle TLS 1.0 avec un vieil OpenSSL qui veut un certificat SHA-1 signé par une
autorité qu'elle connaît. Dans ce cas, place un certificat adapté dans `cert/id8-billing.pem` et
`cert/id8-billing.key` (à côté de l'exe) : ArcServer le donnera aux connexions TLS 1.0 et gardera l'autre pour
tous les autres jeux.

---

## 5. Ports et pare-feu

| Port | Protocole | Service |
|---|---|---|
| 80 | TCP | serveur titre, ALL.Net, profils par carte, NESYS (Battle Gear 4) |
| 271 | TCP | Initial D THE ARCADE (nouveau en 1.2.0) |
| 8080 | TCP | site web |
| 8443 | TCP | facturation (HTTPS) |
| 22345 | TCP | Aimedb (cartes Aime) |
| 9002 | TCP | Wangan Midnight MT6 / 6R / 6RR (HTTPS) |
| 10000 | TCP | Initial D Zero, UserDB |
| 10001, 10003, 10004, 10006, 10007, 10010, 10011, 10020 | UDP | Initial D Zero, échos |
| 51457 | UDP | Initial D 8, server box |
| 51783 | TCP | Initial D 8, base de la salle (STORE_DB) |
| 51784 | UDP | Initial D 8, test « DB alive » |
| 61457 (UDP), 61783 (TCP), 61784 (UDP) | | Initial D 8, seulement quand ArcServer tourne sur le PC d'une borne (section 5.1) |
| 2468, 6666, 9876, 11876, 11976, 12929, 13029, 19876, 21876, 21976, 22929, 23029, 26666, 31876, 31976, 32929, 33029 | TCP | Initial D 4 / 5 export (INID) |
| les mêmes + 1, 12353, 12354, 13345, 13346, 13349, 13350, 22353, 22354 | UDP | Initial D 4 / 5 export, server box et échos |
| 20001, 20002, 22877, 22977 | UDP | Initial D THE ARCADE, échos réseau |

Sous Windows, `open-firewall.bat` ouvre tout cela pour le profil réseau **Privé** uniquement. Ne redirige
**aucun** de ces ports sur ta box : l'édition LAN refuserait de toute façon les connexions venant d'Internet.

### 5.1 ArcServer sur le PC d'une borne (master)

Le plus simple reste un PC à part pour ArcServer. Mais ArcServer peut aussi tourner sur le PC d'une des bornes
(le « master »). Le problème : sur ce PC, le jeu (ou sa server box) veut les mêmes ports qu'ArcServer.

| Jeu sur le PC master | Ce qui tourne | Ports en conflit avec ArcServer |
|---|---|---|
| Initial D 6, 7, 8 | le jeu lui-même | UDP 51457 (server box). La borne 2 confond aussi le jeu de la borne 1 et la server box : même IP, même port |
| Initial D Zero | `ServerBoxD8_Nu_x64.exe`, la server box Sega de la borne 1 | TCP 51783 (STORE_DB) et UDP 51457 |
| Initial D 4 / 5 | le jeu, par linuxloader | pas encore vérifié (peut-être UDP 13345 / 13346) |
| Initial D THE ARCADE | le jeu | aucun |

La solution : ArcServer écoute 10000 ports plus haut (61457 et 61783), et windowsloader, sur chaque borne, envoie
à ces ports ce que le jeu envoie au serveur, puis remet les anciens ports sur les réponses. Le jeu ne voit pas la
différence.

ArcServer, `config/id8.yaml` :

```yaml
ports:
  store_monitor: 51457
  store_monitor_bind: 61457   # au lieu de 51457
  store_db: 51783
  store_db_bind: 61783        # au lieu de 51783 ; le test « DB alive » passe alors sur 61784
```

Pare-feu du PC master : UDP 61457, TCP 61783 et UDP 61784 (`open-firewall.bat` les ouvre déjà ; sous Linux, voir
les lignes `ufw` de la section 3.2).

`windowsloader.ini` de **chaque** borne Initial D 6, 7 ou 8, le master **et** les autres (le serveur a changé de
ports pour tout le monde) :

```ini
[Game.initiald8]
TITLE_HOST = 192.168.1.50       ; l'IP du PC master
SERVER_PORT_SHIFT = 10000
```

Même ligne dans `[Game.initiald7]` et `[Game.initiald6]` si ces jeux sont utilisés. Initial D Zero n'a besoin
d'aucun réglage dans windowsloader : il suffit qu'ArcServer ait quitté 51457 et 51783.

Sans ces réglages, rien ne change : ArcServer garde ses ports habituels.

> **Attention :**
> - L'option `SERVER_PORT_SHIFT` n'est **pas encore dans une release de windowsloader** : le correctif arrive.
> - Ce mode n'a **pas encore été testé sur une vraie borne**. Si ça coince, envoie les deux journaux (windowsloader
>   et ArcServer). Au démarrage, ArcServer doit afficher `ID8 server box on UDP 61457 (cabinets dial :51457 ...)`.
> - Initial D 4 / 5 n'est pas vérifié : garde un PC à part pour ArcServer avec ces jeux.

---

## 6. Premier lancement et vérifications

Au démarrage, le log doit montrer :

```
LAN edition: billing signing key created at cert/billing.key          (premier lancement seulement)
Artemis starting in production mode
LAN edition: only clients on the local network (...) are served; no online battle, no national duel
Created the SQLite database                                            (premier lancement seulement)
Title idz serving SDDF
Title id8 serving SBZZ, SBYD, SBUU
...
```

Depuis un autre PC du réseau :

1. `http://192.168.1.50/` doit afficher **Service OK**.
2. `http://192.168.1.50:8080/` ouvre le site web.
3. Crée ton compte sur le site et deviens administrateur (voir [9.1](#91-ton-compte-et-ladministrateur)) : c'est là que
   se règlent les jeux, les événements et le nom du serveur.

Si ça ne marche que sur le serveur lui-même, c'est le pare-feu (section 5). Si un port est déjà pris (un autre
serveur web sur le port 80, par exemple), le log le dit au démarrage : arrête l'autre programme ou change le port.

Les logs sont aussi écrits dans `logs/`, un fichier par jour.

---

## 7. Brancher les jeux

Un jeu d'arcade cherche ses serveurs d'origine (ALL.Net de SEGA, NESYS de Namco, ou rien du tout pour les jeux
sans réseau). Il faut donc lui dire d'aller sur ArcServer. Les émulateurs le font avec une option « serveur » ;
une vraie borne passe par le DNS.

### 7.1 windowsloader (Windows : SEGA RingEdge / Nu / ALLS, Namco, Raw Thrills…)

[windowsloader](https://github.com/Legired/windowsloader) lit ses réglages dans `windowsloader.ini` (ou le
`<jeu>.ini` du jeu), section `[Game.<nom court>]`. Le plus simple est le menu en jeu : touche **Tab** > « Options
du jeu », puis relancer le jeu.

Réglages communs aux jeux SEGA (Initial D Zero, 6, 7, 8, SWDC…) :

```ini
[Game.initiald8]
TITLE_SERVER = ARTEMIS          ; LOCAL = hors ligne, ARTEMIS = ArcServer
TITLE_HOST = 192.168.1.50       ; IP d'ArcServer (sans http:// ni port)
TITLE_PORT = 80                 ; le port de server.port
AIME_ACCESS_CODE = 01234567890123456789   ; carte virtuelle (si pas de lecteur)
CARD_READER = PCSC              ; lecteur réel (voir section 8)
CARD_READER_DEVICE =            ; vide = le premier lecteur trouvé
KEYCHIP =                       ; celui de la borne, seulement si le serveur est en mode enforce (voir 9.5)
```

Les noms courts des sections : `initiald8`, `initiald7`, `initiald6`, `idz`, `swdc`… (ceux que le menu « Options du
jeu » affiche). Tu peux écrire `TITLE_HOST = 192.168.1.50:80` : le port écrit avec l'hôte l'emporte.

Par jeu :

- **Initial D Zero** : `TITLE_SERVER = ARTEMIS` suffit ; ALL.Net, Aime et la UserDB sont sur le même hôte
  (`USERDB_PORT` = 10000 par défaut).
- **Initial D 8 / 7 / 6** : `TITLE_SERVER = ARTEMIS` ; la borne trouve sa server box et sa base de salle sur
  ArcServer. Sans carte encore, achète-en une dans le jeu : elle sera gardée sous ton numéro de carte.
- **Initial D THE ARCADE** : `TITLE_SERVER = ARTEMIS`, et les données IDAC sur le serveur (voir 4.3). Le combat en ligne
  ne trouve personne dans cette édition ; l'histoire, le contre-la-montre et la théorie marchent avec la carte.
- **SEGA World Drivers Championship** : `TITLE_SERVER = ARTEMIS`. Pour relier plusieurs PC : `LINK` = la liste des
  IP des PC des bornes, la principale d'abord, la même ligne sur chaque PC.
- **Mario Kart Arcade GP DX** : `AUTH_SERVER = 192.168.1.50` (le démon d'authentification de la borne est envoyé
  sur ArcServer), plus `BANAPASS_ACCESS_CODE` / `BANAPASS_CHIP_ID` pour une carte virtuelle, ou `CARD_READER`.
- **Wangan Midnight MT6 / 6R / 6RR** : comme les jeux Namco, serveur ArcServer ; la carte est une Banapass (réelle
  ou virtuelle). Le jeu parle en HTTPS au port 9002.
- **Batman, Dirty Drivin', Fast & Furious, Wacky Races, Battle Gear 4 Tuned** : le jeu n'a rien à configurer côté
  réseau ; windowsloader envoie et reprend le profil sur ArcServer quand une carte est posée
  (`/rawthrills/profile/<jeu>/<code de la carte>`). Mets l'hôte d'ArcServer dans les options du jeu.

### 7.2 linuxloader (SEGA Lindbergh, Namco N2…)

[linuxloader](https://github.com/Legired/linuxloader) lit `linuxloader.ini` à côté du jeu
(`./linuxloader --create config <dossier du jeu>` pour en créer un).

- **Initial D 4 / 5 (export)** : section `[Cards]`, clé `ARCSERVER = 192.168.1.50:80` et `AIME_ACCESS_CODE` (carte
  virtuelle). La borne parle ensuite au protocole INID d'ArcServer (ports de la section 5).
- **Wangan Midnight MT3 / 3DX+** (non testé) : la carte magnétique du lecteur-imprimante N2 (trois pistes) est
  rangée sous le jeu `wmmt3` ou `wmmt3dxp`. `CARDFILE_01` donne le fichier local ; `[Game.mt3] NO_CARD_READER`
  vaut `true` par défaut (jeu sans carte) : le passer à `false` pour utiliser les cartes.

### 7.3 Flycast : Club Kart

La carte passe par le pont **ClubKartCard.exe** (lancé avec le jeu). Son fichier `ClubKart.ini`, section
`[card]` :

```ini
[card]
server = 192.168.1.50   ; IP d'ArcServer
port = 80               ; server.port
key = Insert            ; touche qui simule un badge
flycast = C:\Emulateurs\flycast   ; dossier de Flycast
```

La piste de 69 octets de la carte (fichier `clubkrt.zip.card`) est rangée sous le jeu `clubkrt`.

### 7.4 Dolphin : F-Zero AX

Le pont **FZeroCard** lit le badge NFC et écrit `User\Triforce\tricard_GFZJ8P.bin` pour Dolphin (qui insère la carte
quand ce fichier existe et la reprend quand il disparaît). Son fichier `FZeroLAN.ini`, section `[card]` :

```ini
[card]
server = 192.168.1.50
port = 80
wait = 20000        ; ms après le démarrage de Dolphin avant de poser la carte
reader =            ; morceau du nom du lecteur PC/SC, vide = le premier
key = Insert
```

Jeu `fzero` sur le serveur, 1 à 3 pistes de 69 octets.

### 7.5 Bornes réelles et autres loaders (segatools…)

Une borne ou un loader qui ne sait pas viser un serveur cherche les noms d'origine. Il faut que ces noms pointent
vers l'IP d'ArcServer, avec un serveur DNS local (Pi-hole, dnsmasq, Unbound, ou la fonction DNS de ta box) :

| Nom | Vers |
|---|---|
| `naominet.jp`, `ib.naominet.jp` | IP d'ArcServer (ALL.Net : port 80 ; facturation : port 8443) |
| `aime.naominet.jp` | IP d'ArcServer (port 22345) |
| `sdac-gm01.sega-initiald.net` | IP d'ArcServer (Initial D THE ARCADE, port 271) |

Et dans les réglages réseau de la borne : passerelle et DNS = ta box / ton DNS local.

Avec segatools, c'est la section `[dns]` de `segatools.ini` (`default=192.168.1.50`) et la section `[keychip]`
(`subnet` = le réseau de ta salle, par exemple `192.168.1.0`).

Cette façon de faire n'a pas été essayée avec la 1.2.0 : nos essais passent par windowsloader.

### 7.6 Supermodel : les classiques SEGA

Avec une version de Supermodel qui a cette option, ajoute à la ligne de commande :

```
-score-server=192.168.1.50:80 -score-cabinet=BORNE1
```

`-score-cabinet` est le nom de cette borne, montré sur le site. Les scores partent quand un tableau change, et les
meilleurs de toutes les bornes reviennent dans le jeu.

---

## 8. Cartes, badges NFC et lecteurs

### 8.1 Les cartes

| Carte | Jeux | Comment ArcServer la reconnaît |
|---|---|---|
| Aime (SEGA), MIFARE Classic | jeux SEGA, profils par carte | son code d'accès de 20 chiffres |
| Amusement IC / FeliCa (Aime, Banapass récentes, cartes de transport…) | tous | son IDm converti en décimal |
| Banapass (Namco), MIFARE | Mario Kart DX, Wangan MT6 | son code d'accès |
| Badge NFC écrit avec Badge NFC | tous | un vrai code Aime |

La première fois qu'une carte est posée, ArcServer lui crée un compte (si `allow_user_registration: True`).
Ensuite, chaque jeu y attache son profil.

### 8.2 Les badges NFC : Badge NFC

[Badge NFC](https://github.com/Legired/badge-nfc) transforme un badge **MIFARE Classic 1K** vierge (quelques
centimes pièce) en carte Aime :

1. Lance `BadgeNfc.exe`, mets l'IP d'ArcServer dans les réglages.
2. Pose le badge sur un lecteur **PC/SC** (ACR122U, ACR1252U, Sony RC-S380…).
3. « Trouver un code libre », éventuellement un nom de joueur, puis « Écrire le badge ».
4. Le code est écrit, relu, puis enregistré sur ArcServer (un compte créé).

Les badges NTAG, FeliCa ou Banapass ne s'écrivent pas : leur code vient de leur identifiant gravé, et Badge NFC
peut quand même les enregistrer sur le serveur. Un registre `badges.csv` garde la trace de chaque badge (utile en
cas de perte).

### 8.3 Les lecteurs (côté borne ou PC de jeu)

Dans windowsloader, option `CARD_READER` de chaque jeu à carte (Aime : SWDC, Initial D Zero, THE ARCADE, 6, 7, 8 ;
Banapass : Mario Kart DX, Wangan Midnight) :

| `CARD_READER` | Matériel | `CARD_READER_DEVICE` |
|---|---|---|
| `EMULATED` (défaut) | aucun : carte virtuelle, posée avec Insert / P1_Card | – |
| `PCSC` | ACR122U, Sony RC-S300 / RC-S380, tout lecteur CCID | un morceau du nom du lecteur, vide = le premier |
| `PN532` | carte NXP PN532 sur port série (HSU, 115200 bauds) | le port, ex. `COM5` |
| `SEGA` | lecteur Aime SEGA (837-15396, 837-15286) ou Arduino compatible | le port, ex. `COM5` |
| `PICO` | AIC Pico (Raspberry Pi Pico + PN532 / PN5180) | vide : trouvé tout seul |

Le lecteur AIC Pico lit très bien les badges écrits par Badge NFC (ce sont de vraies cartes Aime), mais il ne sait
pas les **écrire** : pour préparer les badges, il faut un lecteur PC/SC sur le PC.

---

## 9. Le site web et l'administration

`http://<IP du serveur>:8080/` (si `frontend.enable: True`), servi seulement aux machines du réseau local. Il montre les
classements de tous les jeux (par circuit, par saison pour THE ARCADE), le profil et les cartes de chaque joueur. Il
s'affiche en français, en anglais et dans d'autres langues, et s'adapte au téléphone.

### 9.1 Ton compte et l'administrateur

1. Sur le site : **Connexion** > **Créer un compte**.
2. Dans `config/core.yaml`, écris ton pseudo à `access.admins` (plusieurs : séparés par des virgules) :

   ```yaml
   access:
     admins: "marie"
   ```
3. Redémarre ArcServer, puis reconnecte-toi : le menu **Administration** apparaît.

Les joueurs créent leur compte de la même façon. Dans **Demande d'accès**, ils peuvent déclarer leur carte, demander
une carte virtuelle ou un keychip ; tu acceptes ou refuses dans Administration > **Accès au serveur**. Ce n'est pas
obligatoire : une carte posée sur une borne marche sans compte sur le site.

Mot de passe oublié : aucun e-mail n'est envoyé. L'administrateur ouvre la page du joueur, crée un lien (24 heures, une
seule utilisation) et le lui donne.

### 9.2 Page « Jeux » : activer ou désactiver un jeu

Administration > **Jeux**. Décoche un jeu, **Enregistrer**, puis redémarre le serveur (le bouton est sur la page) :

- ses bornes sont refusées au démarrage : le jeu affiche une erreur de serveur ou démarre hors ligne, sans carte ;
- il n'apparaît plus sur le site ;
- les cartes, les profils et les temps sont gardés et reviennent quand tu le réactives.

Initial D 6, 7 et 8 se coupent séparément. Initial D 4 et 5 vont ensemble, comme les jeux Raw Thrills et les cartes des
autres jeux.

### 9.3 Page « Événements »

Administration > **Événements des jeux**. Les changements sont pris en compte sans redémarrer le serveur ; un jeu déjà
lancé les voit en général après son redémarrage.

| Jeu | Ce qui se règle |
|---|---|
| Initial D THE ARCADE | par saison : rounds ouverts, rotation automatique (durée, date de début, prochains rounds) ; par version : tampons, contre-la-montre, cadeaux de duel, collaborations, modes spéciaux, expansions |
| Initial D 8 | un contre-la-montre de la salle : dates, parcours, moment, route, titre, voitures acceptées, prix, autocollants et cadres |
| Initial D 7 | les contre-la-montre de la salle, dont ceux d'origine de SEGA |
| Initial D 6 | un événement de la salle |
| Initial D Zero | course du mois, surprise de la semaine, 2 contre 2, expédition, tampons, cadeau du jour |

Au départ, Initial D 6, 7 et 8 n'ont aucun événement. Les autres jeux n'ont pas d'événement sur ce serveur.

### 9.4 Nom et région du serveur

Administration > **Nom et région du serveur**. Un nom (30 caractères, sans accent) et une région communs à toutes les
bornes et tous les jeux. Les jeux n'acceptent qu'une préfecture japonaise, d'où la liste. Redémarre le jeu pour le voir.

### 9.5 Keychips : choisir les bornes acceptées

Le keychip est le numéro de série d'une borne.

- `access.mode: "audit"` (réglage livré) : **toutes** les bornes sont servies. Celles qui n'ont pas de keychip accepté
  sont seulement notées dans Administration > Accès au serveur.
- `access.mode: "enforce"` : seules les bornes dont tu as accepté le keychip sont servies. Les numéros d'origine des
  loaders, les mêmes chez tout le monde, sont toujours refusés.

Chez soi, `audit` suffit. Pour passer en `enforce` :

1. Administration > **Accès au serveur** > « Attribuer un keychip directement » : laisse le numéro vide, il est généré.
   Un keychip par borne.
2. Dans windowsloader (release du 24/12/2026 ou plus récente), option `KEYCHIP` du jeu, ou menu **Tab** > « Options du
   jeu » > « Keychip de la borne ».
3. Vérifie que plus rien ne s'ajoute à « Ce qui serait refusé », puis mets `mode: "enforce"` et redémarre.

Ce mode n'a pas été essayé avec l'édition LAN. Pour revenir en arrière : `audit`, puis redémarrer.

### 9.6 Classement des modes spéciaux d'IDAC

Maô 2nd et les modes du même genre ne se classent pas au temps. Il faut **une victoire** pour être classé ; ensuite,
l'ordre suit la plus haute manche gagnée, puis l'écart en mètres. Nous avons déduit cet ordre du jeu : SEGA ne l'a pas
confirmé.

---

## 10. Sauvegarde, mise à jour, MariaDB

### 10.1 Sauvegarder

Tout ce qui compte est dans trois dossiers : `config/`, `data/` (la base `arcserver.db`) et `cert/`. Arrête
ArcServer et copie-les. Pour restaurer, remets-les à côté d'une nouvelle installation.

### 10.2 Mettre à jour (depuis la 1.0.0 ou la 1.1.0)

1. Arrête ArcServer et fais une copie de tout son dossier.
2. Décompresse la nouvelle version dans un **nouveau** dossier. (Par-dessus l'ancien, elle remplacerait tes réglages.)
3. Recopie dans ce nouveau dossier, depuis l'ancien : `data/`, `cert/`, `titles/idac/data/` et tes fichiers de
   `config/`. Garde les nouveaux fichiers de `config/` que tu n'avais pas (`supermodel.yaml`).
4. Copie le contenu de `titles/idac/data-arcserver/` par-dessus `titles/idac/data/`.
5. Windows : relance `open-firewall.bat` en administrateur (le port 271 est nouveau). Linux : ajoute 271 à tes règles.
6. Ajoute à ton `config/core.yaml` la partie `access:` du nouveau fichier, avec ton pseudo dans `admins`.
7. Relance. Les nouvelles tables sont ajoutées à ta base ; cartes, profils et temps sont gardés.

Tes anciens réglages restent valables tels quels ; les clés qui manquent prennent leur valeur d'origine. Pour revenir à
l'ancienne version, reprends la copie de l'étape 1, base comprise.

En Docker : remplace les fichiers puis `docker compose up -d --build`.

### 10.3 MariaDB / MySQL au lieu de SQLite

Pour une grosse salle ou une base déjà existante d'ARTEMiS (même schéma) :

```yaml
database:
  protocol: "mysql"
  host: "127.0.0.1"
  port: 3306
  username: "aime"
  password: "un-vrai-mot-de-passe"
  name: "aime"
```

Avec MariaDB, le schéma doit exister (celui d'ARTEMiS). Les tables propres à ArcServer (profils par carte…) sont
créées au démarrage.

---

## 11. Dépannage

| Symptôme | Piste |
|---|---|
| La borne ne trouve pas le serveur | `http://IP/` depuis un autre PC doit répondre « Service OK » ; sinon pare-feu ou mauvaise IP dans `hostname` / `TITLE_HOST` |
| `LAN edition: refused <adresse>` dans le log | la machine n'est pas sur un réseau privé (VPN, IP publique, réseau mobile) : c'est voulu |
| Un port « unavailable » au démarrage | un autre programme l'occupe (serveur web, autre ARTEMiS) |
| Aimedb « KEY NOT SET » | `aimedb.key` manquant dans `core.yaml` |
| La carte n'est pas lue | `CARD_READER` de l'émulateur, pilote du lecteur, service « Carte à puce » de Windows démarré (PC/SC) |
| Initial D 8 : « DB server » en échec | ports 51783 TCP et 51784 UDP ; si la borne est lente à répondre, monter `timing.first_byte_wait_ms` à 300 dans `id8.yaml` |
| IDAC : « TimeRelease file not found » | données IDAC manquantes (4.3) |
| IDAC : le jeu s'arrête au départ d'une course | version 1.1.0, ou port 271 pris par un autre programme (« Port 271 unavailable » dans le log) |
| IDAC : « Hors ligne » au démarrage | port 271 fermé dans le pare-feu, ou nom `sdac-gm01.sega-initiald.net` absent du DNS (7.5) ; sinon relance le jeu |
| IDAC : le combat en ligne ne trouve personne | normal : pas d'en ligne dans l'édition LAN |
| Initial D 8 : erreur 5112 en créant une carte | `hostname` doit être l'IP du serveur sur le réseau local, et le port 51783 ouvert |
| Un jeu est refusé au démarrage | il est coupé dans la page Jeux (9.2), ou `access.mode` est à `enforce` sans keychip accepté (9.5) |
| Pas de menu Administration | pseudo absent de `access.admins`, serveur pas redémarré, ou reconnexion oubliée (9.1) |
| Le site demande de se reconnecter à chaque démarrage | normal avec `frontend.secret` vide (4.1) |
| Tout est lent | `is_develop: False` dans `core.yaml` |

Pour un rapport de bug : le fichier du jour dans `logs/`, avec `is_develop: True` le temps de reproduire le
problème. Relis-le avant de le partager : il contient les adresses IP de ton réseau et les numéros de carte.

---

## 12. Licences

- ArcServer reprend le fonctionnement d'[ARTEMiS](https://gitea.tendokyu.moe/Hay1tsme/artemis), publié sous licence
  WTFPL.
- Bibliothèques incluses dans les binaires : .NET 8 et ASP.NET Core (MIT), Entity Framework Core et son fournisseur
  SQLite (MIT), Pomelo.EntityFrameworkCore.MySql et MySqlConnector (MIT), YamlDotNet (MIT), BouncyCastle (MIT),
  BCrypt.Net-Next (MIT), Google.Protobuf (BSD 3), SQLitePCLRaw (Apache 2.0) et SQLite (domaine public). Détails dans
  `THIRD-PARTY-NOTICES.md`.
- Les jeux, leurs noms et leurs marques appartiennent à leurs éditeurs. ArcServer ne contient aucun fichier de
  jeu : il faut posséder les jeux et les bornes. Usage privé, non commercial.
