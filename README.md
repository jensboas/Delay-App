# Schön Replay v2 – flüssige Zeitverzögerung (iPad-PWA)

## Update einspielen
1. Ersetze `index.html`, `sw.js` und `README.md` auf deinem HTTPS-Host. `manifest.webmanifest` und die beiden Icons bleiben unverändert.
2. Öffne die App einmal mit WLAN. Falls noch die alte Version erscheint: App schließen und ein zweites Mal öffnen (der neue Cache `v2` wird dann aktiv).
3. Ab dann läuft die App komplett ohne Internet.

## Was neu ist
- Bis zu 30 oder 60 Bilder pro Sekunde statt vorher ca. 4.
- Aufnahme bildgenau über `requestVideoFrameCallback`, Wiedergabe im Takt des Displays. Bilder werden vorab dekodiert und auf einer Zeichenfläche angezeigt (kein Flackern).
- Seitenverhältnis bleibt immer erhalten, also keine Verzerrung.
- Einstellbar: Verzögerung (3–60 s), Bildrate (30/60), Bildgröße (Schnell 640 / Standard 960 / Scharf 1280).
- Bildschirm bleibt während der Aufnahme an (Wake Lock, iPadOS 16.4+).

## Keine Speicherung
Alle Bilder liegen nur als kleine JPEGs im Arbeitsspeicher und werden nach Ablauf der Verzögerung sofort gelöscht. Keine Datei, kein Upload, kein Export. „Stoppen & löschen“ leert alles.

## Tipps für schnelle Bewegungen
- Gutes Licht: Die Kamera kann dann kurz belichten, das Bild wird schärfer und bleibt bei 60 Bildern/s.
- Bei Rucklern „Bildgröße“ auf Schnell oder „Bildrate“ auf 30 stellen.
- Lange Verzögerungen (60 s) mit „Scharf“ brauchen mehr Arbeitsspeicher; „Standard“ reicht meist.
