# Allach Arcade System (allach/arcade v5.1.0)

Eine maßgeschneiderte **phpBB 3.3 Spielhallen-Extension** im **80er/90er Neon-Cyberpunk-Look** für klassische **Flash-Spiele (.swf via Ruffle)** sowie moderne **HTML5-Spiele** — entwickelt für [nova-villa.de](https://nova-villa.de).

## Verzeichnisstruktur
* **acp/** – Administrations-Module (Spiele, Kategorien, Import, Einstellungen)
* **config/** – Symfony Service-Definitionen (`services.yml`) und Routing (`routing.yml`)
* **controller/** – Frontend-Controller (Spielhalle, Spielstart, Highscore-Submit, Favoriten)
* **event/** – phpBB Event-Listener (Navigation, Wer-spielt-gerade, Profil-Statistiken)
* **language/de/** – Deutsche Sprachpakete für Frontend und ACP
* **migrations/** – Datenbank-Migrationen und Tabellen-Setup
* **styles/all/template/** – Twig/HTML-Templates (`arcade_body.html` im Neon-Cyberpunk-Design)
* **composer.json** – Metadaten und phpBB-Versionsanforderungen

## Highlights & Features

### 1. Der 80er/90er Neon-Cyberpunk-Automat
* **Laser-Gehäuse:** Tiefschwarzes Gehäuse mit leuchtenden Neon-Cyan- (`#00f0ff`) und Neon-Magenta-Rahmen (`#ff0080`), animiertem `25¢ INSERT COIN`-Slot und LED-Leiste.
* **Dynamische Vollbild-Skalierung:** Passt jedes Spiel automatisch an jede Bildschirmgröße an (`ESC` beendet Vollbild).
* **Retro-Sound & Sprachausgabe:** Klassischer 8-Bit-Münzeinwurf-Sound beim Spielstart sowie klickbare und automatische **„Game Over! Insert Coin!“**-Ansage beim Score-Submit.

### 2. Ruffle- & HTML5-Engine
* **Flash-Unterstützung (.swf):** Integriert den Ruffle-Emulator mit automatischer Übergabe aller gängigen `IBP`- und `v32`-FlashVars und deaktiviertem Kontextmenü (`contextMenu: 'off'`).
* **HTML5-Unterstützung:** Lädt HTML5-Spiele im `<iframe>` und erfasst Punktestände automatisch per `postMessage`.

### 3. Spielhallen-Übersicht & Echtzeit-Filter
* **6-Spalten-Kartenraster:** Responsive Darstellung (6 Spalten auf Desktop, 3 auf Tablet, 2 auf Smartphone) mit Favoriten-Herz und hellen Rekordhalter-Badges.
* **Live-Suche & Filterleiste:** Echtzeit-Titelsuche, Schnellfilter (*Alle Spiele*, *Mit Highscore*, *Flash*, *HTML5*, *Favoriten*, *Ohne Rekord*), *Zufallsspiel*, *Meistgespielt* und Seiten-Pagination.
* **Spaß-Modus-Erkennung:** Markiert Spiele ohne aktive Highscore-Rückmeldung automatisch als **Spaß-Modus**.

### 4. Wettbewerbe, Ligen & Foren-Punkte
* **Silvester- & Neujahrs-Challenge 2026/2027:** Automatisch aktives Saison-Event mit 3 Challenge-Spielen (bis 06.01.2027, 20:00 Uhr).
* **Ewige Hall of Fame:** Bestenliste der Mitglieder mit den meisten Rekord-Pokalen.
* **Monats-Liga:** Automatische Monatswertung (+3 Punkte pro Spiel, +10 Punkte pro neuem Rekord).
* **Spiel des Tages:** Täglich wechselndes Bonus-Spiel mit +5 Extra-Punkten.
* **Foren-Punkte-Integration:** Direkte Verknüpfung mit `phpbb_users.user_points` für Spieleinsatz, Spielbelohnung und Rekord-Jackpots.

## Installation & Wiederherstellung
1. Den Ordner `arcade/` nach `/ext/allach/arcade/` in das phpBB-Hauptverzeichnis hochladen.
2. Im **ACP** unter **Anpassen → Erweiterungen verwalten** die Extension **Allach Arcade** aktivieren.
3. Im **ACP → Allgemein** den **Cache leeren** und im Browser mit `Strg + F5` neu laden.

## Sicherheitshinweis
Dieses Repository enthält ausschließlich den Quellcode und die Templates der Extension (`ext/allach/arcade/`). Es sind keine sensiblen Datenbank-Zugangsdaten (`config.php`) oder urheberrechtlich geschützte Spiele-Dateien enthalten.

*Stand des Backups: 27. Dezember 2026*
