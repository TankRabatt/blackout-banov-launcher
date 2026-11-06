<div align="center">

# Blackout Banov Launcher

**Der eigene DayZ-Launcher für den Server „Blackout Banov“**
Live-Status, Mods automatisch über Steam, Karte, Restart-Countdown und Start mit einem Klick.

[![Neueste Version](https://img.shields.io/github/v/release/TankRabatt/blackout-banov-launcher?label=Version&color=dda662)](https://github.com/TankRabatt/blackout-banov-launcher/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/TankRabatt/blackout-banov-launcher/total?color=dda662)](https://github.com/TankRabatt/blackout-banov-launcher/releases)
![Plattform](https://img.shields.io/badge/Windows-10%20%2F%2011-blue)
![Electron](https://img.shields.io/badge/Electron-NSIS--Installer-47848f)
![Sprachen](https://img.shields.io/badge/Sprachen-Deutsch%20%7C%20English-green)

[**⬇ Download**](https://github.com/TankRabatt/blackout-banov-launcher/releases/latest) ·
[Funktionen](#funktionen) ·
[Installation](#installation-für-spieler) ·
[Für Server-Betreiber](#für-server-betreiber) ·
[Fehlerbehebung](#fehlerbehebung) ·
[Entwicklung](#entwicklung)

![Übersicht](docs/screenshots/uebersicht.png)

<sub>Screenshots mit Beispieldaten.</sub>

</div>

---

## Inhaltsverzeichnis

1. [Überblick](#überblick)
2. [Screenshots](#screenshots)
3. [Funktionen](#funktionen)
4. [Installation (für Spieler)](#installation-für-spieler)
5. [So benutzt du den Launcher](#so-benutzt-du-den-launcher)
6. [Für Server-Betreiber](#für-server-betreiber)
7. [Datenschutz und Sicherheit](#datenschutz-und-sicherheit)
8. [Fehlerbehebung](#fehlerbehebung)
9. [Entwicklung](#entwicklung)
10. [Veröffentlichen eines Updates](#veröffentlichen-eines-updates)
11. [Bekannte Einschränkungen](#bekannte-einschränkungen)
12. [Hinweise](#hinweise)

---

## Überblick

Der **Blackout Banov Launcher** ist ein Windows-Programm für Spieler eines modded DayZ-PvP-Servers (Map **Banov**). Er zeigt auf einen Blick, ob der Server läuft, wie viele Spieler online sind und wann der nächste Restart kommt. Er sorgt dafür, dass alle nötigen Workshop-Mods installiert und aktuell sind, und startet DayZ mit den richtigen Parametern direkt auf den Server.

Der Launcher ist als normales Programm mit Installer und Deinstallation gebaut. Er aktualisiert sich selbst, sobald hier bei GitHub eine neue Version veröffentlicht wird.

**Für wen ist was?**

| Du bist … | Dann lies … |
|---|---|
| **Spieler** | [Installation](#installation-für-spieler) und [So benutzt du den Launcher](#so-benutzt-du-den-launcher) |
| **Server-Betreiber** | [Für Server-Betreiber](#für-server-betreiber) und die ausführliche [Server-Einrichtung](docs/server-einrichtung.md) |
| **Entwickler** | [Entwicklung](#entwicklung) |

---

## Screenshots

| Übersicht | Spieler |
|---|---|
| ![Übersicht](docs/screenshots/uebersicht.png) | ![Spieler](docs/screenshots/spieler.png) |

| Mods | Karte |
|---|---|
| ![Mods](docs/screenshots/mods.png) | ![Karte](docs/screenshots/karte.png) |

| Einstellungen |
|---|
| ![Einstellungen](docs/screenshots/einstellungen.png) |

---

## Funktionen

### Server-Status in Echtzeit
- **Online/Offline/Restart** mit Spielerzahl, Slot-Balken, Ping, Map, DayZ-Version und BattlEye-/Perspektive-Hinweis. Ein laufender Restart wird als „Restart“ angezeigt und nicht als Ausfall.
- **Server-Uptime** live vom Server (über den optionalen [Uptime-Agenten](#uptime-agent)). Ohne Agent rechnet der Launcher die Zeit seit dem letzten geplanten Restart.
- **Restart-Countdown** nach festem Restart-Plan, z. B. 00:00, 06:00, 12:00 und 18:00 Uhr. Ist ein Restart durch, springt die Anzeige sofort auf die nächste Zeit.
- **Spielerliste** mit Suche und „online seit“. Die Namen kommen über den Agenten (BattlEye-RCon).
- **Spielerverlauf** als Diagramm seit dem Start des Launchers.
- **Spieler-Spitze:** höchster gesehener Wert, wird **dauerhaft gespeichert** (bleibt nach dem Schließen und nach Updates erhalten). Mit der Maus über der Zahl siehst du, wann der Rekord erreicht wurde.

### Mods
- **Automatischer Download beim Klick auf SPIELEN:** Fehlende Mods werden über den laufenden Steam-Client abonniert und heruntergeladen. Der Fortschritt steht am Button und im Mods-Reiter. Danach startet DayZ von selbst. Es werden **keine Steam-Zugangsdaten** abgefragt.
- **Mod-Liste vom Server:** Der Agent liest die `-mod=`-Liste des laufenden Servers aus, die Reihenfolge stimmt automatisch.
- **Update-Erkennung:** Mods mit neuer Version sind blau als „Update verfügbar“ markiert. Pro Mod gibt es **Aktualisieren**, oben **Updates herunterladen (n)** für alle.
- **Mods prüfen und reparieren:** Erkennt unvollständige oder beschädigte Mods und lädt sie bei Bedarf neu.
- Fehlende Mods lassen sich auch per **In Steam öffnen** oder über eine Workshop-Sammlung holen.

### Spielstart
- Startet `DayZ_BE.exe` mit Auto-Connect (`-connect`, `-port`, `-password`, `-name`, `-mod=…`). Das Serverpasswort wird übergeben und nirgends angezeigt.
- **Leistungs-Voreinstellungen** für die Startparameter (Standard, Schneller Start, Wenig Arbeitsspeicher, Alle Prozessorkerne). Der Launcher empfiehlt eine Einstellung passend zum PC.
- Eigene Startparameter, Fenstermodus, Intro überspringen, CPU-Kerne und Arbeitsspeicher begrenzen.
- Der DayZ-Ordner wird über Steam gefunden, auch in weiteren Steam-Bibliotheken.
- Nach dem Start wahlweise minimieren, schließen oder offen lassen. Optional Autostart mit Windows.

### Karte
- Eigene **Rasterkarte** (1 Kästchen = 1 km, Buchstabe = West→Ost, Zahl = Süd→Nord) mit Zoom, Verschieben und Suche. Sie wird im Programm gezeichnet, es steckt kein fremdes Bildmaterial drin.
- Ein Klick auf die Karte kopiert die Koordinaten.
- **Marker** für Händler, Events und Orte kommen aus einer JSON-Liste, die der Server-Betreiber pflegt ([Beispiel](docs/map-markers.example.json)).
- Statt der Rasterkarte lässt sich ein eigenes Kartenbild einbinden.

### Hilfe und Diagnose
- **Willkommens-Assistent** beim ersten Start: DayZ-Ordner, Spielername, Systemcheck (läuft Steam? Server erreichbar? Mods?).
- **Verbindungstest:** misst Ping und Paketverlust und sagt, ob das Problem bei dir oder beim Server liegt.
- **Diagnose-Bericht** zum Kopieren oder Speichern, ohne Passwörter und ohne Spielernamen. IP-Adressen (außer der des Servers), Steam-IDs und der Windows-Benutzername werden geschwärzt.
- **Problem melden** mit einem Klick: schickt den Bericht per Discord-Webhook an den Server-Betreiber (nur wenn eingerichtet).

### Drumherum
- **Neuigkeiten** (Änderungsliste), einmalig nach jedem Update.
- **Selbst-Update:** prüft regelmäßig auf neue Versionen, prüft die Datei per SHA-256 und installiert still.
- **Discord-Status** („Spielt auf Blackout Banov, 23/60 Spieler online“), abschaltbar.
- **Zweisprachig:** Deutsch und Englisch, automatisch nach Windows-Sprache oder fest einstellbar.
- Discord- und Website-Button, IP kopieren.

---

## Installation (für Spieler)

**Voraussetzungen:** Windows 10 oder 11, **Steam** (angemeldet) und **DayZ** in deiner Bibliothek.

1. Auf der Seite [**Releases**](https://github.com/TankRabatt/blackout-banov-launcher/releases/latest) die Datei `Blackout-Banov-Launcher-Setup-….exe` herunterladen.
2. Die Datei starten und dem Installer folgen. Du kannst den Ordner wählen. Verknüpfungen auf Desktop und im Startmenü werden angelegt.
3. Beim ersten Start führt ein kurzer Assistent durch die Einrichtung. Danach klickst du auf **SPIELEN**.

**Windows-Warnung „Der Computer wurde durch Windows geschützt“ (SmartScreen):** Das ist normal für Programme ohne teures Code-Signing-Zertifikat. Auf **Weitere Informationen** klicken, dann auf **Trotzdem ausführen**.

**Updates** kommen automatisch: Der Launcher erkennt neue Versionen, zeigt ein Banner und installiert das Update auf Klick. Deine Einstellungen bleiben erhalten.

**Deinstallieren:** Windows-Einstellungen → Apps → „Blackout Banov Launcher“ → Deinstallieren. Deine Einstellungen unter `%APPDATA%\Blackout Banov Launcher` bleiben dabei bewusst erhalten, damit eine Neuinstallation nichts verliert. Den Ordner kannst du bei Bedarf selbst löschen.

---

## So benutzt du den Launcher

| Reiter | Inhalt |
|---|---|
| **Übersicht** | Spielerzahl, Ping, Server-Uptime, nächster Restart, Map, Spielzeit bzw. Spieler-Spitze und der Spielerverlauf |
| **Spieler** | Wer ist gerade online, mit Suche und Verweildauer |
| **Mods** | Alle Server-Mods mit Status (Installiert, Fehlt, Lädt, Update verfügbar, Beschädigt) und den Buttons zum Laden, Aktualisieren, Prüfen |
| **Karte** | Rasterkarte mit Zoom, Suche und Markern |
| **Neuigkeiten** | Änderungsliste des Launchers |
| **Einstellungen** | DayZ-Ordner, Name, Startparameter, Sprache, Discord-Status, Hilfe bei Problemen |

**Ablauf beim Klick auf SPIELEN**

1. Der Launcher prüft, ob DayZ gefunden wurde und der Server erreichbar ist.
2. Fehlende oder veraltete Mods werden über Steam geladen. **ABBRECHEN** stoppt das jederzeit.
3. DayZ startet mit allen Parametern und verbindet sich direkt mit dem Server.

Ist Steam nicht erreichbar, sagt der Launcher das und du kannst die Mods über **In Steam öffnen** manuell abonnieren.

---

## Für Server-Betreiber

Der Launcher wird über die Datei **`server.config.json`** an deinen Server angepasst. Sie wird beim Bauen in das Programm gelegt und liegt danach bei der installierten Version im Ordner `resources`. Eine Datei neben der `.exe` hat Vorrang.

> Die ausführliche Schritt-für-Schritt-Anleitung (Uptime-Agent, Firewall, Absicherung, Mod-Liste, Discord-Status) steht in **[docs/server-einrichtung.md](docs/server-einrichtung.md)**. Hier folgt die Kurzfassung.

### Konfiguration

```json
{
  "name": "Blackout Banov",
  "description": "Modded DayZ PvP · Banov",
  "ip": "123.45.67.89",
  "port": 2302,
  "queryPort": 2303,
  "password": "",
  "discord": "https://discord.gg/dein-link",
  "website": "",
  "timezone": "Europe/Berlin",
  "restartTimes": ["00:00", "06:00", "12:00", "18:00"],
  "restartWindowMinutes": 10,
  "modsFromServer": true,
  "statusPort": 8089,
  "statusKey": "<langer-zufälliger-schlüssel>",
  "pollSeconds": 15,
  "updateUrl": "https://api.github.com/repos/TankRabatt/blackout-banov-launcher/releases/latest",
  "updateCheckSeconds": 300,
  "mapImageUrl": "grid",
  "mapSize": 16000,
  "mapName": "Banov",
  "mapMarkersUrl": "",
  "discordClientId": "",
  "supportWebhookUrl": "",
  "mods": []
}
```

| Feld | Bedeutung |
|---|---|
| `name`, `description` | Titel und Untertitel im Launcher |
| `ip`, `port` | Adresse und Spiel-Port des Servers (Standard 2302) |
| `queryPort` | Steam-Query-Port, über den Spielerzahl, Ping und Map abgefragt werden. Muss in der Firewall für **UDP** offen sein. |
| `password` | Serverpasswort, wird beim Start automatisch übergeben und nie angezeigt |
| `discord`, `website` | Ziele der Buttons |
| `timezone` | Zeitzone des Servers für die Restart-Zeiten (IANA-Name, z. B. `Europe/Berlin`) |
| `restartTimes` | Geplante Restarts als `"HH:MM"`. Daraus entstehen Countdown und „Zeit seit Restart“. Leer = keine Anzeige. |
| `restartWindowMinutes` | So lange nach einer Restart-Zeit gilt ein Ausfall als „Restart“ (Standard 10) |
| `modsFromServer` | `true`: Mod-Liste vom Server-Agenten, `false`: nur die Liste unter `mods` |
| `mods` | Eigene Mod-Liste `[{ "id": "1559212036", "name": "CF" }]`. Die Reihenfolge ist die Ladereihenfolge, Abhängigkeiten zuerst. |
| `modCollectionUrl` | Optional: Workshop-Sammlung mit allen Mods für „Alle Mods abonnieren“ |
| `statusPort`, `statusUrl` | Port bzw. Adresse des Uptime-Agenten (Standard 8089) |
| `statusKey` | Zugriffsschlüssel des Agenten (gleicher Wert wie in `agent.key` auf dem Server) |
| `pollSeconds` | Abfrage-Intervall in Sekunden |
| `updateUrl`, `updateCheckSeconds` | Wo der Launcher nach neuen Versionen sucht und wie oft |
| `mapImageUrl` | `"grid"` für die eingebaute Rasterkarte, oder eine https-Adresse eines eigenen Kartenbilds |
| `mapSize`, `mapName` | Kantenlänge der Karte in Metern (z. B. 16000) und Name |
| `mapMarkersUrl` | https-Adresse einer JSON-Liste mit Markern (siehe [Beispiel](docs/map-markers.example.json)) |
| `discordClientId`, `discordLargeImage` | Application-ID und Bildname für den [Discord-Status](#discord-status) |
| `supportWebhookUrl` | Discord-Webhook für „Problem melden“. Leer = Funktion aus. |

### Uptime-Agent

Das Steam-Query-Protokoll liefert keine Uptime, keine Mod-Liste und keine Spielernamen. Dafür läuft auf dem Server-Rechner ein kleiner Agent (Ordner [`server-agent`](server-agent)), der drei Dinge meldet:

- **Server-Uptime** (Startzeit des Prozesses `DayZServer_x64.exe`)
- **Mod-Liste** aus dem `-mod=`-Startparameter, mit Workshop-IDs und Namen
- **Spielerliste** mit Namen über BattlEye-RCon

**Einrichtung unter Windows:** Ordner `server-agent` auf den Server-Rechner kopieren und `install-uptime-agent.bat` doppelklicken. Die Datei fragt nach Administratorrechten, kopiert den Agenten nach `C:\BlackoutBanov\server-agent`, öffnet TCP 8089 in der Windows-Firewall, richtet den Autostart ein und zeigt zur Kontrolle seine Antwort. Entfernen mit `uninstall-uptime-agent.bat`, Fehlersuche mit `diagnose-agent.bat`. Für Linux gibt es `uptime-agent.py`. Hat dein Hoster eine eigene Firewall, muss dort ebenfalls TCP 8089 offen sein.

**Absicherung (seit 1.14.0):**
- Jede Abfrage trägt den Header `X-BB-Key`. Ohne den richtigen Schlüssel antwortet der Agent mit `401`.
- Höchstens 60 Anfragen pro Minute und IP, danach `429`.
- Nur lesender Zugriff (`GET`/`HEAD`). Es werden keine Serverpfade gemeldet.
- **Wichtig:** Der Schlüssel steckt im Launcher und ist damit kein echtes Geheimnis. Er hält Scanner und Zufallsbesucher fern, mehr nicht. Der Agent liefert ohnehin nur Uptime, Mod-Liste und Spielernamen.
- Reihenfolge beim Einführen oder Wechseln des Schlüssels: **erst** den Launcher mit dem neuen Schlüssel veröffentlichen und von den Spielern aktualisieren lassen, **danach** den Agenten installieren.

### Restart-Plan

Trage die automatischen Restart-Zeiten deines Servers in `restartTimes` ein, z. B. alle sechs Stunden:

```json
"restartTimes": ["00:00", "06:00", "12:00", "18:00"]
```

Der Launcher zeigt den Countdown zum nächsten Restart. Ist die Zeit erreicht, springt er sofort auf den nächsten Eintrag, nach 18:00 Uhr also auf 00:00 Uhr am nächsten Tag. Rund um die Restart-Zeit steht „Restart“ statt „Server down“.

### Mods

Es gibt zwei Quellen für die Mod-Liste: die automatische Liste vom Agenten (`modsFromServer: true`, empfohlen) oder die feste Liste in `mods`. Ist der Agent kurz nicht erreichbar, nutzt der Launcher die zuletzt gelesene Liste. Selbst gebaute Mods ohne Workshop-ID kann der Agent nicht melden. Spieler müssen sie von Hand installieren.

Der **Download** läuft über die Steam-Schnittstelle `ISteamUGC` des laufenden Steam-Clients des Spielers, mit derselben Wirkung wie „Abonnieren“ im Workshop. Zugangsdaten werden nie abgefragt. Spieler können den Automatismus in den Einstellungen abschalten.

### Karte und Marker

Standardmäßig zeigt der Launcher die eingebaute **Rasterkarte**. Für Händler und andere Orte hinterlegst du eine JSON-Datei (öffentlich per https erreichbar) und trägst die Adresse in `mapMarkersUrl` ein:

```json
[
  { "name": "Händler Nord", "category": "Händler", "x": 7500, "z": 8300, "note": "Waffen und Munition" },
  { "name": "Flugplatz",    "category": "Events",  "x": 9800, "z": 5600 }
]
```

`x` und `z` sind Spielkoordinaten in Metern. `category` bestimmt Farbe und Filter.

### Discord-Status

Im Discord-Profil des Spielers steht dann „Spielt auf Blackout Banov“ mit der Spielerzahl und einem Button zum Server. Einmalig einrichten:

1. Auf <https://discord.com/developers/applications> eine **New Application** anlegen. Der Name erscheint als „Spielt …“.
2. Die **Application ID** in `discordClientId` eintragen.
3. Unter **Rich Presence → Art Assets** ein quadratisches Logo hochladen und `logo` nennen (oder den Namen in `discordLargeImage` eintragen).

Der Launcher spricht direkt mit dem laufenden Discord-Programm, es werden keine Zugangsdaten gebraucht.

### „Problem melden“

Mit einem Discord-Webhook (`supportWebhookUrl`) können Spieler ihr Problem samt Diagnose-Bericht mit einem Klick an einen privaten Support-Kanal schicken. Der Bericht enthält keine Passwörter und keine Spielernamen, und der Webhook pingt niemanden an. **Die Webhook-Adresse ist ein Geheimnis:** wer sie kennt, kann in den Kanal schreiben. Sie steckt im ausgelieferten Launcher, nutze deshalb einen eigenen Kanal, den du notfalls neu erzeugen kannst.

---

## Datenschutz und Sicherheit

**Was der Launcher sendet:**
- Abfragen an **deinen Spiel-Server** (Query-Port) und an den **Uptime-Agenten** (Port 8089).
- Anfragen an die **GitHub-API** (Update-Prüfung) und gegebenenfalls an Steam (Mod-Stand).
- Nur wenn der Spieler es auslöst: den Diagnose-Bericht per **Problem melden**.
- Nichts davon enthält Passwörter. Es gibt keine Werbung und keine Statistik-Dienste.

**Was lokal gespeichert wird** (`%APPDATA%\Blackout Banov Launcher`): Einstellungen, Zwischenspeicher der Mod-Liste, die Spieler-Spitze und Kartendaten.

**Weitere Punkte:**
- Der Launcher verlangt **keine** Steam-Zugangsdaten und keine Discord-Zugangsdaten.
- Updates werden vor der Installation per **SHA-256-Prüfsumme** geprüft.
- Der Installer ist nicht signiert, daher die SmartScreen-Warnung (siehe [Installation](#installation-für-spieler)).
- Die Datei `server-agent/agent.key` und der `statusKey` in `server.config.json` gehören zusammen. Erzeuge für deinen eigenen Server immer einen **eigenen** zufälligen Schlüssel.

---

## Fehlerbehebung

**Der Status zeigt „Server antwortet nicht“, obwohl er läuft.**
Prüfe, ob der `queryPort` stimmt und in der Firewall für **UDP** offen ist. Der Query-Port steht in den Startparametern des Servers (`steamQueryPort`). Unter Einstellungen → Hilfe bei Problemen hilft der **Verbindungstest**.

**„Server-Uptime“ zeigt nur „–“ oder „Uptime-Agent auf dem Server nötig“.**
Der Agent läuft nicht, TCP 8089 ist gesperrt oder der Schlüssel passt nicht. Auf dem Server `diagnose-agent.bat` ausführen. Vom eigenen PC kann `http://<Server-IP>:8089/` getestet werden. Ohne den richtigen Schlüssel kommt dort `401`, das ist gewollt.

**Mods werden nicht heruntergeladen.**
Steam muss laufen und angemeldet sein, und DayZ muss in der Bibliothek stehen. Sonst bleibt der Weg über **In Steam öffnen**. Der Download selbst läuft in Steam, bei großen Mods kann er dauern. Mit **Mods prüfen** und **Reparieren** lassen sich beschädigte Mods neu laden.

**DayZ wurde nicht gefunden.**
Unter Einstellungen den DayZ-Ordner (der Ordner mit `DayZ_BE.exe`) über **Durchsuchen** wählen.

**Der Discord-Status erscheint nicht.**
Discord muss laufen. Beim Server-Betreiber muss `discordClientId` gesetzt und das Logo `logo` hochgeladen sein. In den Einstellungen darf „Discord-Status anzeigen“ nicht abgeschaltet sein.

**Windows blockiert den Installer.**
Siehe [SmartScreen](#installation-für-spieler). Auf **Weitere Informationen** und **Trotzdem ausführen** klicken.

**Nichts hilft.**
Einstellungen → Hilfe bei Problemen → **Diagnose kopieren** oder **Problem melden**, und den Bericht an den Server-Betreiber geben.

---

## Entwicklung

Der Launcher ist eine **Electron**-Anwendung (Node.js, ohne Frontend-Framework). Die Mod-Downloads laufen über `steamworks.js` in einem eigenen Hilfsprozess.

### Voraussetzungen und Start

```bash
git clone https://github.com/TankRabatt/blackout-banov-launcher.git
cd blackout-banov-launcher
npm install
npm start          # Launcher starten
npm test           # alle Tests
```

### Installer bauen

```bash
npx electron-builder --win nsis -c.win.signAndEditExecutable=false -p never
```

Das Ergebnis liegt in `dist/` als `Blackout-Banov-Launcher-Setup.exe`. Unter Linux braucht der NSIS-Bau **Wine**. Die Fehlermeldung `Cannot read properties of null (reading 'channel')` am Ende ist harmlos, solange die Setup-Datei da ist. Auf Windows läuft `npm run dist`.

### Projektstruktur

```
├── main.js                  Hauptprozess: Status-Abfrage, Einstellungen, Start, Mod-Download, Updates
├── preload.js               sichere Brücke zwischen Hauptprozess und Oberfläche
├── renderer/                Oberfläche (index.html, app.js, styles.css)
├── src/                     Module des Hauptprozesses
│   ├── a2s.js               Steam-Query (Spielerzahl, Ping, Map)
│   ├── status.js            Statusautomat: online / restart / starting / down
│   ├── schedule.js          Restart-Plan und Countdown
│   ├── uptime.js            Abfrage des Uptime-Agenten
│   ├── steam.js, steamdl.js, steam-helper.js, workshop.js   Steam- und Mod-Logik
│   ├── mapdata.js           Karte und Marker
│   ├── peak.js              dauerhaft gespeicherte Spieler-Spitze
│   ├── discord.js           Discord-Status (Rich Presence)
│   ├── support.js           „Problem melden“ per Webhook
│   ├── diagnose.js, dayzlogs.js, sysinfo.js, nettest.js     Diagnose und Verbindungstest
│   ├── updater.js           Selbst-Update
│   ├── presets.js           Leistungs-Voreinstellungen
│   └── i18n.js, i18n-en.js  Übersetzungen
├── server-agent/            Agent für den Server-Rechner (PowerShell / Python)
├── installer/installer.nsh  zusätzliche Installer-Schritte
├── tools/                   Hilfsprogramme zum Veröffentlichen
├── test/                    Tests
├── docs/                    Anleitungen, Beispiel-Marker, Screenshots
├── server.config.json       Einstellungen für deinen Server
└── changelog.json           Änderungsliste (Deutsch und Englisch)
```

### Tests

`npm test` führt alle Testdateien aus, darunter Abfrage-Protokoll, Statusautomat, Restart-Plan, Updater, Steam- und Mod-Logik, Diagnose, Karte, Spieler-Spitze und die Vollständigkeit der Übersetzungen. Für den Agenten gibt es zusätzlich `test/agent-guard.test.ps1` (benötigt PowerShell).

### Übersetzungen

Alle Texte in der Oberfläche stehen als deutscher Satz im Code, geschrieben als `t('Deutscher Text')`. Die englische Entsprechung steht in `src/i18n-en.js`. Der Test prüft, dass keine Übersetzung fehlt. Die Änderungsliste hat dazu in `changelog.json` je Eintrag `changes` (Deutsch) und `changes_en` (Englisch).

### Neue Version vorbereiten

1. Änderung machen und `npm test` ausführen.
2. `version` in `package.json` erhöhen (muss höher sein als die zuletzt veröffentlichte).
3. Oben in `changelog.json` einen Eintrag mit kurzen Sätzen für Spieler ergänzen.
4. Installer bauen und [veröffentlichen](#veröffentlichen-eines-updates).

---

## Veröffentlichen eines Updates

Der Launcher sucht über `updateUrl` nach dem **neuesten GitHub-Release**. Ein Release besteht aus dem Installer `Blackout-Banov-Launcher-Setup-<Version>.exe`. Die Release-Beschreibung ist die Änderungsliste, die der Launcher den Spielern zeigt.

Im Ordner `tools` liegen Hilfsprogramme für Windows:

| Datei | Zweck |
|---|---|
| `Release-veroeffentlichen.bat` | Baut aus dem Ordner `release` die Installer-Datei zusammen, prüft die Prüfsumme, erstellt die Beschreibung automatisch und veröffentlicht das Release (fragt vorher nach). |
| `Release-veroeffentlichen-automatisch.bat` | Dasselbe ohne Rückfragen. |

Voraussetzung ist die GitHub CLI (`gh`), die bei Bedarf installiert wird, und eine einmalige Anmeldung bei GitHub. Danach räumt das Programm den Ordner `release` auf. Sobald ein Release veröffentlicht ist, bekommen alle Spieler beim nächsten Start das Update angeboten.

---

## Bekannte Einschränkungen

- **Nur Windows.** Linux und macOS werden nicht unterstützt.
- **Steam und DayZ sind Pflicht.** Der Mod-Download läuft über den laufenden Steam-Client. Während des Downloads zeigt Steam den Spieler kurz als „DayZ spielt“ an.
- **Spielernamen** gibt es nur mit dem Uptime-Agenten. Die normale Server-Abfrage liefert bei DayZ meist nur namenlose Einträge.
- Die **Spieler-Spitze** zählt nur, was dieser Launcher selbst gesehen hat. Sie ist je Spieler-PC verschieden und nicht der echte Rekord des Servers.
- Die **Karte** ist eine Rasterkarte ohne Geländedarstellung. Ein eigenes Kartenbild lässt sich einbinden (`mapImageUrl`), das Urheberrecht daran liegt beim Betreiber.
- Der Installer ist **nicht signiert**, Windows zeigt deshalb beim ersten Start eine Warnung.

---

## Hinweise

- Dies ist ein **inoffizielles Fan-Projekt** für einen privaten Server. Es steht in keiner Verbindung zu Bohemia Interactive. „DayZ“ ist eine Marke von Bohemia Interactive.
- Steam und Discord sind Marken ihrer jeweiligen Inhaber.
- In diesem Repository ist keine Lizenzdatei hinterlegt. Ohne Lizenz gilt grundsätzlich das Urheberrecht des Autors.

---

<div align="center">

**Blackout Banov** · gebaut mit Electron · Fragen und Probleme gern über den Discord-Server oder als [Issue](https://github.com/TankRabatt/blackout-banov-launcher/issues)

</div>
