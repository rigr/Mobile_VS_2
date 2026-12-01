# Logic VS Bridge 0.3.0 – Browser → Android USB-MIDI (VS-1680)

Android-App für das Samsung Galaxy A7 (2018) und vergleichbare Geräte. Sie liefert die **Logic VS Web v6.8**-Oberfläche über WLAN und leitet MIDI über USB an angeschlossene Geräte weiter (z. B. Roland VS-1680).

Der Browser auf Tablet/Laptop braucht **keine** eigene Web-MIDI-Unterstützung und keine eigene MIDI-Hardware.

## Was implementiert ist

- Logic VS Web **v6.8** (inkl. GM-Samples, Piano Roll, Patchbay, EZ Routing, VS-Mon usw.)
- Android `MidiManager` erkennt USB-MIDI-Geräte
- Web-MIDI-API-Fassade (`navigator.requestMIDIAccess`) – die Seite sieht die USB-Ports wie normale MIDI-Geräte
- Note-On/Off, Program Change, CC, MIDI Clock, MMC/MTC und SysEx als rohe Bytes an den gewählten USB-Ausgang
- MIDI vom USB-Interface zurück an die HTML-Seite
- Mehrere Ports pro Gerät als getrennte Ein-/Ausgänge
- HTTP-Server Port **8080** (kein Internet nötig, gleiches WLAN reicht)
- Foreground-Service + partieller Wake-Lock (Display aus möglich)

## Testaufbau

1. Projekt bauen (Android Studio oder GitHub Actions) und APK installieren.
2. USB-Debugging am Telefon, App starten.
3. USB-MIDI-Interface per OTG anschließen, Android-Berechtigung bestätigen.
4. In der App das Interface wählen (`App→Gerät` = Ausgang, den die Web-UI zum Senden nutzt).
5. Telefon und Tablet/Laptop ins gleiche WLAN; QR-Code scannen oder IP öffnen.
6. In Logic VS Web bei **MIDI-Out** den Eintrag `… MIDI Out 1` wählen.
7. Für VS-Steuerung denselben Port zusätzlich unter **Roland VS** wählen.
8. Mit `♪ Test` oder einer MIDI-Spur prüfen, dann vorsichtig VS-1680-Kommandos testen.

## MIDI-Test in der Web-UI

- **♪ Test** sendet einen kurzen Test über den gewählten Ausgang.
- Interne Sounds bleiben aktiv, solange MIDI-Out auf „Intern“ steht.
- MMC / MTC / Clock-Checkboxen steuern, was an den VS geht.

## Technische Hinweise

- Android: `openInputPort()` = App sendet zum Gerät; `openOutputPort()` = Gerät sendet an die App.
- Bridge ist unverschlüsselt und ohne Pairing – nur im privaten WLAN nutzen.
- Timing im Browser über `setTimeout` (kein sample-genaues Scheduling).
- VS-1680-Kompatibilität einzelner Befehle am Gerät prüfen.

## API (Bridge)

- `GET /api/status` – Status und Geräte
- `POST /api/midi/select` – Gerät/Port (optional)
- `POST /api/midi/send` – `{ "id", "port", "hex": "90 3C 64" }`
- `GET /api/midi/poll` – empfangene MIDI-Bytes
