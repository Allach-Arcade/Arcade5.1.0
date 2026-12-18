# 🕹️ Allach Arcade 5.1.0 – Spielhalle für phpBB 3.3.x

Eine moderne, eigenständige Spielhallen-Erweiterung (Extension) für **phpBB 3.3.x** mit Unterstützung für **HTML5-** und **Flash-Klassiker (via Ruffle)**, automatischem ZIP-Uploader, Highscore-System, Turnier-Arena, Monatsliga, Mehrfach-Sortierung und Foren-Integration.

---

## ✨ Hauptfunktionen

### 🎮 Spielbetrieb & Technik
* **HTML5 & Flash (Ruffle):** Spielt moderne HTML5-Spiele sowie klassische `.swf`-Spiele (v2, v32, IBP, AS2/AS3) direkt im Browser ohne veraltetes Flash-Plugin.
* **Retro-Arcade-Kabinett:** Spielansicht im stilvollen Holz-Arcade-Automaten mit LED-Marquee, Münz-Sound beim Start, Vollbild-Modus und automatischer Skalierung für unterschiedliche Bildschirmgrößen.
* **Umfassende Highscore-Unterstützung:** Automatische Punkte-Erfassung für HTML5-Spiele (`postMessage`), klassische Flash-Interfaces (`newscore.php`, `index.php`, `submit.php`) sowie v32-`gamedata`-Strukturen.
* **Spieler-Features:** Favoriten-System (❤️), Live-Suche, Kategorie- & Typ-Filter (Flash, HTML5, Favoriten, Ohne Rekord), Zufallsspiel-Button und Sortierung nach Beliebtheit.

### 🏆 Wettbewerb & Community
* **Ewige Hall of Fame & Monatsliga:** Automatische Ranglisten nach gewonnenen Pokalen sowie monatlichen Aktivitäts- und Rekordpunkten.
* **Spiel des Tages / der Woche:** Hervorhebung wechselnder Spiele mit Bonus-Punkten.
* **Turnier-Arena & Punkte-System:** Optionaler Spieleinsatz, Spielbelohnungen und Rekord-Boni.
* **Foren-Integration:** Pokal-Anzeige für Rekordhalter direkt in der Themenansicht neben Beiträgen sowie „Wer spielt gerade?“-Anzeige.

### 🛠️ Verwaltung im Administrations-Bereich (ACP)
* **Komfortabler ZIP-Uploader:** Entpackt Spielarchive automatisch, erkennt Hauptspiel (`.swf` / `index.html`), Vorschaubild, Abmessungen und Spieltitel, verhindert Duplikate und richtet die v32-Score-Bridge automatisch ein.
* **Kategorien- & Spiele-Verwaltung:** Spiele bearbeiten, per Checkbox-Mehrfachauswahl gemeinsam in Kategorien verschieben, Highscores gezielt zurücksetzen, bestehende Spiele per 1-Klick auf die v32-Score-Bridge aktualisieren oder Spiele inklusive Server-Ordner direkt über das ACP löschen.
* **Wartungsmodus:** Spielhalle jederzeit über die allgemeinen ACP-Einstellungen aktivieren oder vorübergehend deaktivieren.

---

## 📦 Installation

1. Kopiere den Ordner `allach/arcade` in das Verzeichnis `/ext/` deiner phpBB-Installation:
   ```text
   /ext/allach/arcade/
   ```
2. Stelle sicher, dass der Ordner `/ext/allach/arcade/games/` Schreibrechte (`0775`) besitzt, damit ZIP-Uploads im ACP entpackt werden können.
3. Öffne im **Administrations-Bereich (ACP)** den Reiter **Anpassen -> Erweiterungen verwalten**.
4. Aktiviere **Allach Arcade 5.1.0**.
5. Konfiguriere die Spielhalle unter **Erweiterungen -> Allach Arcade -> Einstellungen** und lade unter **Spiele verwalten** deine ersten Spiele-ZIPs hoch.

---

## 📁 Verzeichnisstruktur

```text
ext/allach/arcade/
├── acp/            # ACP-Module & Info-Dateien
├── adm/style/      # ACP-Templates (Einstellungen, Spiele, Kategorien)
├── config/         # Services & Routing (/arcade, /arcade/gamedata)
├── controller/     # Haupt-Controller für Spielhalle, Spielstart & Highscores
├── event/          # phpBB Event-Listener (Navigation, Pokale, Score-Bridge)
├── games/          # Entpackte Spiele-Pakete (nicht im Repository enthalten)
├── language/de/    # Deutsche Sprachdateien
├── migrations/     # Datenbank-Tabellen & ACP-Module
└── styles/all/     # Frontend-Templates & Event-Snippets
```

---

## 📋 Systemvoraussetzungen

* **phpBB:** 3.3.0 oder neuer (getestet unter phpBB 3.3.20)
* **PHP:** 7.4 – 8.3 (inkl. `ZipArchive`-Erweiterung)

---

## 📄 Lizenz & Autor

Entwickelt von **Allach** (Nova-Villa) &copy; 2026.
