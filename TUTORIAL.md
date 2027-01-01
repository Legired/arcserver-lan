# ArcServer LAN: the complete guide

*[Français](TUTORIEL.md)*

ArcServer is a server for arcade games: it keeps the players' cards (Aime, Banapass, NFC badges), their
profiles and their records, and answers the cabinets in place of the original servers, which no longer
exist. It works the way [ARTEMiS](https://gitea.tendokyu.moe/Hay1tsme/artemis) does, rewritten in C# (.NET 8),
with extra games.

This **LAN edition** is made for an arcade room, a garage or a game night with friends: everything stays on
your local network.

- Only the machines on your local network are served: `10.x.x.x`, `172.16.x.x` to `172.31.x.x`, `192.168.x.x`,
  `127.0.0.1` and link-local addresses. Any connection from the Internet is refused, on every port (HTTP,
  Aime, game databases, UDP).
- No online battles: Initial D THE ARCADE's online matching answers "no opponent", Initial D 6, 7 and 8's
  national duel is off, and no UDP relay is open. The server sends nothing to the Internet.
  In-store battles (cabinets linked together over the LAN) do not go through the server and still work.
- `X-Forwarded-For` headers are ignored (no proxy, no public domain name).
- The certificates and keys it needs are created on the first start (no OpenSSL needed).
- The database is a plain SQLite file: nothing to install.

---

## Contents

1. [Supported games](#1-supported-games)
2. [What you need](#2-what-you-need)
3. [Installation](#3-installation): Windows, Linux, Docker
4. [Server configuration](#4-server-configuration)
5. [Ports and firewall](#5-ports-and-firewall), and [ArcServer on a cabinet's PC](#51-arcserver-on-a-cabinets-pc-master)
6. [First start and checks](#6-first-start-and-checks)
7. [Connecting the games](#7-connecting-the-games): windowsloader, linuxloader, Flycast, Dolphin, real cabinets
8. [Cards, NFC badges and readers](#8-cards-nfc-badges-and-readers)
9. [The website and administration](#9-the-website-and-administration): accounts, Games page, events, name and region, keychips
10. [Backup, updates, MariaDB](#10-backup-updates-mariadb)
11. [Troubleshooting](#11-troubleshooting)
12. [Licenses](#12-licenses)

---

## 1. Supported games

Status: **OK** = played on real cabinets, from the card all the way to the server. **OK on a PC** = the real
game played on a PC with windowsloader against this edition (new card, race, result kept), not on a cabinet
yet. **Partial** = the card and
the profile work, some features are only acknowledged. **Not tested** = the code is there but has not been
tried on a cabinet.

### SEGA / Namco (ALL.Net)

| Game | Game code | Module | Status | Notes |
|---|---|---|---|---|
| Initial D Arcade Stage Zero | SDDF | `idz` | OK | binary UserDB, the cabinet's news |
| Initial D Arcade Stage 8 Infinity | SBZZ | `id8` | OK | UDP server box, store database (STORE_DB), 2 KB card kept on the server, rankings, events set on the website. Played again with 1.2.0 |
| Initial D Arcade Stage 7 AAX | SBYD | `id8` | OK on a PC | every request of the game is answered, card kept on the server, time attack place |
| Initial D Arcade Stage 6 AA | SBUU | `id8` | OK on a PC | every request of the game is answered, card kept on the server; a story race was played, time attack not tried |
| Initial D Arcade Stage 4 / 5 (export versions) | SBJJ, SBPF, SBNK, SBML, SBTS, SBQZ, SBRY | `id45` | OK | INID protocol, the card is kept on the server |
| Initial D THE ARCADE (1.50 to 3.21, seasons 1 to 5) | SDGT | `idac` | OK on a PC (3.00) | **no online battles** in this edition; needs ARTEMiS's IDAC data (see 4.3) and port 271 |
| SEGA World Drivers Championship | SDDS | `swdc` | OK | no matching server: no network races |
| Mario Kart Arcade GP DX | SBZB | `mkdx` | Partial | Banapass card, profile, avatar; the other requests are acknowledged and noted in the log |
| Wangan Midnight Maximum Tune 6 / 6R / 6RR | SBWJ | `wangan` | OK | Banapass card, HTTPS protobuf server on its own port (9002) |

Wangan Midnight Maximum Tune 5 / 5DX+ are not served by this edition.

### Games with no original network: per-card profiles (`rawthrills` module)

These games had no server. The emulator reads the card on the reader and stores the game's profile file on
ArcServer, under the card's code: the profile follows the player from one cabinet to another.

| Game | Emulator | Status | Notes |
|---|---|---|---|
| Batman (Raw Thrills) | windowsloader | OK | the keypad PIN is typed from the Aime card |
| Dirty Drivin' | windowsloader | OK | PIN replaced by the card |
| The Fast and the Furious / Drift / SuperCars | windowsloader | OK | PIN replaced by the card |
| Wacky Races | windowsloader | OK | password replaced by the card |
| Battle Gear 4 Tuned | windowsloader | OK | NESYS server (cars, plates); homemade progression rules, the original ones are unknown |
| F-Zero AX | Dolphin + FZeroCard bridge | OK | Triforce card stored on the server |
| Club Kart | Flycast + ClubKartCard bridge | OK | magnetic card stored on the server |
| Wangan Midnight Maximum Tune 3 / 3DX+ | linuxloader | Not tested | magnetic cards; upload to the server not checked yet |

### SEGA Model 2 / Model 3 classics (`supermodel` module), new in 1.2.0

Daytona USA, Sega Rally, Scud Race and the other Model 2 and Model 3 games run by Supermodel: the best scores of
every cabinet are brought together in the game's own tables and on the website. You need a Supermodel build with
the `-score-server` option (see 7.6); the official one does not have it. Not tested in the LAN edition.

**Common limit:** to read real badges, you need an emulator that supports an NFC reader (windowsloader,
linuxloader, Flycast or Dolphin with their card bridge). Without a reader, windowsloader can also insert a
virtual card (a number typed in its options).

---

## 2. What you need

- **A server PC** switched on while people play: Windows 10/11 64-bit, or 64-bit Linux (Debian, Ubuntu…), or
  any machine with Docker. An old PC or a mini PC is enough (200 MB of RAM).
- **A static IP** for that PC on your network (a DHCP reservation in your router, or a manual IP). This guide
  uses **`192.168.1.50`** as the example: replace it everywhere with yours.
  - Windows: `ipconfig` in a command prompt, the "IPv4 Address" line.
  - Linux: `ip -4 addr`.
- **The cabinets or game PCs on the same network** (same router or same switch).
- For real cards: an NFC reader (see [section 8](#8-cards-nfc-badges-and-readers)).

Nothing else: the .NET runtime is included in the Windows and Linux archives.

---

## 3. Installation

Download the archive for your system from the [releases page](../../releases):

| Archive | For |
|---|---|
| `ArcServer-LAN-<version>-win-x64.zip` | Windows 10/11 64-bit |
| `ArcServer-LAN-<version>-linux-x64.tar.gz` | 64-bit Linux, native or Docker |

Each archive contains:

```
ArcServer(.exe)          the server
config/                  the settings (core.yaml + one file per game)
data/                    the SQLite database, created on the first start
titles/idac/data/        to fill in for Initial D THE ARCADE (see 4.3)
titles/idac/data-arcserver/  our IDAC event files, to copy over it
TUTORIAL.md, TUTORIEL.md this guide, in English and in French
ArcServerManager.exe     (Windows) the server in a window (in French), instead of start.bat if you like
start.bat / start.sh     start script
open-firewall.bat        (Windows) opens the ports
arcserver.service        (Linux) systemd service
Dockerfile, docker-compose.yml   (Linux) Docker
```

### 3.1 Windows

1. Unzip into a simple folder, for example `C:\ArcServer` (avoid `Program Files`).
2. Open `config\core.yaml` in Notepad and put your PC's IP in `hostname:` (see [section 4](#4-server-configuration)).
3. Right-click `open-firewall.bat` > **Run as administrator**: the ports are opened for the **private** network.
   Check that your Windows network is set to "Private" (Settings > Network & Internet > the connection's
   properties).
4. Double-click `start.bat`. The window shows the log; leave it open while people play.

`ArcServerManager.exe` does the same in a window, in French only: start, stop, log, players, cards, games. It
changes the same settings. Do not use both at once. It is less tried than `start.bat`.

To start ArcServer when Windows starts: a shortcut to `start.bat` in `shell:startup` (Win+R, type
`shell:startup`), or a scheduled task "At log on".

If Windows SmartScreen blocks the exe: "More info" > "Run anyway" (the exe is not signed).

### 3.2 Linux (native)

```sh
sudo mkdir -p /opt/arcserver
sudo tar -xzf ArcServer-LAN-<version>-linux-x64.tar.gz -C /opt/arcserver --strip-components=1
sudo useradd --system --home /opt/arcserver arcserver
sudo chown -R arcserver: /opt/arcserver
sudo nano /opt/arcserver/config/core.yaml      # hostname: the server's IP
```

Port 80 is a "privileged" port. Two options:

- **systemd service** (recommended, it grants the right to open port 80):

  ```sh
  sudo cp /opt/arcserver/arcserver.service /etc/systemd/system/
  sudo systemctl daemon-reload
  sudo systemctl enable --now arcserver
  journalctl -u arcserver -f        # follow the log
  ```

- **By hand**: `sudo setcap cap_net_bind_service=+ep /opt/arcserver/ArcServer`, then `./start.sh`.

Firewall (if `ufw` is active), allowing only your local network:

```sh
sudo ufw allow from 192.168.1.0/24 to any port 80,271,8080,8443,9002,10000,22345,51783 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 2468:33030 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 2469:51784 proto udp
# only if ArcServer runs on a cabinet's PC (section 5.1):
sudo ufw allow from 192.168.1.0/24 to any port 61783 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 61457,61784 proto udp
```

### 3.3 Docker

On a Linux machine with Docker and Docker Compose:

```sh
mkdir arcserver && cd arcserver
tar -xzf ../ArcServer-LAN-<version>-linux-x64.tar.gz --strip-components=1
nano config/core.yaml          # hostname: the Docker machine's IP
docker compose up -d --build
docker logs -f arcserver-lan
```

The container uses the **host network**: the cabinets talk straight to the machine's ports, UDP included,
with no relay. The `config/`, `cert/`, `logs/`, `data/` and `titles/` folders stay on the machine (volumes):
you can recreate the container without losing anything.

Docker Desktop on Windows or macOS does not handle the host network well: on those systems, use the native
Windows archive instead.

---

## 4. Server configuration

All the settings are in `config/`. They are YAML files: indentation matters (spaces, never tabs). Restart
ArcServer after every change.

### 4.1 `core.yaml`: the essentials

| Key | Value | What it is for |
|---|---|---|
| `server.listen_address` | `0.0.0.0` | listen on every network card |
| `server.hostname` | **the server's LAN IP** | the address given to the cabinets: **change it** |
| `server.port` | `80` | title server and ALL.Net (HTTP) |
| `server.name` | `ArcServer` | the server's name, shown by the games and the website (30 characters, no accents); also on the server name and region page |
| `server.region_id` / `region_name` | `1` / `JAPAN` | the region the games show; also on that page |
| `server.is_develop` | `False` | `True` = very detailed log (slower) |
| `server.allow_unregistered_serials` | `True` | accept every cabinet without declaring it |
| `server.allow_user_registration` | `True` | create an account the first time a card is inserted |
| `access.admins` | empty | the website's administrators, comma separated (see 9.1) |
| `access.mode` | `audit` | `audit`: every cabinet is served; `enforce`: only those whose keychip is accepted (see 9.5) |
| `database.protocol` | `sqlite` | or `mysql` for MariaDB (see 10.3) |
| `database.name` | `data/arcserver` | the file `data/arcserver.db` |
| `frontend.enable` / `port` | `True` / `8080` | management website |
| `frontend.secret` | empty | the key of the website's sessions. Empty: a new key at each start, so you sign in again afterwards. Otherwise 32 bytes in base64 (Linux: `openssl rand -base64 32`) |
| `billing.port` / `bind_port` | `8443` / `8443` | HTTPS billing for SEGA games |
| `aimedb.port` | `22345` | Aime card server |
| `aimedb.key` | `Copyright(C)SEGA` | Aime protocol key (do not change) |

If you change a port, change it in the emulators and in the firewall too.

### 4.2 One file per game

Each game has its own file, with at least `server.enable: True`. To turn a game off, the website's **Games**
page is the easiest way (see 9.2); you can also write `False` here:

| File | Game(s) | Useful settings |
|---|---|---|
| `idz.yaml` | Initial D Zero | `server.news` (text shown on the cabinet), ports `userdb` 10000, `match` 10010, `echo` 10020 |
| `id8.yaml` | Initial D 8 / 7 / 6 | ports `store_monitor` 51457 (UDP), `store_monitor_bind` (= `store_monitor` by default), `store_db` 51783 (TCP), `store_db_bind` (= `store_db` when native); `timing.first_byte_wait_ms`; `games: id6: False` (or `id7`, `id8`) turns just one of the three off |
| `id45.yaml` | Initial D 4 / 5 export | `export_country`: CHN, HKG, KOR, MYS, SGP or TWN (not JPN, which these versions refuse) |
| `idac.yaml` | Initial D THE ARCADE | seasons, events, rounds; the website's events page is the easiest way (see 9.3) |
| `swdc.yaml` | SEGA World Drivers Championship | nothing to change |
| `mkdx.yaml` | Mario Kart Arcade GP DX | nothing to change |
| `wangan.yaml` | Wangan Midnight MT6 / 6R / 6RR | `server.port` 9002, `game.shop_name`, `game.country` |
| `rawthrills.yaml` | per-card profiles, Battle Gear 4 | `bg4.shop_name`, `bg4.shop_area`, `bg4.plate_area` (ASCII text on the plates) |
| `supermodel.yaml` | SEGA classics (Supermodel) | nothing to change |

What you set on the website wins over these files (it is kept in `data/`, with the database).

Any key can also be given by an environment variable `CFG_<file>_<section>_<key>`, for example
`CFG_core_server_hostname=192.168.1.50` (handy with Docker).

### 4.3 Initial D THE ARCADE: the data

IDAC needs ARTEMiS's data files (`timeRelease_v*.json`, `avatarGacha.json`…), which are not provided here.
Get the `titles/idac/data` folder from the [ARTEMiS](https://gitea.tendokyu.moe/Hay1tsme/artemis) repository
and copy its contents into `titles/idac/data/` next to ArcServer. **Then** copy the contents of
`titles/idac/data-arcserver/` (provided) over it: these are our rounds and events for the recent versions.
Without ARTEMiS's data, the log shows "TimeRelease file not found" when the cabinet starts.

The log may also report a few missing stamp or round files (`9th_Play_Stamp`, `round_S1R1`…): neither ARTEMiS
nor this archive has them. The event concerned is simply skipped.

**Port 271.** The game checks its server's address: with a different one, it stops at the start of a race (2.50
and later). So ArcServer always gives it `http://sdac-gm01.sega-initiald.net:271` and listens on that port by
itself. There is nothing to set, but TCP port 271 must be free and open in the firewall. windowsloader sends that
name to ArcServer; for a real cabinet or another loader, see 7.5.

### 4.4 Certificates

On the first start, the LAN edition creates in `cert/`:

- `billing.key`: the key that signs the billing replies;
- `server.pem` / `server.key`: the billing HTTPS certificate (port 8443);
- `title.pem` / `title.key`: the title server's HTTPS certificate;
- Wangan Midnight makes its own in memory if `cert/title.pem` is missing.

They are self-signed, in the name of `server.hostname`. If your IP changes, delete `cert/server.*` and
`cert/title.*`: they will be made again on the next start. You can also put your own files there; they are
never overwritten.

Initial D 8 on a **real** cabinet speaks TLS 1.0 with an old OpenSSL that wants a SHA-1 certificate signed by
an authority it knows. In that case, put a suitable certificate in `cert/id8-billing.pem` and
`cert/id8-billing.key` (next to the exe): ArcServer will give it to TLS 1.0 connections and keep the other one
for every other game.

---

## 5. Ports and firewall

| Port | Protocol | Service |
|---|---|---|
| 80 | TCP | title server, ALL.Net, per-card profiles, NESYS (Battle Gear 4) |
| 271 | TCP | Initial D THE ARCADE (new in 1.2.0) |
| 8080 | TCP | website |
| 8443 | TCP | billing (HTTPS) |
| 22345 | TCP | Aimedb (Aime cards) |
| 9002 | TCP | Wangan Midnight MT6 / 6R / 6RR (HTTPS) |
| 10000 | TCP | Initial D Zero, UserDB |
| 10001, 10003, 10004, 10006, 10007, 10010, 10011, 10020 | UDP | Initial D Zero, echoes |
| 51457 | UDP | Initial D 8, server box |
| 51783 | TCP | Initial D 8, store database (STORE_DB) |
| 51784 | UDP | Initial D 8, "DB alive" check |
| 61457 (UDP), 61783 (TCP), 61784 (UDP) | | Initial D 8, only when ArcServer runs on a cabinet's PC (section 5.1) |
| 2468, 6666, 9876, 11876, 11976, 12929, 13029, 19876, 21876, 21976, 22929, 23029, 26666, 31876, 31976, 32929, 33029 | TCP | Initial D 4 / 5 export (INID) |
| the same + 1, 12353, 12354, 13345, 13346, 13349, 13350, 22353, 22354 | UDP | Initial D 4 / 5 export, server box and echoes |
| 20001, 20002, 22877, 22977 | UDP | Initial D THE ARCADE, network echoes |

On Windows, `open-firewall.bat` opens all of these for the **Private** network profile only. Do **not** forward
any of these ports on your router: the LAN edition would refuse connections from the Internet anyway.

### 5.1 ArcServer on a cabinet's PC (master)

A separate PC for ArcServer is still the simplest. But ArcServer can also run on one of the cabinets' PCs (the
"master"). The problem: on that PC, the game (or its server box) wants the same ports as ArcServer.

| Game on the master PC | What runs | Ports in conflict with ArcServer |
|---|---|---|
| Initial D 6, 7, 8 | the game itself | UDP 51457 (server box). Cabinet 2 also mixes up cabinet 1's game and the server box: same IP, same port |
| Initial D Zero | `ServerBoxD8_Nu_x64.exe`, cabinet 1's Sega server box | TCP 51783 (STORE_DB) and UDP 51457 |
| Initial D 4 / 5 | the game, through linuxloader | not checked yet (maybe UDP 13345 / 13346) |
| Initial D THE ARCADE | the game | none |

The solution: ArcServer listens 10000 ports higher (61457 and 61783), and windowsloader, on each cabinet, sends
what the game sends to the server to those ports, then puts the old ports back on the replies. The game does
not notice the difference.

ArcServer, `config/id8.yaml`:

```yaml
ports:
  store_monitor: 51457
  store_monitor_bind: 61457   # instead of 51457
  store_db: 51783
  store_db_bind: 61783        # instead of 51783; the "DB alive" check then moves to 61784
```

The master PC's firewall: UDP 61457, TCP 61783 and UDP 61784 (`open-firewall.bat` already opens them; on Linux,
see the `ufw` lines in section 3.2).

The `windowsloader.ini` of **every** Initial D 6, 7 or 8 cabinet, the master **and** the others (the server's
ports changed for everyone):

```ini
[Game.initiald8]
TITLE_HOST = 192.168.1.50       ; the master PC's IP
SERVER_PORT_SHIFT = 10000
```

The same line in `[Game.initiald7]` and `[Game.initiald6]` if those games are used. Initial D Zero needs no
setting in windowsloader: ArcServer only has to have left 51457 and 51783.

Without these settings, nothing changes: ArcServer keeps its usual ports.

> **Warning:**
> - The `SERVER_PORT_SHIFT` option is **not in a windowsloader release yet**: the fix is on its way.
> - This mode has **not been tested on a real cabinet yet**. If something goes wrong, send both logs
>   (windowsloader and ArcServer). At startup, ArcServer must show `ID8 server box on UDP 61457 (cabinets dial :51457 ...)`.
> - Initial D 4 / 5 has not been checked: keep a separate PC for ArcServer with those games.

---

## 6. First start and checks

At startup, the log should show:

```
LAN edition: billing signing key created at cert/billing.key          (first start only)
Artemis starting in production mode
LAN edition: only clients on the local network (...) are served; no online battle, no national duel
Created the SQLite database                                            (first start only)
Title idz serving SDDF
Title id8 serving SBZZ, SBYD, SBUU
...
```

From another PC on the network:

1. `http://192.168.1.50/` should show **Service OK**.
2. `http://192.168.1.50:8080/` opens the website.
3. Create your account on the website and become an administrator (see
   [9.1](#91-your-account-and-the-administrator)): that is where you set the games, the events and the server's name.

If it only works on the server itself, it is the firewall (section 5). If a port is already taken (another web
server on port 80, for example), the log says so at startup: stop the other program or change the port.

The logs are also written in `logs/`, one file per day.

---

## 7. Connecting the games

An arcade game looks for its original servers (SEGA's ALL.Net, Namco's NESYS, or nothing at all for games with
no network). So it has to be told to go to ArcServer. Emulators do it with a "server" option; a real cabinet
goes through DNS.

### 7.1 windowsloader (Windows: SEGA RingEdge / Nu / ALLS, Namco, Raw Thrills…)

[windowsloader](https://github.com/Legired/windowsloader) reads its settings from `windowsloader.ini` (or the
game's `<game>.ini`), section `[Game.<short name>]`. The easiest way is the in-game menu: **Tab** key > "Game
options", then restart the game.

Settings shared by the SEGA games (Initial D Zero, 6, 7, 8, SWDC…):

```ini
[Game.initiald8]
TITLE_SERVER = ARTEMIS          ; LOCAL = offline, ARTEMIS = ArcServer
TITLE_HOST = 192.168.1.50       ; ArcServer's IP (no http:// and no port)
TITLE_PORT = 80                 ; the server.port port
AIME_ACCESS_CODE = 01234567890123456789   ; virtual card (if there is no reader)
CARD_READER = PCSC              ; real reader (see section 8)
CARD_READER_DEVICE =            ; empty = the first reader found
KEYCHIP =                       ; the cabinet's own, only if the server is in enforce mode (see 9.5)
```

The sections' short names: `initiald8`, `initiald7`, `initiald6`, `idz`, `swdc`… (the ones the "Game options"
menu shows). You can write `TITLE_HOST = 192.168.1.50:80`: a port written with the host wins.

Per game:

- **Initial D Zero**: `TITLE_SERVER = ARTEMIS` is enough; ALL.Net, Aime and the UserDB are on the same host
  (`USERDB_PORT` = 10000 by default).
- **Initial D 8 / 7 / 6**: `TITLE_SERVER = ARTEMIS`; the cabinet finds its server box and its store database on
  ArcServer. With no card yet, buy one in the game: it will be kept under your card number.
- **Initial D THE ARCADE**: `TITLE_SERVER = ARTEMIS`, and the IDAC data on the server (see 4.3). Online battles find
  nobody in this edition; story, time trial and theory work with the card.
- **SEGA World Drivers Championship**: `TITLE_SERVER = ARTEMIS`. To link several PCs: `LINK` = the list of the
  cabinets' PC IPs, the main one first, the same line on every PC.
- **Mario Kart Arcade GP DX**: `AUTH_SERVER = 192.168.1.50` (the cabinet's authentication daemon is pointed at
  ArcServer), plus `BANAPASS_ACCESS_CODE` / `BANAPASS_CHIP_ID` for a virtual card, or `CARD_READER`.
- **Wangan Midnight MT6 / 6R / 6RR**: like the Namco games, ArcServer as the server; the card is a Banapass (real
  or virtual). The game speaks HTTPS on port 9002.
- **Batman, Dirty Drivin', Fast & Furious, Wacky Races, Battle Gear 4 Tuned**: nothing to set up on the game's
  network side; windowsloader uploads and fetches the profile on ArcServer when a card is inserted
  (`/rawthrills/profile/<game>/<card code>`). Put ArcServer's host in the game's options.

### 7.2 linuxloader (SEGA Lindbergh, Namco N2…)

[linuxloader](https://github.com/Legired/linuxloader) reads `linuxloader.ini` next to the game
(`./linuxloader --create config <game folder>` creates one).

- **Initial D 4 / 5 (export)**: section `[Cards]`, key `ARCSERVER = 192.168.1.50:80` and `AIME_ACCESS_CODE`
  (virtual card). The cabinet then talks to ArcServer's INID protocol (ports in section 5).
- **Wangan Midnight MT3 / 3DX+** (not tested): the N2 reader-printer's magnetic card (three tracks) is stored
  under the game `wmmt3` or `wmmt3dxp`. `CARDFILE_01` gives the local file; `[Game.mt3] NO_CARD_READER` is
  `true` by default (game without a card): set it to `false` to use the cards.

### 7.3 Flycast: Club Kart

The card goes through the **ClubKartCard.exe** bridge (started with the game). Its `ClubKart.ini` file, section
`[card]`:

```ini
[card]
server = 192.168.1.50   ; ArcServer's IP
port = 80               ; server.port
key = Insert            ; key that simulates a badge
flycast = C:\Emulators\flycast   ; Flycast's folder
```

The card's 69-byte track (the `clubkrt.zip.card` file) is stored under the game `clubkrt`.

### 7.4 Dolphin: F-Zero AX

The **FZeroCard** bridge reads the NFC badge and writes `User\Triforce\tricard_GFZJ8P.bin` for Dolphin (which
inserts the card when that file exists and takes it back when it disappears). Its `FZeroLAN.ini` file, section
`[card]`:

```ini
[card]
server = 192.168.1.50
port = 80
wait = 20000        ; ms after Dolphin starts before inserting the card
reader =            ; part of the PC/SC reader's name, empty = the first one
key = Insert
```

Game `fzero` on the server, 1 to 3 tracks of 69 bytes.

### 7.5 Real cabinets and other loaders (segatools…)

A cabinet or a loader that cannot be pointed at a server looks for the original names. Those names must point
to ArcServer's IP, with a local DNS server (Pi-hole, dnsmasq, Unbound, or your router's DNS feature):

| Name | To |
|---|---|
| `naominet.jp`, `ib.naominet.jp` | ArcServer's IP (ALL.Net: port 80; billing: port 8443) |
| `aime.naominet.jp` | ArcServer's IP (port 22345) |
| `sdac-gm01.sega-initiald.net` | ArcServer's IP (Initial D THE ARCADE, port 271) |

And in the cabinet's network settings: gateway and DNS = your router / your local DNS.

With segatools, it is the `[dns]` section of `segatools.ini` (`default=192.168.1.50`) and the `[keychip]`
section (`subnet` = your arcade's network, for example `192.168.1.0`).

This way has not been tried with 1.2.0: our tests go through windowsloader.

### 7.6 Supermodel: the SEGA classics

With a Supermodel build that has this option, add to the command line:

```
-score-server=192.168.1.50:80 -score-cabinet=CABINET1
```

`-score-cabinet` is this cabinet's name, shown on the website. Scores are sent when a table changes, and the best
ones of every cabinet come back into the game.

---

## 8. Cards, NFC badges and readers

### 8.1 The cards

| Card | Games | How ArcServer recognizes it |
|---|---|---|
| Aime (SEGA), MIFARE Classic | SEGA games, per-card profiles | its 20-digit access code |
| Amusement IC / FeliCa (recent Aime and Banapass, transit cards…) | all | its IDm converted to decimal |
| Banapass (Namco), MIFARE | Mario Kart DX, Wangan MT6 | its access code |
| NFC badge written with Badge NFC | all | a real Aime code |

The first time a card is inserted, ArcServer creates an account for it (if `allow_user_registration: True`).
After that, each game attaches its profile to it.

### 8.2 NFC badges: Badge NFC

[Badge NFC](https://github.com/Legired/badge-nfc) turns a blank **MIFARE Classic 1K** badge (a few cents each)
into an Aime card:

1. Start `BadgeNfc.exe`, put ArcServer's IP in the settings.
2. Put the badge on a **PC/SC** reader (ACR122U, ACR1252U, Sony RC-S380…).
3. "Find a free code", optionally a player name, then "Write badge".
4. The code is written, read back, then registered on ArcServer (an account is created).

NTAG, FeliCa or Banapass badges cannot be written: their code comes from their built-in identifier, and Badge
NFC can still register them on the server. A `badges.csv` record keeps track of every badge (useful if one is
lost).

### 8.3 The readers (on the cabinet or game PC)

In windowsloader, the `CARD_READER` option of each card game (Aime: SWDC, Initial D Zero, THE ARCADE, 6, 7, 8;
Banapass: Mario Kart DX, Wangan Midnight):

| `CARD_READER` | Hardware | `CARD_READER_DEVICE` |
|---|---|---|
| `EMULATED` (default) | none: virtual card, inserted with Insert / P1_Card | – |
| `PCSC` | ACR122U, Sony RC-S300 / RC-S380, any CCID reader | part of the reader's name, empty = the first one |
| `PN532` | NXP PN532 board on a serial port (HSU, 115200 baud) | the port, e.g. `COM5` |
| `SEGA` | SEGA Aime reader (837-15396, 837-15286) or a compatible Arduino | the port, e.g. `COM5` |
| `PICO` | AIC Pico (Raspberry Pi Pico + PN532 / PN5180) | empty: found automatically |

The AIC Pico reader reads badges written by Badge NFC very well (they are real Aime cards), but it cannot
**write** them: to prepare badges, you need a PC/SC reader on the PC.

---

## 9. The website and administration

`http://<server IP>:8080/` (if `frontend.enable: True`), only served to machines on the local network. It shows
every game's rankings (by course, by season for THE ARCADE) and each player's profile and cards. It is available
in English, French and other languages, and fits a phone's screen.

### 9.1 Your account and the administrator

1. On the website: **Sign in** > **Create an account**.
2. In `config/core.yaml`, write your player name in `access.admins` (several: comma separated):

   ```yaml
   access:
     admins: "marie"
   ```
3. Restart ArcServer, then sign in again: the **Administration** menu appears.

Players create their accounts the same way. On the access request page they can declare their card, or ask for a
virtual card or a keychip; you accept or refuse in Administration > access to the server. This is optional: a card
inserted on a cabinet works without a website account.

Forgotten password: no e-mail is sent. The administrator opens the player's page, makes a link (24 hours, one use)
and gives it to them.

### 9.2 "Games" page: turning a game on or off

Administration > **Games**. Untick a game, **save**, then restart the server (there is a button on the page):

- its cabinets are refused at startup: the game shows a server error or starts offline, without cards;
- it no longer appears on the website;
- cards, profiles and times are kept, and come back when you turn it on again.

Initial D 6, 7 and 8 are turned off separately. Initial D 4 and 5 go together, and so do the Raw Thrills games and
the other games' cards.

### 9.3 "Events" page

Administration > **game events**. Changes apply without restarting the server; a game that is already running
usually sees them after it restarts.

| Game | What you can set |
|---|---|
| Initial D THE ARCADE | per season: open rounds, automatic rotation (length, start date, next rounds); per version: stamps, time trials, battle gifts, collaborations, special modes, expansions |
| Initial D 8 | an arcade time attack: dates, course, time of day, road, title, accepted cars, prizes, stickers and frames |
| Initial D 7 | the arcade's time attacks, including SEGA's original ones |
| Initial D 6 | an arcade event |
| Initial D Zero | race of the month, surprise of the week, 2 on 2, expedition, stamps, daily gift |

At first, Initial D 6, 7 and 8 have no event. The other games have no events on this server.

### 9.4 The server's name and region

Administration > **server name and region**. One name (30 characters, no accents) and one region for every cabinet
and every game. The games only accept a Japanese prefecture, hence the list. Restart the game to see it.

### 9.5 Keychips: choosing which cabinets are accepted

The keychip is a cabinet's serial number.

- `access.mode: "audit"` (as shipped): **every** cabinet is served. Those without an accepted keychip are only
  noted in Administration > access to the server.
- `access.mode: "enforce"`: only the cabinets whose keychip you accepted are served. The loaders' default numbers,
  which are the same for everyone, are always refused.

At home, `audit` is enough. To move to `enforce`:

1. Administration > access to the server > assign a keychip directly: leave the number empty and it is generated.
   One keychip per cabinet.
2. In windowsloader (release of 24 December 2026 or later), the game's `KEYCHIP` option, or the **Tab** menu >
   "Game options" > the cabinet's keychip.
3. Check that nothing new is added to the "would be refused" list, then set `mode: "enforce"` and restart.

This mode has not been tried with the LAN edition. To go back: `audit`, then restart.

### 9.6 Ranking of IDAC's special modes

Maô 2nd and similar modes are not ranked by time. You need **one win** to be ranked; then the order follows the
highest round won, then the gap in metres. We worked this order out from the game: SEGA has not confirmed it.

---

## 10. Backup, updates, MariaDB

### 10.1 Backing up

Everything that matters is in three folders: `config/`, `data/` (the `arcserver.db` database) and `cert/`. Stop
ArcServer and copy them. To restore, put them back next to a new installation.

### 10.2 Updating (from 1.0.0 or 1.1.0)

1. Stop ArcServer and make a copy of its whole folder.
2. Unzip the new version into a **new** folder. (Over the old one, it would replace your settings.)
3. Copy into that new folder, from the old one: `data/`, `cert/`, `titles/idac/data/` and your `config/` files.
   Keep the new `config/` files you did not have (`supermodel.yaml`).
4. Copy the contents of `titles/idac/data-arcserver/` over `titles/idac/data/`.
5. Windows: run `open-firewall.bat` again as administrator (port 271 is new). Linux: add 271 to your rules.
6. Add to your `config/core.yaml` the `access:` part of the new file, with your player name in `admins`.
7. Start it. The new tables are added to your database; cards, profiles and times are kept.

Your old settings stay valid as they are; missing keys take their default value. To go back to the old version, use
the copy from step 1, database included.

With Docker: replace the files, then `docker compose up -d --build`.

### 10.3 MariaDB / MySQL instead of SQLite

For a large arcade or an existing ARTEMiS database (same schema):

```yaml
database:
  protocol: "mysql"
  host: "127.0.0.1"
  port: 3306
  username: "aime"
  password: "a-real-password"
  name: "aime"
```

With MariaDB, the schema must exist (ARTEMiS's). ArcServer's own tables (per-card profiles…) are created at
startup.

---

## 11. Troubleshooting

| Symptom | Where to look |
|---|---|
| The cabinet does not find the server | `http://IP/` from another PC must answer "Service OK"; otherwise firewall, or a wrong IP in `hostname` / `TITLE_HOST` |
| `LAN edition: refused <address>` in the log | the machine is not on a private network (VPN, public IP, mobile network): this is intended |
| A port "unavailable" at startup | another program is using it (web server, another ARTEMiS) |
| Aimedb "KEY NOT SET" | `aimedb.key` missing from `core.yaml` |
| The card is not read | the emulator's `CARD_READER`, the reader's driver, Windows' "Smart Card" service running (PC/SC) |
| Initial D 8: "DB server" fails | ports 51783 TCP and 51784 UDP; if the cabinet is slow to answer, raise `timing.first_byte_wait_ms` to 300 in `id8.yaml` |
| IDAC: "TimeRelease file not found" | IDAC data missing (4.3) |
| IDAC: the game stops at the start of a race | version 1.1.0, or port 271 taken by another program ("Port 271 unavailable" in the log) |
| IDAC: "offline" at startup | port 271 closed in the firewall, or the name `sdac-gm01.sega-initiald.net` missing from the DNS (7.5); otherwise restart the game |
| IDAC: online battle finds nobody | normal: no online play in the LAN edition |
| Initial D 8: error 5112 when making a card | `hostname` must be the server's IP on the local network, and port 51783 open |
| A game is refused at startup | it is off in the Games page (9.2), or `access.mode` is `enforce` without an accepted keychip (9.5) |
| No Administration menu | name missing from `access.admins`, server not restarted, or not signed in again (9.1) |
| The website asks to sign in again after each start | normal with an empty `frontend.secret` (4.1) |
| Everything is slow | `is_develop: False` in `core.yaml` |

For a bug report: the day's file in `logs/`, with `is_develop: True` while you reproduce the problem. Read it
over before sharing it: it contains your network's IP addresses and card numbers.

---

## 12. Licenses

- ArcServer works the way [ARTEMiS](https://gitea.tendokyu.moe/Hay1tsme/artemis) does, which is released under
  the WTFPL.
- Libraries included in the binaries: .NET 8 and ASP.NET Core (MIT), Entity Framework Core and its SQLite
  provider (MIT), Pomelo.EntityFrameworkCore.MySql and MySqlConnector (MIT), YamlDotNet (MIT), BouncyCastle
  (MIT), BCrypt.Net-Next (MIT), Google.Protobuf (BSD 3), SQLitePCLRaw (Apache 2.0) and SQLite (public domain).
  Details in `THIRD-PARTY-NOTICES.md`.
- The games, their names and their trademarks belong to their publishers. ArcServer contains no game files:
  you must own the games and the cabinets. Private, non-commercial use.
