# Schön Replay – iPad Web-App (PWA)

Diese Version ist für Safari auf dem iPad ausgelegt und kann zum Home-Bildschirm hinzugefügt werden.

## Installation auf dem iPad
1. Die Dateien müssen unter einer HTTPS-Adresse veröffentlicht werden. Kamera-Zugriff funktioniert aus Sicherheitsgründen nicht, wenn `index.html` einfach aus der Dateien-App geöffnet wird.
2. Öffne die HTTPS-Adresse in Safari auf dem iPad.
3. Tippe auf Teilen (Quadrat mit Pfeil nach oben).
4. Wähle „Zum Home-Bildschirm“ und bestätige.
5. Starte „Schön Replay“ über das neue Symbol.
6. Tippe auf „Kamera starten“ und erlaube den Kamerazugriff.

## Enthalten
- Zeitversatz: 5 / 15 / 30 / 60 Sekunden
- iPad-Kamera (bevorzugt Rückkamera)
- Vollbildmodus
- Bildpuffer nur im Arbeitsspeicher; keine Videodatei, kein Upload, kein Export
- Stoppen leert den Puffer
- App-Shell kann nach erstem Laden offline starten; Kamerafunktion benötigt weiterhin Browser-/Geräteberechtigungen

## Wichtige technische Hinweise
- Die Web-App nimmt aus dem Kamerastream alle 250 ms einen verkleinerten JPEG-Bildframe (max. 640 px Breite) auf und hält nur das benötigte Zeitfenster plus kleinen Puffer im JavaScript-Arbeitsspeicher.
- Das ist eine verzögerte Bildfolge mit etwa 4 Bildern pro Sekunde, kein flüssiges Video. Das reduziert den Speicherbedarf auf dem iPad.
- Safari/iPadOS kann Kamerazugriff unterbrechen, wenn die App in den Hintergrund wechselt oder das Gerät gesperrt wird. Die App stoppt beim Verlassen des sichtbaren Fensters und leert dann den Puffer.
- Für Personenaufnahmen: sichtbare Nutzung, Information der betroffenen Personen und erforderliche Einwilligungen sicherstellen.
- Vor öffentlichem Einsatz auf dem konkreten iPad und iPadOS testen.

## Hosting
Lade alle Dateien und Unterordner dieses Pakets unverändert auf einen Webhost mit HTTPS (z.B. GitHub Pages oder einen anderen statischen HTTPS-Host). Danach die veröffentlichte URL in Safari öffnen.
