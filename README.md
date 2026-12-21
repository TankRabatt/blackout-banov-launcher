<div align="center">

<img src="docs/logo.png" alt="Blackout Banov Logo" width="140">

# Blackout Banov Launcher

**Der eigene DayZ-Launcher für den Server „Blackout Banov“**
Live-Status, Mods automatisch über Steam, Karte, Restart-Countdown und Start mit einem Klick.

[![Neueste Version](https://img.shields.io/github/v/release/TankRabatt/blackout-banov-launcher?label=Version&color=ff2e2e)](https://github.com/TankRabatt/blackout-banov-launcher/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/TankRabatt/blackout-banov-launcher/total?color=ff2e2e)](https://github.com/TankRabatt/blackout-banov-launcher/releases)
![Plattform](https://img.shields.io/badge/Windows-10%20%2F%2011-blue)
![Sprachen](https://img.shields.io/badge/Sprachen-Deutsch%20%7C%20English-green)

[**⬇ Download**](https://github.com/TankRabatt/blackout-banov-launcher/releases/latest) ·
[Funktionen](#funktionen) ·
[Installation](#installation-für-spieler) ·
[Fehlerbehebung](#fehlerbehebung)

![Übersicht](docs/screenshots/uebersicht.png)

<sub>Screenshots mit Beispieldaten (Stand Version 1.17).</sub>

</div>

> [!NOTE]
> **Der Launcher ist noch im Aufbau.** Funktionen, Oberfläche und Einstellungen können sich deshalb jederzeit ändern. Diese Beschreibung kann dem Stand der aktuellen Version daher etwas hinterherhinken.

---

## Inhaltsverzeichnis

1. [Überblick](#überblick)
2. [Screenshots](#screenshots)
3. [Funktionen](#funktionen)
4. [Installation (für Spieler)](#installation-für-spieler)
5. [So benutzt du den Launcher](#so-benutzt-du-den-launcher)
6. [Datenschutz und Sicherheit](#datenschutz-und-sicherheit)
7. [Fehlerbehebung](#fehlerbehebung)
8. [Bekannte Einschränkungen](#bekannte-einschränkungen)
9. [Hinweise](#hinweise)

---

## Überblick

Der **Blackout Banov Launcher** ist ein Windows-Programm für Spieler eines modded DayZ-PvP-Servers (Map **Banov**). Er zeigt auf einen Blick, ob der Server läuft, wie viele Spieler online sind und wann der nächste Restart kommt. Er sorgt dafür, dass alle nötigen Workshop-Mods installiert und aktuell sind, und startet DayZ mit den richtigen Parametern direkt auf den Server.

Der Launcher ist als normales Programm mit Installer und Deinstallation gebaut. Er aktualisiert sich selbst, sobald hier bei GitHub eine neue Version veröffentlicht wird. Das Design nutzt die Farben des Blackout-Banov-Logos: Schwarz, Grau und Rot.

**Für wen ist was?**

| Du bist … | Dann lies … |
|---|---|
| **Spieler** | [Installation](#installation-für-spieler) und [So benutzt du den Launcher](#so-benutzt-du-den-launcher) |

---

## Screenshots

| Übersicht | Spieler |
|---|---|
| ![Übersicht](docs/screenshots/uebersicht.png) | ![Spieler](docs/screenshots/spieler.png) |

| Mods | Karte |
|---|---|
| ![Mods](docs/screenshots/mods.png) | ![Karte](docs/screenshots/karte.png) |

| Neuigkeiten | Einstellungen |
|---|---|
| ![Neuigkeiten](docs/screenshots/neuigkeiten.png) | ![Einstellungen](docs/screenshots/einstellungen.png) |

Im Mods-Reiter oben ist die Hinweisleiste für einen neuen Server-Mod zu sehen, darunter ein beschädigter Mod mit **Reparieren**, ein Mod mit Update und ein neuer Mod mit **Herunterladen**.

---

## Funktionen

### Server-Status in Echtzeit
- **Online/Offline/Restart** mit Spielerzahl, Slot-Balken, Ping, Map, DayZ-Version und BattlEye-/Perspektive-Hinweis. Ein laufender Restart wird als „Restart“ angezeigt und nicht als Ausfall.
- **Server-Uptime** live vom Server (über einen optionalen Agenten auf dem Server). Ohne Agent rechnet der Launcher die Zeit seit dem letzten geplanten Restart.
- **Restart-Countdown** nach festem Restart-Plan, z. B. 00:00, 06:00, 12:00 und 18:00 Uhr. Ist ein Restart durch, springt die Anzeige sofort auf die nächste Zeit.
- **Spielerliste** mit Suche und „online seit“. Die Namen kommen über den Agenten (BattlEye-RCon).
- **Spielerverlauf** als Diagramm seit dem Start des Launchers.
- **Spieler-Spitze:** höchster gesehener Wert, wird **dauerhaft gespeichert** (bleibt nach dem Schließen und nach Updates erhalten). Mit der Maus über der Zahl siehst du, wann der Rekord erreicht wurde.

### Mods
- **Automatischer Download beim Klick auf SPIELEN:** Fehlende Mods werden über den laufenden Steam-Client abonniert und heruntergeladen. Der Fortschritt steht am Button und im Mods-Reiter. Danach startet DayZ von selbst. Es werden **keine Steam-Zugangsdaten** abgefragt.
- **Mod-Liste vom Server:** Der Agent liest die `-mod=`-Liste des laufenden Servers aus, die Reihenfolge stimmt automatisch.
- **Neue Server-Mods sofort sichtbar:** Kommt auf dem Server ein Mod dazu, erscheint oben im Launcher eine Hinweisleiste („Neuer Mod auf dem Server“) mit **Mod herunterladen**. Der Mod ist im Mods-Reiter markiert („Neu auf dem Server“) und hat einen eigenen Button **Herunterladen**. Im Reiter gibt es außerdem **Fehlende Mods herunterladen** für alle auf einmal.
- **Update-Erkennung:** Mods mit neuer Version sind als „Update verfügbar“ markiert. Pro Mod gibt es **Aktualisieren**, oben **Updates herunterladen (n)** für alle.
- **Beschädigte Mods erkennen und reparieren:** Der Launcher prüft installierte Mods im Hintergrund. Unvollständige oder beschädigte Mods werden rot als „Beschädigt“ markiert. Mit **Reparieren** (pro Mod) oder **Mods reparieren** (alle) werden sie über Steam neu geladen.
- **Mod-Liste neu lesen:** Der Knopf holt die aktuelle Liste sofort vom Server. Das passiert auch automatisch beim Öffnen des Mods-Reiters. Ist die Liste nicht live (Server offline, Agent nicht erreichbar), nennt der Launcher den Grund und den Zeitpunkt der letzten Abfrage.
- **Mods ohne Workshop-ID** (selbst gebaute Mods), die der Server lädt, werden im Mods-Reiter namentlich genannt. Der Launcher kann sie nicht herunterladen, Spieler müssen sie von Hand installieren.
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
| **Mods** | Alle Server-Mods mit Status (Installiert, Fehlt, Lädt, Update verfügbar, Beschädigt, Neu auf dem Server) und den Buttons zum Herunterladen, Aktualisieren, Reparieren, „Mod-Liste neu lesen“ und Prüfen |
| **Karte** | Rasterkarte mit Zoom, Suche und Markern |
| **Neuigkeiten** | Änderungsliste des Launchers (nach einem Update erscheint einmalig ein Hinweis „Neu in Version …“) |
| **Einstellungen** | DayZ-Ordner, Name, Startparameter, Sprache, Discord-Status, Hilfe bei Problemen |

**Ablauf beim Klick auf SPIELEN**

1. Der Launcher prüft, ob DayZ gefunden wurde und der Server erreichbar ist.
2. Fehlende oder veraltete Mods werden über Steam geladen. **ABBRECHEN** stoppt das jederzeit.
3. DayZ startet mit allen Parametern und verbindet sich direkt mit dem Server.

Ist Steam nicht erreichbar, sagt der Launcher das und du kannst die Mods über **In Steam öffnen** manuell abonnieren. Du kannst Mods auch schon vorher laden: über die Hinweisleiste bei einem neuen Server-Mod oder im Mods-Reiter über **Fehlende Mods herunterladen**.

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

---

## Fehlerbehebung

**Der Status zeigt „Server antwortet nicht“, obwohl er läuft.**
Prüfe, ob der `queryPort` stimmt und in der Firewall für **UDP** offen ist. Der Query-Port steht in den Startparametern des Servers (`steamQueryPort`). Unter Einstellungen → Hilfe bei Problemen hilft der **Verbindungstest**.

**„Server-Uptime“ zeigt nur „–“ oder „Uptime-Agent auf dem Server nötig“.**
Der Agent läuft nicht, TCP 8089 ist gesperrt oder der Schlüssel passt nicht. Auf dem Server `diagnose-agent.bat` ausführen. Vom eigenen PC kann `http://<Server-IP>:8089/` getestet werden. Ohne den richtigen Schlüssel kommt dort `401`, das ist gewollt.

**Mods werden nicht heruntergeladen.**
Steam muss laufen und angemeldet sein, und DayZ muss in der Bibliothek stehen. Sonst bleibt der Weg über **In Steam öffnen**. Der Download selbst läuft in Steam, bei großen Mods kann er dauern. Mit **Mods prüfen** und **Reparieren** lassen sich beschädigte Mods neu laden.

**Der Launcher zeigt weniger Mods als zum Beispiel CFTools.**
Der Launcher liest die Liste vom Server-Prozess. Steht im Mods-Reiter „Zuletzt vom Server gelesen“, ist das die zwischengespeicherte Liste, die Gründe nennt der Launcher dort. Meist fehlt der **Neustart des Servers** nach dem Hinzufügen des Mods, oder der Mod hat **keine Workshop-ID** (dann steht er in der Liste der Mods ohne Workshop-ID). **Mod-Liste neu lesen** holt den aktuellen Stand sofort. Zeigt CFTools zusätzlich eine Warnung zur A2S-Rules-Größe, kann laut CFTools der Eintrag `steamProtocolMaxDataSize = 2048` in der Server-Konfiguration helfen. Das betrifft die Mod-Liste im Server-Browser und in CFTools, nicht den Launcher.

**DayZ wurde nicht gefunden.**
Unter Einstellungen den DayZ-Ordner (der Ordner mit `DayZ_BE.exe`) über **Durchsuchen** wählen.

**Der Discord-Status erscheint nicht.**
Discord muss laufen. Beim Server-Betreiber muss `discordClientId` gesetzt und das Logo `logo` hochgeladen sein. In den Einstellungen darf „Discord-Status anzeigen“ nicht abgeschaltet sein.

**Windows blockiert den Installer.**
Siehe [SmartScreen](#installation-für-spieler). Auf **Weitere Informationen** und **Trotzdem ausführen** klicken.

**Nichts hilft.**
Einstellungen → Hilfe bei Problemen → **Diagnose kopieren** oder **Problem melden**, und den Bericht an den Server-Betreiber geben.

---

## Bekannte Einschränkungen

- **Nur Windows.** Linux und macOS werden nicht unterstützt.
- **Steam und DayZ sind Pflicht.** Der Mod-Download läuft über den laufenden Steam-Client. Während des Downloads zeigt Steam den Spieler kurz als „DayZ spielt“ an.
- **Spielernamen** gibt es nur mit dem Uptime-Agenten. Die normale Server-Abfrage liefert bei DayZ meist nur namenlose Einträge.
- Die **Spieler-Spitze** zählt nur, was dieser Launcher selbst gesehen hat. Sie ist je Spieler-PC verschieden und nicht der echte Rekord des Servers.
- Die **Karte** ist eine Rasterkarte ohne Geländedarstellung. Ein eigenes Kartenbild lässt sich einbinden (`mapImageUrl`), das Urheberrecht daran liegt beim Betreiber.
- Der Installer ist **nicht signiert**, Windows zeigt deshalb beim ersten Start eine Warnung.

---

## Versionsverlauf (Auszug)

Die vollständige Liste steht im Reiter **Neuigkeiten** des Launchers und bei den [Releases](https://github.com/TankRabatt/blackout-banov-launcher/releases).

| Version | Datum | Neu |
|---|---|---|
| **1.17.2** | 27.11.2026 | Neues Design in den Farben des Logos, Logo in Fenster, Installer und Programm-Symbol |
| **1.17.1** | 08.11.2026 | „Mod-Liste neu lesen“, Grund und Zeitpunkt bei nicht aktueller Liste, Mods ohne Workshop-ID werden genannt |
| **1.17.0** | 07.11.2026 | Neue Server-Mods mit Hinweisleiste und Download, „Fehlende Mods herunterladen“, automatische Erkennung beschädigter Mods mit „Mods reparieren“ |
| **1.16.4** | 06.11.2026 | Spieler-Spitze bleibt nach Schließen und Updates erhalten |
| **1.16.3** | 06.11.2026 | Restart-Plan (00:00, 06:00, 12:00, 18:00) mit Countdown zum nächsten Restart |
| **1.16.1** | 01.11.2026 | Eigene Rasterkarte, deutlichere Update-Markierung bei Mods |
| **1.16.0** | 01.11.2026 | Reiter „Karte“, „Problem melden“, Leistungs-Voreinstellungen, Verbindungstest |
| **1.15.0** | 01.11.2026 | Willkommens-Assistent, Englisch, „Mods prüfen“, Discord-Status |

---

## Hinweise

- Dies ist ein **inoffizielles Fan-Projekt** für einen privaten Server. Es steht in keiner Verbindung zu Bohemia Interactive. „DayZ“ ist eine Marke von Bohemia Interactive.
- Steam und Discord sind Marken ihrer jeweiligen Inhaber.
- In diesem Repository ist keine Lizenzdatei hinterlegt. Ohne Lizenz gilt grundsätzlich das Urheberrecht des Autors.

---

<div align="center">

**Blackout Banov** · Fragen und Probleme gern über den Discord-Server oder als [Issue](https://github.com/TankRabatt/blackout-banov-launcher/issues)

</div>
