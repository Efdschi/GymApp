# Gym-Log – Anleitung zum Veröffentlichen

Mit diesen Dateien bekommst du die App kostenlos online, ohne Apple-Konto und ohne App Store.
Deine Freunde öffnen nur einen Link und legen die App auf den Home-Bildschirm.

## Dateien in diesem Ordner
- index.html: die App
- manifest.json, sw.js: machen daraus eine installierbare Web-App mit Offline-Betrieb
- icon-192.png, icon-512.png, apple-touch-icon.png: das App-Icon

Alle Dateien müssen zusammen im Hauptordner (Root) des Repositorys liegen.

## Schritt für Schritt (GitHub Pages)
1. Auf github.com ein kostenloses Konto anlegen und einloggen.
2. Oben rechts auf "+" tippen, dann "New repository".
3. Name eingeben, z. B. gym-log. "Public" auswählen. Dann "Create repository".
4. Auf der neuen Seite den Link "uploading an existing file" antippen.
5. Die Dateien aus diesem Ordner (nicht die ZIP-Datei selbst) hineinziehen oder per "choose your files" auswählen. Wichtig: README.md darf mit hoch, ist aber nicht nötig.
6. Unten "Commit changes" bestätigen.
7. Im Repository oben auf "Settings", links auf "Pages".
8. Unter "Build and deployment" bei "Source" die Option "Deploy from a branch" wählen, bei "Branch" main und den Ordner / (root), dann "Save".
9. Nach ein bis zwei Minuten steht dort der Link, meist so: https://DEINNAME.github.io/gym-log/

(Die Bezeichnungen auf GitHub können leicht abweichen, der Ablauf bleibt gleich.)

## Auf dem iPhone installieren
1. Den Link in Safari öffnen.
2. Teilen-Symbol antippen, dann "Zum Home-Bildschirm".
3. Ab jetzt nur noch das Icon auf dem Home-Bildschirm benutzen. Es öffnet sich im Vollbild wie eine App.

Das gilt für dich und jeden Freund: Link schicken, einmal hinzufügen, fertig.

## Gut zu wissen
- Daten (Pläne, Gewichte, Kalorien) liegen nur auf dem jeweiligen Gerät. Es gibt keine Synchronisierung und kein Konto.
- Der Tageswechsel (Mitternacht, deine Ortszeit) wird automatisch erkannt: Kalorien und Cardio zählen immer für den heutigen Tag. Die Daten aus der Vorschau in Claude werden nicht übernommen, die App startet auf deiner Adresse leer.
- Die Home-Bildschirm-Version hat einen eigenen Speicher, nutz also nach dem Hinzufügen nur noch sie.
- Löschst du die App oder die Safari-Daten, sind die Einträge weg.
- Updates: Eine neue index.html im Repository hochladen und die alte ersetzen. Auf dem Handy erscheint die neue Version nach ein- bis zweimaligem Neustart der App.
- Das Repository ist öffentlich, der Code ist für alle sichtbar. In den Dateien stehen keine persönlichen Daten.

## Neu in dieser Version
- Statistik-Tab: Gewichtsverlauf und Übungsfortschritt als Diagramm.
- Barcode-Scanner im Kalorien-Tab (braucht Internet und Kamerazugriff, funktioniert nur in der veröffentlichten Version).
- Abschnitte im Kalorien-Tab lassen sich gedrückt halten und verschieben.

## Daten sichern (wichtig bei Updates)
- Beim Hochladen neuer Dateien ins Repository werden die Daten auf dem Handy nicht angefasst. Sie liegen im Speicher der App auf dem Gerät.
- Der Speicher hängt an der Adresse und am Einstiegspunkt: Safari-Tab und Home-Bildschirm-Icon haben getrennte Speicher. Öffne die App immer über das Icon.
- Mach vor jedem Update ein Backup: Statistik → "Daten sichern" → "Backup erstellen" und den Text in Notizen speichern. Zum Zurückholen den Text einfügen und "Wiederherstellen" tippen.
