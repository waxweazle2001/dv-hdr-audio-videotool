# Changelog

🆕 = neu · 🔧 = behoben

## Version 1.22 (01.01.2027)

- 🆕 **Sync: Abweichung hinnehmen**: Winzige Sprünge und Tempoabweichungen, die man nicht wahrnimmt, werden nicht mehr ausgeglichen. Der Ton wird dann nur verschoben – ohne Schnitte und ohne Neukodierung. Einstellbar: Genau, Normal (Ton höchstens 40 ms zu früh oder 60 ms zu spät, Standard) oder Großzügig (60 bzw. 90 ms). Gilt auch für die Stapelverarbeitung.
- 🆕 **Nachfrage nach der Analyse**: Wurden kleine Abweichungen gefunden, stehen „Wie ermittelt muxen“ (nur verschieben) und „Tiefe Bildanalyse“ zur Wahl. Die tiefe Bildanalyse vergleicht das Bild und gleicht danach alles ohne Toleranz aus, auch mit Schnitten.
- 🔧 **Kleine Tonsprünge**: Ein einzelner kleiner Tonsprung wurde bei der Analyse mit Bildvergleich manchmal als winzige Tempoabweichung gedeutet. Er wird jetzt als Sprung erkannt und an der richtigen Stelle ausgeglichen.

## Version 1.21 (01.01.2027)

- 🔧 **Fehler „tsMuxeR konnte die Tonspur nicht demuxen (Rückgabewert 3)“ behoben**: Er trat bei Audio und Sync auf, wenn Ordner- und Dateiname zusammen sehr lang waren (Windows-Grenze 259 Zeichen). Die Zwischendateien kommen dann automatisch in einen kürzeren Ordner.

## Version 1.20 (31.12.2026)

- 🆕 **Blu-ray und UHD-Blu-ray als Quelle**: ISO-Datei oder Disc-Ordner (BDMV) direkt in das Quellfeld ziehen – in der DV/HDR Injection, bei Audio und in Sync. Hat die Disc mehrere Titel, zeigt ein Fenster alle mit Laufzeit, Tonspuren und Untertiteln; der längste ist vorgewählt.
- 🆕 **Dolby Vision von der Disc**: Die Dolby-Vision-Daten (Profil 7) aus der zweiten Videospur werden zusammen mit HDR10 und HDR10+ gelesen.
- 🆕 **Ton und Untertitel von der Disc**: Alle Tonspuren und in Sync auch die Untertitel erscheinen mit ihrer Sprache.
- 🆕 Eine ISO wird nur lesend eingehängt und danach wieder ausgeworfen. Filme aus mehreren Abschnitten werden automatisch und verlustfrei zusammengesetzt.
- 🔧 **MKV mit Dolby Vision in der zweiten Videospur** (1:1 aus einer UHD-Blu-ray) wird als Dolby-Vision-Quelle erkannt. Bisher meldete das Programm „nur im Header“.

## Version 1.19 (29.12.2026)

- 🆕 **Reihenfolge der Spuren (Sync und Stapelverarbeitung)**: Die Standard-Tonspur steht immer an erster Stelle. Bei den Untertiteln kommen zuerst alle erzwungenen (Forced), danach alle vollständigen – egal ob aus Ziel, Quelle oder Untertiteldatei.
- 🔧 Werden nur Untertitel hinzugefügt, behält der Ton des Ziels seine Standard-Kennzeichnung.

## Version 1.18 (25.12.2026)

- 🔧 **Update-Fenster beim Programmstart** schließt sich nach dem Update jetzt von selbst. Bisher blieb es stehen, flackerte nur kurz und lud bei jedem Klick auf „Alle aktualisieren“ dasselbe Update erneut. Das betraf FFmpeg, MKVToolNix, dovi_tool und tsMuxeR.
- 🔧 Schlägt ein Update fehl, werden die übrigen trotzdem eingespielt; das Fenster bleibt dann mit der Fehlermeldung offen.

## Version 1.17 (22.12.2026)

- 🔧 **Sync: Leerraum entfernt**, der zwischen den Untertitellisten und den Optionen entstand. Das Protokoll ist dadurch deutlich höher.

## Version 1.16 (22.12.2026)

- 🆕 **HDR10 und HDR10+ der Dolby-Vision-Quelle** werden automatisch mit übernommen. Das Feld „HDR-Quelle“ ist nur noch nötig, wenn sie aus einer anderen Datei kommen sollen. Das gilt auch in der Stapelverarbeitung.
- 🔧 Der Fortschrittsbalken der DV/HDR Injection war zu hoch; dadurch ist jetzt mehr Platz für das Protokoll.

## Version 1.15 (21.12.2026)

- 🔧 **Sync: Abschnitte ohne vergleichbaren Ton** (leise Szenen, andere Musik) werden nur dort über die Szenenwechsel im Bild geprüft, statt den ganzen Film zu vergleichen.
- 🔧 **Sync: Kein Versatz** (unter 1 ms) wird auch so gemeldet, und die Spuren werden ohne Verschiebung übernommen.

## Version 1.14 (21.12.2026)

- 🆕 **Andere Balken bei gleichem Bild** werden automatisch umgerechnet, der Haken dafür ist entfallen. Ein roter Hinweis im Protokoll meldet die Abweichung, die Prüfung gilt trotzdem als bestanden.

## Version 1.13 (18.12.2026)

- 🔧 **Atmos und DTS:X werden erkannt** und in den Spurlisten angezeigt. Muss eine E-AC3-Atmos-Spur neu kodiert werden, warnt das Programm.
- 🔧 **DTS-Spuren mit Höhenkanälen (5.1.2)** werden per ffprobe erkannt und wieder als 5.1.2 kodiert, statt mit „Kanal Lsr fehlt“ abzubrechen.
- 🔧 **Schnelleres Zusammenführen**: Das Nachmessen liest die fertige Datei nur noch an 24 Stellen statt komplett.

## Version 1.11 und 1.12

### Allgemein

- 🆕 **Stapelverarbeitung** für DV/HDR Injection, Audio-Wandlung und Sync: ganze Ordner auf einmal, mit eigenem Protokoll-Fenster.
- 🔧 **Fenstergröße** passt sich der Anzeigeskalierung an (z. B. 150 % auf 4K).
- 🔧 **Umlaute** werden in allen Status- und Protokollfenstern richtig dargestellt.
- 🔧 Wiederholt ein Werkzeug dieselbe Meldung sehr oft, wird sie zusammengefasst; das Fenster bleibt bedienbar.
- 🔧 Auswahlfelder zeigen keinen zweiten Pfeil mehr in der Feldmitte.

### Sync

- 🆕 Erkennt Geschwindigkeit (z. B. PAL 25 → 24 fps), Versatz und Schnittunterschiede, auch kleine Sprünge von ein, zwei Bildern.
- 🆕 Automatische Anpassung mit kurzen Blenden an den Übergängen und **Schnittstellen-Protokoll** zum gezielten Anhören.
- 🆕 Unterscheidet **Schnittunterschied** (Sprung auch im Bild) und **Tonsprung** (nur im Ton).
- 🆕 Bei reinem Versatz werden Spuren ohne Wandlung verschoben, auch TrueHD/Atmos.
- 🆕 **TrueHD/Atmos trotz anderer Bildrate**: Auf Wunsch wird das Bild des Ziels ohne Neukodierung auf die Bildrate der Quelle gebracht.
- 🆕 **TrueHD/Atmos bei Sprüngen**: Teilen ohne Neukodierung, nur nach ausdrücklicher Zustimmung.
- 🆕 Die Quelle darf auch eine reine Tonspur-Datei sein (z. B. .ec3, .thd, .ac3, .dts, .mka).
- 🆕 **Untertitel** von Ziel und Quelle sind einzeln wählbar, lassen sich umbenennen und mit einem Klick alle abwählen; ihre Zeiten werden wie der Ton angepasst.
- 🆕 **Untertiteldateien** lassen sich hinzufügen oder hineinziehen; Sprache und „erzwungen“ werden aus dem Dateinamen erkannt.
- 🔧 **Rohe TrueHD-Tonspuren** (.thd, .mlp, .thd+ac3) werden automatisch und verlustfrei in eine MKA umgepackt, statt als „nicht lesbar“ gemeldet zu werden.

### Audio

- 🔧 **AVI-Dateien** (z. B. DVD-Rips) brechen nicht mehr ab, die Tonspur wird über ffmpeg gelesen. Das gilt auch für Sync.

### Installation und Werkzeuge

- 🆕 **Vorhandene Werkzeuge** werden auf dem ganzen System gefunden und nicht noch einmal geladen.
- 🆕 **Alle updaten** holt neue Versionen aller Werkzeuge nacheinander.
- 🆕 Das Setup aktualisiert eine installierte Version, ohne dass angeheftete Verknüpfungen verloren gehen.
- 🆕 Eintrag unter „Apps & Features“ und Deinstaller mit Auswahl der Werkzeuge.
- 🔧 Temp-Ordner und AppData werden bei der Werkzeugsuche übergangen.
