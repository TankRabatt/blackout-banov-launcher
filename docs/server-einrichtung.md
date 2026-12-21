# Server-Einrichtung im Detail

Ausführliche Anleitung für Server-Betreiber (Konfiguration, Uptime-Agent, Mod-Download, Absicherung, Diagnose, Discord-Status). Den Überblick über das Projekt gibt die [README](../README.md).

> [!NOTE]
> **Der Launcher ist noch im Aufbau.** Funktionen und Einstellungen können sich ändern.

## Was er kann

- **Live-Status** des Servers: online/offline, Spielerzahl mit Slot-Balken, Ping, Map, Version, Spielzeit im Spiel, BattlEye/1st-Person-Flags
- **Echte Server-Uptime** (über den Uptime-Agenten auf dem Server) und **Restart-Countdown** (aus deinem Restart-Plan)
- **Spielerliste** mit Suche und „online seit“
- **Spielerverlauf** als Diagramm (seit Launcher-Start)
- **Mod-Check**: zeigt, welche Workshop-Mods installiert sind, öffnet fehlende direkt in der Steam-App und zeigt live „Fehlt → Lädt … → Installiert“
- **Neue Server-Mods** erscheinen mit Hinweisleiste und Download-Button, **beschädigte Mods** werden automatisch erkannt und lassen sich mit einem Klick reparieren
- **SPIELEN-Button**: startet `DayZ_BE.exe` mit Auto-Connect (`-connect`, `-port`, `-password`, `-name`, `-mod=…`)
- DayZ-Ordner wird automatisch über Steam gefunden (inkl. weiterer Steam-Bibliotheken)
- Discord-/Website-Button, IP kopieren

## 1. Server eintragen (`server.config.json`)

```json
{
  "name": "Blackout Banov",
  "description": "Modded DayZ PvP · Banov",
  "ip": "123.45.67.89",
  "port": 2302,
  "queryPort": 27016,
  "password": "",
  "discord": "https://discord.gg/dein-link",
  "website": "",
  "timezone": "Europe/Berlin",
  "restartTimes": ["04:00", "08:00", "12:00", "16:00", "20:00", "00:00"],
  "statusUrl": "",
  "statusPort": 8089,
  "pollSeconds": 15,
  "mods": [
    { "id": "1559212036", "name": "CF" }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `ip`, `port` | Server-IP und Spiel-Port (Standard 2302) |
| `queryPort` | Steam-Query-Port, über den Spielerzahl & Co. abgefragt werden. In der `serverDZ.cfg` bzw. den Startparametern des Servers (`steamQueryPort`), häufig 27016. Muss in der Firewall für **UDP** offen sein. |
| `password` | Serverpasswort – wird beim Start automatisch übergeben (nicht in der Oberfläche sichtbar) |
| `restartTimes` | Geplante Restarts in der Serverzeitzone (`timezone`). Daraus werden Countdown und „Zeit seit Restart“ berechnet. |
| `statusUrl` | Optional: URL, die JSON mit `{"uptimeSeconds": 12345}` oder `{"startedAt": "2026-10-30T04:00:00Z"}` liefert – dann zeigt der Launcher die echte Server-Uptime. |
| `mods` | Alle Workshop-Mods, die Spieler brauchen (ID aus der Workshop-URL). **Reihenfolge = Ladereihenfolge**, Abhängigkeiten (z. B. CF) zuerst. |

### Server-Uptime (Uptime-Agent)
Das Steam-Query-Protokoll liefert keine Uptime. Für die **echte Gesamt-Uptime** läuft auf dem Rechner, auf dem der DayZ-Server läuft, ein kleiner Agent (Ordner `server-agent`), der die Startzeit des Prozesses `DayZServer_x64.exe` meldet:

**Am einfachsten (Windows):** Ordner `server-agent` auf den Server-Rechner kopieren und `install-uptime-agent.bat` doppelklicken (fragt selbst nach Administratorrechten). Die Datei kopiert den Agenten nach `C:\BlackoutBanov\server-agent`, öffnet TCP 8089 in der Windows-Firewall, richtet den Autostart ein, startet den Agenten und zeigt zur Kontrolle seine Antwort an. Entfernen: `uninstall-uptime-agent.bat`. Die Einzelschritte darunter sind nur nötig, wenn du es von Hand machen willst.

**Schritt für Schritt (Server läuft über CFTools Architect, Windows):**

1. Per Remote Desktop auf dem Rechner anmelden, auf dem der **Architect Agent** und der DayZ-Server laufen.
2. Den Ordner `server-agent` dorthin kopieren, z. B. nach `C:\BlackoutBanov\server-agent`.
3. Prozessnamen prüfen: Task-Manager → Reiter *Details* → es muss `DayZServer_x64.exe` laufen. Heißt er anders, den Namen in `start-uptime-agent.bat` bei `-ProcessName` anpassen (ohne `.exe`).
4. Windows-Firewall, eingehend, TCP 8089 freigeben (Eingabeaufforderung **als Administrator**):
   `netsh advfirewall firewall add rule name="Blackout Banov Uptime" dir=in action=allow protocol=TCP localport=8089`
   Hat dein Hoster zusätzlich eine Firewall im Kundenpanel, dort ebenfalls TCP 8089 freigeben. (Der Architect Agent nutzt 8090, das stört sich nicht.)
5. `start-uptime-agent.bat` per Rechtsklick → **Als Administrator ausführen**. Im Fenster erscheint „Uptime-Agent läuft auf Port 8089“.
6. Testen: Im Browser auf dem Server `http://localhost:8089` öffnen, dort steht JSON mit `uptimeSeconds`. Danach vom eigenen PC `http://<Server-IP>:8089` – klappt das, ist die Firewall richtig.
7. Dauerhaft einrichten, damit der Agent nach einem Neustart des Servers wieder läuft (Eingabeaufforderung **als Administrator**, Pfad anpassen):
   `schtasks /Create /TN "Blackout Banov Uptime" /SC ONSTART /RU SYSTEM /RL HIGHEST /TR "powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\BlackoutBanov\server-agent\uptime-agent.ps1"`
   Danach kann das offene Agent-Fenster geschlossen werden; die Aufgabe startet beim nächsten Systemstart (oder sofort mit `schtasks /Run /TN "Blackout Banov Uptime"`).
8. Launcher starten: Die Kachel **Server-Uptime** zeigt „live vom Server gemeldet“. `statusPort` steht bereits auf 8089 in `server.config.json`.
9. Optional: Die automatischen Neustart-Zeiten, die du in Architect eingestellt hast, in `restartTimes` eintragen, dann zeigt der Launcher auch den Restart-Countdown.

**Läuft der Server unter Linux:** statt der `.ps1` den `uptime-agent.py` nutzen: `python3 uptime-agent.py --port 8089 --process DayZServer` (Port per `ufw allow 8089/tcp` freigeben). Autostart per systemd-Dienst oder `@reboot`-Cronjob.

Der Launcher nimmt in dieser Reihenfolge:
1. **Agent** bzw. `statusUrl` (echte Server-Uptime, `statusPort` baut die URL `http://<ip>:<port>/` selbst),
2. sonst die Zeit seit dem letzten geplanten Restart laut `restartTimes`,
3. sonst zeigt die Kachel „–“ (kein erfundener Wert).

Eigene Quelle statt Agent: `statusUrl` kann auf beliebiges JSON zeigen: `{"uptimeSeconds": 12345}` oder `{"startedAt": "2026-10-30T04:00:00Z"}`.

### Mod-Liste automatisch vom Server

Der Agent liest aus dem laufenden Server-Prozess den Startparameter `-mod=…` (nur die Mods, die auch die Spieler brauchen; `-serverMod=` wird ignoriert) und holt sich zu jedem Mod-Ordner die Workshop-ID und den Namen aus der `meta.cpp`. Der Launcher übernimmt die Liste in der richtigen Ladereihenfolge: Mods-Reiter mit Installationsstatus, Hinweis „Fehlt/Lädt …“, Button „In Steam öffnen“ und der `-mod=`-Parameter beim Spielstart.

- `modsFromServer` (Standard `true`): Die Liste vom Server hat Vorrang vor `mods` in `server.config.json`. Mit `false` gilt nur die eigene Liste.
- Ist der Agent gerade nicht erreichbar, nimmt der Launcher die zuletzt gelesene Liste (Zwischenspeicher), Beitritt und Start funktionieren also weiter.
- Mod-Ordner ohne Workshop-ID in der `meta.cpp` (selbst gebaute Mods) kann der Agent nicht als Download melden. Sie stehen unter `modsUnknown` in der Agent-Antwort `http://<Server-IP>:8089/`. Der Launcher nennt sie im Mods-Reiter namentlich, die Spieler müssen sie manuell installieren.
- **Neuer Mod auf dem Server:** Die Liste kommt aus dem laufenden Server-Prozess. Ein neu installierter Mod taucht deshalb erst **nach dem Neustart des Servers** mit dem neuen `-mod=` auf. Der Launcher zeigt dann bei jedem Spieler oben die Hinweisleiste „Neuer Mod auf dem Server“ mit **Mod herunterladen**, im Mods-Reiter ist der Mod als „Neu auf dem Server“ markiert. **Mod-Liste neu lesen** im Mods-Reiter (und das Öffnen des Reiters) holt den aktuellen Stand sofort.
- Ist die angezeigte Liste nicht live, sagt der Launcher warum (Server offline, Agent nicht erreichbar, Liste nicht lesbar) und seit wann die Liste gilt („Zuletzt vom Server gelesen“).
- Zeigt CFTools eine Warnung, dass das A2S-Rules-Fenster zu klein ist (Mod-Liste im Server-Browser unvollständig), kann laut CFTools der Eintrag `steamProtocolMaxDataSize = 2048` in der Server-Konfiguration helfen. Das betrifft nur die Anzeige dort, nicht den Launcher.
- Kontrolle: Im Browser `http://<Server-IP>:8089/` öffnen. Dort steht unter `mods` die Liste mit den Workshop-IDs.
- Nach einem Update des Agenten (neue Dateien aus `server-agent`): `install-uptime-agent.bat` erneut als Administrator starten. Es beendet den alten Agenten selbst.

### Fehlende Mods für Spieler (automatischer Download)

Klickt ein Spieler auf **SPIELEN** und es fehlen Mods, lädt der Launcher sie automatisch:

1. Der Launcher abonniert die fehlenden Workshop-Mods über den **laufenden Steam-Client** des Spielers (Steam-Schnittstelle `ISteamUGC`, gleiche Wirkung wie „Abonnieren“ im Workshop). Es werden **keine Zugangsdaten** abgefragt.
2. Steam lädt die Mods herunter. Der Launcher zeigt den Fortschritt am Button und im Mods-Reiter („Wartet …“ → „Lädt 45 %“ → „Installiert“). **ABBRECHEN** stoppt das jederzeit.
3. Sind alle Mods da, startet DayZ automatisch.

Voraussetzungen: Steam läuft und ist angemeldet, der Spieler besitzt DayZ. Ist Steam nicht erreichbar, meldet der Launcher das und der Spieler kann die Mods per **„In Steam öffnen“** (Workshop-Seite in der Steam-App, dort „Abonnieren“) holen. Abschalten lässt sich der Automatismus in den Einstellungen („Fehlende Mods beim Start automatisch über Steam laden“). Hinweis: Während des Downloads zeigt Steam den Spieler kurz als „DayZ spielt“ an. Das ist technisch bedingt.

**Zusätzlich (optional) – Workshop-Sammlung:** In Steam eine öffentliche Workshop-Sammlung mit allen Server-Mods anlegen (Workshop → „Sammlungen“) und die URL in `server.config.json` eintragen:

```json
"modCollectionUrl": "https://steamcommunity.com/sharedfiles/filedetails/?id=1234567890"
```

Dann erscheint im Mods-Reiter **„Alle Mods abonnieren“** (öffnet die Sammlung in Steam, dort „Alle abonnieren“) und im „Mods fehlen“-Dialog **„Alle Mods in Steam holen“**.


### Server-Agent absichern (seit 1.14.0)

- **Zugriffsschlüssel:** Der Launcher sendet in jeder Abfrage den Header `X-BB-Key`. Der Schlüssel steht in `server.config.json` (`statusKey`) und beim Agenten in `agent.key` (liegt im Ordner `server-agent`, der Installer kopiert ihn nach `C:\BlackoutBanov\server-agent` und beschränkt den Zugriff auf System/Administratoren). Anfragen ohne passenden Schlüssel bekommen `401`.
- **Anfrage-Limit:** höchstens 60 Anfragen pro Minute und IP (`-RateLimit`), danach `429`. Der Launcher fragt nur alle 15 Sekunden.
- **Nur lesen:** erlaubt sind nur `GET`/`HEAD` auf `/`. Anfragen vom Server-Rechner selbst (`http://localhost:8089/`) brauchen keinen Schlüssel, damit die Diagnose funktioniert.
- **Keine Serverpfade:** Mods ohne Workshop-ID (`modsUnknown`) werden nur mit Ordnernamen gemeldet.
- **Ehrlich gesagt:** Der Schlüssel liegt im Launcher und ist damit kein Geheimnis gegenüber jemandem, der den Launcher zerlegt. Er hält zufällige Scanner und Browser-Besucher fern; zusammen mit dem Limit verhindert das Missbrauch als Dauerfeuer-Ziel. Der Agent liefert ohnehin nur Uptime, Mod-Liste und Spielernamen.
- **Reihenfolge beim Einführen:** Erst Launcher 1.14.0 veröffentlichen und von den Spielern aktualisieren lassen, **danach** `install-uptime-agent.bat` als Administrator ausführen. Launcher ab 1.14.0 senden den Schlüssel; ältere Versionen bekämen vom neuen Agenten `401` und zeigen dann keine echte Uptime, Mod-Liste und Spielernamen (der normale Server-Status bleibt).
- **Schlüssel wechseln:** neue Zeichenfolge in `server-agent\agent.key` und `statusKey` in `server.config.json` eintragen, neuen Launcher veröffentlichen, Agent-Installer erneut ausführen.

### Mod-Updates

Der Launcher erkennt veraltete Mods an Steams Buchführung (`steamapps\workshop\appworkshop_221100.acf`) und fragt zusätzlich die öffentliche Steam-Schnittstelle nach dem aktuellen Stand (alle 10 Minuten). Im Mods-Reiter steht dann „Update verfügbar“. Beim Klick auf SPIELEN lädt der Launcher fehlende **und** veraltete Mods über Steam, wartet das Ende ab und startet DayZ. Klappt das nicht, darf der Spieler trotzdem starten.

### Diagnose

Einstellungen → „Hilfe bei Problemen“: **Diagnose kopieren** oder **Als Datei auf dem Desktop speichern**. Der Bericht enthält Launcher-Version, DayZ-Pfad (Benutzername entfernt), Mod-Status, Server-/Agent-Erreichbarkeit, Einstellungen und die letzten Ereignisse. Keine Passwörter, kein Schlüssel, kein Spielername.

### Willkommens-Assistent (seit 1.15.0)

Beim ersten Start (oder wenn Spielername oder DayZ-Ordner fehlen) führt ein Assistent durch fünf Schritte: Willkommen, DayZ-Ordner, Spielername, Systemcheck (läuft Steam? Server erreichbar? Mods?) und Abschluss mit Discord-Link. „Später“ überspringt ihn; in den Einstellungen gibt es „Einrichtung erneut starten“.

### Sprache (Deutsch/Englisch)

Die Oberfläche gibt es auf Deutsch und Englisch. Standard ist „Automatisch“ (deutsches Windows → Deutsch, sonst Englisch); in den Einstellungen unter „Sprache“ lässt es sich festlegen. Die Diagnose bleibt bewusst Deutsch (für den Support).

### Mods prüfen und reparieren

Der Launcher prüft installierte Mods **automatisch im Hintergrund**, ob sie vollständig aussehen (Ordner nicht leer, `.pbo`-Dateien vorhanden und nicht 0 Byte). Beschädigte Mods werden rot als „Beschädigt“ markiert. Pro Mod gibt es **„Reparieren“**, oben im Reiter **„Mods reparieren (n)“** für alle beschädigten. Die manuelle Prüfung über **„Mods prüfen“** gibt es weiterhin. Beim Reparieren wird der Mod neu geladen: Der Launcher löscht den Mod-Ordner im Workshop-Verzeichnis, bestellt den Mod bei Steam ab und neu, und wartet, bis Steam die Dateien wieder angelegt hat (Fortschritt wie beim normalen Download). Sind alle Mods in Ordnung, lassen sich auf Wunsch trotzdem alle neu laden. Steam muss laufen.

### Discord-Status einrichten (Rich Presence)

Im Discord-Profil des Spielers steht dann „Spielt auf Blackout Banov – 23/60 Spieler online“ (im Launcher: „Im Launcher“) mit einem Button zum Discord-Server. Einmalige Einrichtung durch den Server-Betreiber:

1. Auf https://discord.com/developers/applications → **New Application**. Der Name erscheint im Profil als „Spielt …“ (z. B. „Blackout Banov“).
2. Die **Application ID** (Allgemeine Informationen) kopieren und in `server.config.json` bei `discordClientId` eintragen.
3. Unter **Rich Presence → Art Assets** ein quadratisches Logo (mind. 512 × 512) hochladen und den Namen `logo` vergeben (oder einen anderen Namen und diesen bei `discordLargeImage` eintragen).
4. Neuen Launcher veröffentlichen. Spieler können den Status in den Einstellungen abschalten („Discord-Status anzeigen“). Ohne `discordClientId` ist die Funktion aus.

Technisch spricht der Launcher direkt mit dem laufenden Discord-Programm; es werden keine Zugangsdaten gebraucht, und ohne Discord passiert nichts.

### Diagnose (erweitert in 1.15.0)

Der Bericht enthält zusätzlich Computerdaten (System, Prozessor, Arbeitsspeicher, Grafik, freier Platz), den Steam-Status, den DayZ-Build und aus `%LOCALAPPDATA%\DayZ` die neuesten Protokolldateien mit den auffälligsten Zeilen (Fehler, Abstürze, BattlEye). IP-Adressen (außer der des Servers), Steam-IDs, GUIDs, der Windows-Benutzername und der Spielername werden dabei geschwärzt.

### Karte (seit 1.16.0)

Der Reiter **Karte** zeigt ein Kartenbild zum Zoomen (Mausrad, Buttons), Verschieben (ziehen) und Suchen, dazu Marker nach Kategorien (Filter-Chips). Ein Klick auf die Karte kopiert die Spielkoordinaten (`X / Z`), ein Klick auf einen Marker zeigt Name, Notiz und Koordinaten. Das Kartenbild und die Marker liefert der Server-Betreiber, sie werden **nicht** mit dem Launcher ausgeliefert, sondern von einer Adresse geladen und lokal zwischengespeichert. So lässt sich die Karte ändern, ohne einen neuen Launcher zu veröffentlichen.

In `server.config.json`:

| Feld | Bedeutung |
|---|---|
| `mapImageUrl` | `grid` = eigene Rasterkarte (Standard, kein fremdes Bildmaterial, 1 Kästchen = 1 km, wird im Launcher gezeichnet) **oder** https-Adresse des Kartenbildes (PNG, JPG oder WebP, höchstens 40 MB). Das Bild muss die **ganze** Karte zeigen, quadratisch und ohne Rand (z. B. ein Export von iZurvive oder ein Kartenbild des Mod-Autors). |
| `mapMarkersUrl` | https-Adresse einer JSON-Liste der Marker (Format siehe `docs/map-markers.example.json`), optional |
| `mapSize` | Kantenlänge der Karte in Metern (Chernarus 15360; bei Banov den richtigen Wert eintragen) |
| `mapName` | Anzeigename, optional |

Marker: `{ "name": "Händler Nord", "category": "Händler", "x": 7500, "z": 8300, "note": "…" }`. `x` ist Ost-West, `z` Süd-Nord in Metern (ab links unten). Die Koordinaten findet man, indem man in der Karte klickt (wird kopiert) oder in DayZ/Expansion-Dateien nachschaut. Einfachster Weg für Bild und Liste: im GitHub-Repository einen Ordner anlegen und die „Raw“-Adressen eintragen. Ohne `mapImageUrl` zeigt der Reiter „Für diesen Server ist noch keine Karte hinterlegt“.

### Problem melden mit einem Klick (seit 1.16.0)

Einstellungen → „Problem melden“ schickt Beschreibung und Diagnose-Bericht (ohne Passwörter, Spielernamen und Schlüssel) per Discord-Webhook in einen Support-Kanal. Einrichtung:

1. In Discord einen **privaten** Kanal anlegen (z. B. `#launcher-support`, nur für Admins sichtbar).
2. Kanal-Einstellungen → Integrationen → Webhooks → **Neuer Webhook** → URL kopieren.
3. Die URL in `server.config.json` bei `supportWebhookUrl` eintragen und einen neuen Launcher veröffentlichen.

Ohne URL ist der Button unsichtbar. Hinweis: Die Webhook-URL steckt im Launcher und ist damit für jeden einsehbar, der ihn zerlegt. Dagegen helfen eine Sperre von 3 Minuten zwischen zwei Meldungen im Launcher, `allowed_mentions` (niemand wird angepingt) und ein privater Kanal. Bei Missbrauch den Webhook löschen und einen neuen anlegen (neue Launcher-Version nötig).

### Leistungs-Voreinstellungen und Verbindungstest (seit 1.16.0)

- **Leistungs-Voreinstellung** (Einstellungen → Startparameter): Standard, Schneller Start (`-world=empty`, `-nosplash`), Wenig Arbeitsspeicher (zusätzlich `-maxMem` auf ca. 70 % des RAM) und Alle Prozessorkerne nutzen (`-cpuCount` = Threads). Der Launcher empfiehlt eine passend zum PC. Grafikoptionen wie Texturen oder Sichtweite stellt man im Spiel ein; der Launcher setzt nur Startparameter.
- **Verbindungstest** (Einstellungen → Hilfe): 10 Abfragen an den Query-Port, dazu ein Internet-Check (1.1.1.1 und steamcommunity.com). Ergebnis: Antwortzeit, Verlust, Schwankung und ein Hinweis, ob das Problem beim Spieler oder beim Server liegt. Das letzte Ergebnis steht auch in der Diagnose.

### Status: Online, Restart, Startet, Down

Der Launcher zeigt dauerhaft **ONLINE**, auch wenn einzelne Abfragen verloren gehen (UDP ist unzuverlässig): Jede Abfrage wird bis zu 3-mal versucht, und kurze Aussetzer (bis ca. 3 Abfragen in Folge) führen nicht zu „offline“, sondern zeigen die zuletzt bekannten Werte. Erst ein echter Ausfall ändert den Status:

| Status | Bedeutung |
|---|---|
| **ONLINE** (grün) | Server antwortet |
| **RESTART** (orange, pulsierend) | Neustart läuft. Erkannt über `restartTimes` (±`restartWindowMinutes`) oder – ohne Plan – in den ersten Minuten nach einem Ausfall |
| **SERVER STARTET** (orange) | Der Server-Prozess läuft wieder (laut Uptime-Agent), antwortet aber noch nicht, die Map lädt |
| **DOWN** (rot) | Server nicht erreichbar: Prozess weg außerhalb des Restart-Plans, Absturz oder Ausfall länger als `restartWindowMinutes` |
| **KEINE ABFRAGE** | Prozess läuft, antwortet aber nie auf Abfragen (Query-Port prüfen) |

Hinter dem Status steht, wie lange der Ausfall schon dauert. Am genauesten arbeitet die Erkennung mit dem **Uptime-Agenten** (er meldet, ob der Prozess läuft) und eingetragenen `restartTimes`.

## Einstellungen im Launcher

| Bereich | Option |
|---|---|
| Spiel | DayZ-Ordner (automatisch/Durchsuchen), Spielername |
| Startparameter | Schnellerer Menüstart (`-world=empty`), Fenstermodus (`-window`), Intro überspringen (`-nosplash`), CPU-Kerne (`-cpuCount`), max. RAM (`-maxMem`), eigene Parameter |
| Launcher | Nach Spielstart minimieren / schließen / offen lassen, Abfrageintervall (5–120 s), mit Windows starten |

## Hinweise

- Einstellungen der Spieler (DayZ-Ordner, Name, Startparameter) liegen unter `%APPDATA%\Blackout Banov Launcher\settings.json`.
- Mods werden unter `<Steam-Bibliothek>\steamapps\workshop\content\221100\<ID>` erwartet; installiert werden sie weiterhin über Steam (Abonnieren im Workshop).
