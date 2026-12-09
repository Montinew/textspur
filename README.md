# Textspur

Textspur transkribiert Audio- und Video-Dateien zu Text — komplett lokal auf dem eigenen Rechner mit [WhisperX](https://github.com/m-bain/whisperX), ohne Cloud und ohne Konto. Auf Wunsch mit Sprecher-Erkennung (Diarisierung), nachgelagerter Übersetzung und Erfassung präsentierter Bildschirm-Inhalte (Folien) aus Videos. Export als TXT, SRT, JSON und HTML.

Textspur ist ein Werkzeug von [David Bachmann](https://david-bachmann.de).

**➜ [Das Handbuch](HANDBUCH.md)** beschreibt Installation, Bedienung und alle Funktionen.
Auch auf [English](MANUAL.en.md) · [Español](MANUAL.es.md) · [Polski](MANUAL.pl.md).

## Was Textspur kann

- **Transkribieren** — Audio und Video zu Text, lokal unter Windows und macOS. Unter Windows braucht eine Stunde Aufnahme ungefähr eine Stunde, auf einem Mac mit Apple-Chip (Grafikeinheit) etwa eine Viertelstunde.
- **Mehrsprachige Aufnahmen** — wechseln die Sprecher zwischen Sprachen, erkennt Textspur die Sprache abschnittsweise, statt die fremden Passagen zu übersetzen oder zu verschlucken.
- **Sprecher trennen und benennen** — mit Hörproben je Stimme, damit die Zuordnung nicht geraten werden muss. Bei Teams-Aufzeichnungen liest Textspur die Namensschilder im Video; bekannte Personen erkennt es auf Wunsch an Stimme und Gesicht wieder.
- **Untertitel und Dokument** — TXT, SRT, JSON und ein druckbares HTML-Dokument.
- **Folien aus Videos** — bei Videokonferenzen findet Textspur die gezeigten Bildschirm-Inhalte und sortiert sie zeitlich ins Dokument ein.
- **Dazulernen** — Fachbegriffe und Abkürzungen, die einmal korrigiert wurden, schreibt Textspur bei den nächsten Läufen richtig.
- **Aufnahmen schneiden** — vergessenes Stoppen abschneiden oder eine Aufnahme teilen, verlustfrei und in Sekunden; auf Wunsch nur den Ton behalten. Vorhandene Transkripte rücken mit.
- **Stapelverarbeitung** — beliebig viele Aufnahmen nacheinander; scheitert eine, laufen die übrigen weiter.
- **Oberfläche in vier Sprachen** — Deutsch, Englisch, Spanisch und Polnisch; die exportierten Dokumente folgen der gewählten Sprache.
- **Übersetzen** — optional über einen OpenAI-kompatiblen Endpunkt. Der einzige Schritt, bei dem Daten den Rechner verlassen, standardmäßig aus.

## Download

Die aktuelle Version gibt es unter [Releases](https://github.com/Montinew/textspur/releases/latest):

- **Windows:** `Textspur-<Version>-Setup.exe`. Der Installer ist self-contained (.NET-Runtime und LibVLC enthalten) und installiert pro Benutzer ohne Admin-Rechte.
- **macOS (Apple Silicon):** `Textspur-<Version>-macOS-AppleSilicon.dmg`. Öffnen und Textspur in den Ordner Programme ziehen.

Zu jedem Release gehört eine `SHA256SUMS.txt`. Der Windows-Installer ist nicht code-signiert; SmartScreen zeigt beim ersten Start deshalb eine Warnung („Weitere Informationen" → „Trotzdem ausführen"). Die Mac-App ist nicht von Apple notarisiert; macOS blockiert den ersten Start, freigeben lässt sie sich unter **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen** (Details im [Handbuch](HANDBUCH.md#auf-dem-mac)). Die Echtheit lässt sich über die Checksum prüfen:

```
certutil -hashfile Textspur-<Version>-Setup.exe SHA256
shasum -a 256 Textspur-<Version>-macOS-AppleSilicon.dmg
```

## Voraussetzungen

Textspur startet externe Werkzeuge:

- **WhisperX (Python)** — muss nicht selbst installiert werden: Textspur richtet beim ersten Lauf auf Nachfrage eine eigene Umgebung ein (Python 3.12 + `whisperx` unter `%LocalAppData%\Textspur\runtime` bzw. `~/Library/Application Support/Textspur/runtime`, einmaliger Download unter 1 GB). Eine vorhandene Installation lässt sich weiterhin über den Python-Pfad in den Einstellungen nutzen.
- **`ffmpeg`** (mit `ffprobe`) — unter Windows bietet der Installer an, es über `winget` mitzuinstallieren; auf dem Mac lädt Textspur es beim ersten Lauf selbst. Alternativ im `PATH` bereitstellen oder volle Pfade in den App-Einstellungen hinterlegen
- **Mac, optional** für die eingebettete Videovorschau: der [VLC-Player](https://www.videolan.org) im Ordner Programme
- **Optional** für die Sprecher-Erkennung: ein [Hugging-Face-Token](https://huggingface.co/pyannote/speaker-diarization-community-1) mit Zugriff auf das pyannote-Modell
- **Optional** für die Übersetzung: ein OpenAI-kompatibler Chat-Completions-Endpoint samt API-Key
- **Optional** für durchsuchbaren Text auf erfassten Folien: [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) (`winget install UB-Mannheim.TesseractOCR`); ohne Tesseract entstehen die Screenshots trotzdem

Beim ersten Lauf lädt Textspur zusätzlich das Sprachmodell herunter, zusammen mit der WhisperX-Umgebung rund zwei Gigabyte. Ab dem zweiten Lauf entfällt das.

## Fehler und Wünsche

Fehlermeldungen und Feature-Wünsche gerne als [Issue](https://github.com/Montinew/textspur/issues) — bitte mit Textspur-Version (steht im Info-Fenster), Windows- bzw. macOS-Version und einer kurzen Beschreibung, was passiert ist.

Hilfreich ist der Abschnitt aus dem Protokoll unter `%LocalAppData%\Textspur\session.log` bzw. `~/Library/Application Support/Textspur/session.log`. Es enthält keinen Hugging-Face-Token und lässt sich gefahrlos weitergeben.

## Lizenz und Quellcode

Textspur ist Freeware — kostenlos nutzbar, Details in [LICENSE.txt](LICENSE.txt). Der Quellcode ist derzeit nicht veröffentlicht; dieses Repository dient der Verteilung der Releases und als Anlaufstelle für Issues.
