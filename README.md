# DV/HDR Audio-/Videotool

Ein Windows-Programm für UHD-Filme: Dolby Vision und HDR einsetzen, HDR/DV prüfen, Ton auf andere Bildraten umrechnen und Bild und Ton zweier Fassungen abgleichen. Einzeln oder als Stapel für ganze Ordner.

![DV/HDR Injection](Bilder/03_injection_fertig.png)

## Download

**[➡️ Neueste Version herunterladen (Setup)](../../releases/latest/download/DV-HDR-Audio-Videotool-Setup.exe)** · [Alle Versionen](../../releases) · [Changelog](CHANGELOG.md)

Benötigt Windows 10 oder 11 (64 Bit). Das Setup starten und den Schritten folgen; die Hilfsprogramme werden auf Wunsch von den offiziellen Seiten geladen. Das Setup ist nicht digital signiert, deshalb kann Windows beim ersten Start warnen.

## Inhalt

- [Überblick](#überblick)
- [Installation](#installation)
- [Werkzeuge](#werkzeuge)
- [DV/HDR Injection](#dvhdr-injection)
- [Analyzer](#analyzer)
- [Audio (FPS-Wandlung)](#audio-fps-wandlung)
- [Sync](#sync)
- [Stapelverarbeitung](#stapelverarbeitung)
- [Hinweise und häufige Meldungen](#hinweise-und-häufige-meldungen)

## Überblick

Das DV/HDR Audio-/Videotool fasst vier Werkzeuge rund um UHD-Filme in einem Programm zusammen. Alle Arbeiten laufen auf dem eigenen PC; das Programm verändert nie die Ausgangsdateien, sondern legt immer neue Dateien an.

Neues seit Version 1.19 ist mit 🆕 gekennzeichnet, seitdem behobene Fehler mit 🔧. Alle Änderungen stehen im [Changelog](CHANGELOG.md).

| Bereich | Wofür |
| --- | --- |
| DV/HDR Injection | Dolby Vision, HDR10+ und HDR10-Grunddaten aus einer Quelle in einen anderen Film (HEVC) einsetzen – z. B. in eine bessere oder kleinere Fassung ohne Dolby Vision. |
| Analyzer | Ganze Ordner prüfen: Stimmen HDR und Dolby Vision im Videostrom mit dem überein, was Dateiname und Header versprechen? |
| Audio | Tonspuren auf eine andere Bildrate umrechnen (z. B. 25 → 23,976 fps), ohne dass sich die Tonhöhe ändert. Das Format bleibt erhalten. |
| Sync | Zwei Fassungen eines Films vergleichen und Tonspuren und Untertitel der einen Fassung (oder eine reine Tonspur-Datei und Untertiteldateien) passend zum Bild der anderen einbauen (Geschwindigkeit, Versatz, Schnittunterschiede). |
| Stapelverarbeitung | DV/HDR Injection, Audio-Wandlung und Sync für ganze Ordner nacheinander, z. B. eine Serie über Nacht – mit eigenem Protokoll-Fenster. |
| Werkzeuge | Zeigt, welche Hilfsprogramme gefunden wurden, sucht nach Updates und lässt die Pfade ändern. |

### Voraussetzungen

- Windows 10 oder 11 (64 Bit) mit .NET Framework 4.8 (in Windows enthalten).
- Die Hilfsprogramme **FFmpeg**, **MKVToolNix**, **dovi_tool**, **tsMuxeR** und **eac3to**. Der Installer lädt sie auf Wunsch von den offiziellen Seiten.
- Nur für DTS und DTS-HD MA: die **DTS-HD Master Audio Suite**. Sie wird nicht mitgeliefert; ist sie bereits installiert, wird nur ihr Ordner angegeben.
- Freier Speicherplatz: für die DV/HDR Injection etwa das Dreifache der Größe des Zielfilms, für die Audio-Wandlung etwa das Drei- bis Vierfache der Tonspur.

### Bedienung allgemein

- Dateien werden per **Drag & Drop** in die gestrichelten Felder gezogen. Ein **Klick** öffnet die Dateiauswahl, ein **Rechtsklick** leert das Feld.
- 🆕 **Blu-ray und UHD-Blu-ray als Quelle**: In die Quellfelder (Dolby-Vision-Quelle, HDR-Quelle, Audio, Sync-Quelle) lässt sich auch eine **ISO-Datei** oder ein **Disc-Ordner mit BDMV** ziehen. Per Klick geht es ebenfalls: die ISO oder die Datei „index.bdmv“ im Ordner BDMV auswählen.
  - Hat die Disc mehrere Titel, zeigt ein Fenster alle mit Laufzeit, Größe, Tonspuren und Untertiteln. Der längste Titel (meist der Hauptfilm) ist vorgewählt; bei mehreren Fassungen (z. B. Kino und Extended) die passende wählen.
  - Eine ISO wird nur lesend als Laufwerk eingehängt und wieder ausgeworfen, sobald sie nicht mehr gewählt ist oder das Programm beendet wird.
  - Besteht der Film auf der Disc aus mehreren Abschnitten, wird er einmal verlustfrei zusammengesetzt. Dafür wird vorübergehend etwa so viel Platz gebraucht, wie der Film auf der Disc belegt (UHD: oft 50–90 GB). Die Zwischendatei wird danach gelöscht.
  - Eine Disc geht nur als Quelle, nicht als Ziel, und nicht in der Stapelverarbeitung. DVDs werden nicht unterstützt.
  - Das Programm entfernt keinen Kopierschutz. Verschlüsselte Discs werden erkannt und mit einer Meldung abgelehnt.
- 🔧 **MKV mit Dolby Vision in der zweiten Videospur** (1:1 aus einer UHD-Blu-ray) wird als Dolby-Vision-Quelle erkannt. Vorher meldete das Programm „nur im Header“.
- Nach dem Ablegen liest das Programm sofort das Format und zeigt es im Feld an (Auflösung, Codec, HDR/DV, Tonspuren).
- Links in der Seitenleiste steht unter jedem Bereich sein Zustand (z. B. „läuft – 42 %“, „fertig“, „Meldung beachten“). Mehrere Bereiche können gleichzeitig arbeiten.
- Im Protokoll unten stehen alle Schritte. Grün heißt in Ordnung, gelb ist ein Hinweis, rot ein Fehler.
- Beim Schließen während einer laufenden Arbeit fragt das Programm nach, ob abgebrochen werden soll.
- **Fenstergröße** passt sich der Anzeigeskalierung an (z. B. 150 % auf einem 4K-Bildschirm): Das Fenster startet groß genug, dass jede Seite samt Statuszeile und Protokoll ohne Bildlauf passt, höchstens so groß wie der Bildschirm.
- **Atmos und DTS:X werden erkannt**: Tonspuren mit Dolby Atmos (TrueHD oder E-AC3) oder DTS:X stehen als z. B. „TRUEHD Atmos 7.1“ in den Listen, und der Namensvorschlag enthält „Atmos“. Im Bereich Audio weist das Programm darauf hin, dass Atmos beim Wandeln einer E-AC3-Spur verloren geht und nur das Kanal-Bett bleibt. Gleiches gilt in Sync: Bei reinem Versatz bleibt Atmos immer erhalten, denn die Spur wird nur verschoben. Muss eine E-AC3-Atmos-Spur wegen anderer Geschwindigkeit oder Schnittunterschieden neu kodiert werden, steht ein Hinweis im Protokoll, und der Namensvorschlag enthält dann kein „Atmos“ mehr. TrueHD wird nie neu kodiert.
- Wiederholt ein Werkzeug dieselbe Meldung sehr oft (z. B. bei einer beschädigten Datei), zeigt das Protokoll sie nur fünfmal und danach „… weitere gleichartige Meldungen werden nicht mehr angezeigt“ – das Fenster bleibt bedienbar.
- Ist das Fenster kleiner als der Inhalt einer Seite, lässt sich die Seite mit dem Mausrad bzw. der Bildlaufleiste verschieben.
- Die Knöpfe **Stapelverarbeitung** auf den Seiten DV/HDR Injection, Audio und Sync öffnen je ein eigenes Fenster für ganze Ordner (siehe Kapitel „Stapelverarbeitung“).

## Installation

Die Datei **DV-HDR-Audio-Videotool-Setup.exe** führt in drei Schritten durch die Einrichtung. Administratorrechte sind nicht nötig.

### Schritt 1: Willkommen

Die erste Seite erklärt, wie die Dateien abgelegt werden, und listet die Werkzeuge, die das Programm braucht.

![Installer – Willkommen](Bilder/10_setup0.png)

*Installer – Willkommen*

### Schritt 2: Installationsordner

- Vorgeschlagen wird ein Ordner „DV HDR Audio-Videotool“. Mit **Durchsuchen …** öffnet sich die Explorer-Ordnerauswahl; dort kann auch ein neuer Ordner angelegt werden. Der Unterordner „DV HDR Audio-Videotool“ wird automatisch angehängt.
- Ordner mit Schreibschutz wie „C:\Program Files“ besser vermeiden, weil die Werkzeuge später dort aktualisiert werden.
- Verknüpfungen auf dem Desktop und im Startmenü lassen sich an- und abwählen.

![Installer – Installationsordner](Bilder/11_setup1.png)

*Installer – Installationsordner*

### Schritt 3: Werkzeuge

- Angehakte Werkzeuge werden in der aktuellen Version von der offiziellen Quelle geladen; die Prüfsumme wird kontrolliert.
- **Bereits vorhandene Programme werden selbst gefunden** – auch in anderen Ordnern und auf anderen Festplatten (installierte Programme, Programmordner, „Portable Apps“, Downloads usw.). Sie sind dann abgewählt, mit dem gefundenen Pfad beschriftet und werden nicht noch einmal geladen. Wer trotzdem neu laden möchte, hakt sie wieder an.
- Nicht gefundene, abgewählte Programme können nach dem Kopieren selbst ausgewählt werden.
- **eac3to** wird über die Webseite geladen: Die Seite öffnet sich, danach wählt man das heruntergeladene Archiv (.rar/.7z/.zip) aus.
- Nach dem Kopieren fragt der Installer, ob die **DTS-HD Master Audio Suite** vorhanden ist, und lässt ihren Ordner angeben.

![Installer – Auswahl der Werkzeuge](Bilder/12_setup2.png)

*Installer – Auswahl der Werkzeuge*

### Update und erneutes Ausführen

Wird das Setup gestartet, obwohl das Programm schon installiert ist, erkennt es die vorhandene Installation:

- **Ältere Version installiert**: Das Setup bietet ein **Update** an. Dabei wird nur die Programmdatei ausgetauscht; Ordner, Werkzeuge und Einstellungen bleiben, wie sie sind. Weil Pfad und Name gleich bleiben, funktionieren **an die Taskleiste oder das Startmenü angeheftete Verknüpfungen** weiter. Läuft das Programm noch, bittet das Setup, es zu schließen, und versucht es dann erneut. „Nein“ startet stattdessen eine vollständige Installation mit dem bisherigen Ordner.
- **Neuere Version installiert**: Das Setup warnt und fragt, ob trotzdem mit der älteren Version überschrieben werden soll (vorbelegt ist „Abbrechen“).
- **Dieselbe Version installiert**: Das Setup bietet nur die **Deinstallation** an, mit dem Hinweis, dass die aktuelle Version schon vorhanden ist.

### Deinstallation

Das Programm erscheint unter **Einstellungen → Apps → Installierte Apps** („Apps & Features“) und lässt sich dort entfernen; auch „Uninstall.exe“ im Programmordner startet die Deinstallation. Der Deinstaller fragt, welche der mitinstallierten Werkzeuge ebenfalls entfernt werden sollen. **Alle Werkzeuge** setzt oder entfernt alle Haken auf einmal; standardmäßig ist alles angehakt. Auch die gespeicherten Einstellungen und Werkzeugpfade lassen sich mit entfernen. Woanders installierte Programme (z. B. eine eigene FFmpeg- oder DTS-HD-Installation) bleiben unberührt.

- Ist der Programmordner danach leer, wird er ebenfalls entfernt – auch wenn die Deinstallation aus diesem Ordner heraus gestartet wurde.
- Bleiben Werkzeuge im Ordner (abgewählt), bleibt auch der Ordner; die Meldung am Ende nennt, was noch darin liegt.

![Deinstallation mit Auswahl der Werkzeuge](Bilder/13_deinstallation.png)

*Deinstallation mit Auswahl der Werkzeuge*

## Werkzeuge

Der Knopf **Werkzeuge** unten in der Seitenleiste öffnet die Übersicht der Hilfsprogramme. Ein Haken vor „Werkzeuge“ heißt: alles vorhanden. Fehlt etwas oder gibt es ein Update, ist das dort sofort zu sehen.

![Übersicht der Werkzeuge mit Versionen, Pfaden und Update-Status – hier mit zwei Updates und dem Knopf „Alle updaten“](Bilder/09_werkzeuge.png)

*Übersicht der Werkzeuge mit Versionen, Pfaden und Update-Status – hier mit zwei Updates und dem Knopf „Alle updaten“*

| Werkzeug | Aufgabe im Programm |
| --- | --- |
| FFmpeg / FFprobe | Bild und Ton lesen, Header setzen, Dateien analysieren, Ton umrechnen |
| MKVToolNix (mkvmerge) | Fertige MKV muxen |
| dovi_tool | Dolby Vision lesen, umwandeln und einsetzen |
| tsMuxeR | Tonspuren demuxen (Audio-Wandlung) |
| eac3to | Tonformate erkennen, dekodieren, in Mono-WAVs zerlegen (Audio-Wandlung) |
| DTS-HD Master Audio Suite | DTS und DTS-HD MA neu kodieren (nur Audio-Wandlung) |

### Anzeige je Werkzeug

- Blau: wofür das Werkzeug gebraucht wird.
- „Installiert: Version“ und darunter der Pfad zur verwendeten Datei.
- Letzte Zeile grün, wenn die Version aktuell ist, rot, wenn ein Update verfügbar ist.

### Knöpfe

- **Update** lädt die neue Version in den Unterordner des Programms. Bereits woanders installierte Programme bleiben unverändert; danach wird die neue Version verwendet.
- **Webseite** öffnet die offizielle Seite des Werkzeugs.
- Wird ein Werkzeug weder im Programmordner noch an den üblichen Orten gefunden, sucht das Programm **auf dem ganzen System** (installierte Programme, Programmordner, alle Festplatten bis 3 Ordnerebenen tief). Jeder Fund wird auf die nötigen Funktionen geprüft (zu alte Versionen werden übersprungen), der erste brauchbare wird gemerkt.
- **Temp-Ordner und AppData werden bei der Suche übergangen.** Dort liegen nur Reste, Zwischenkopien und Caches; ein so gemerktes Werkzeug konnte verschwinden, sobald Windows aufräumt. Ausnahmen sind echte Installationsorte im Profil: AppData\Local\Programs (Installation nur für diesen Benutzer) und per winget installierte Programme. Ein bereits gemerkter Pfad im Temp-Ordner wird verworfen und das Werkzeug neu gesucht; „Pfad wählen“ nimmt keine Datei aus dem Temp-Ordner an.
- **Pfad wählen** legt fest, welche Datei verwendet wird (z. B. eine vorhandene MKVToolNix-Installation).
- Bei eac3to gibt es keine automatische Versionsabfrage; **Archiv wählen …** übernimmt ein heruntergeladenes Archiv.
- **Nach Updates suchen** prüft alle Werkzeuge. Mit „Beim Programmstart nach Updates suchen“ geschieht das automatisch; gefundene Updates werden dann in einem eigenen Fenster angeboten, einzelne Versionen lassen sich überspringen. Sind alle Updates eingespielt, schließt sich das Fenster von selbst, und das Ergebnis steht im Protokoll.
- **Alle updaten** erscheint neben „Nach Updates suchen“, sobald mehrere Werkzeuge eine neue Version haben (in Klammern steht die Anzahl). Nach einer Rückfrage mit allen Versionen werden die Updates nacheinander geladen und eingerichtet; der Fortschritt steht unten im Fenster. Schlägt ein Werkzeug fehl, werden die übrigen trotzdem aktualisiert und der Fehler wird gemeldet.

> [!IMPORTANT]
> 

## DV/HDR Injection

In diesem Bereich werden Dolby Vision, HDR10+ und HDR10-Grunddaten aus einer Quelle in einen anderen Film eingesetzt. Typischer Fall: Eine gute HEVC-Fassung hat nur HDR10, eine andere Fassung desselben Films hat Dolby Vision – das Ergebnis ist die gute Fassung mit Dolby Vision.

![DV/HDR Injection – Ausgangszustand](Bilder/01_injection_leer.png)

*DV/HDR Injection – Ausgangszustand*

### Die drei Felder

| Feld | Was hinein gehört |
| --- | --- |
| Zielfilm | Der Film, der die Daten bekommt. Muss HEVC/H.265 mit 10 Bit und HDR10-Bild (PQ) sein. Bild, Ton, Untertitel und Kapitel bleiben erhalten. |
| Dolby-Vision-Quelle | Optional. Normalerweise ein Film mit Dolby Vision (HEVC oder AV1): Dolby Vision, HDR10+ und HDR10-Grunddaten werden daraus zusammen übernommen. 🆕 Auch eine UHD-Blu-ray (ISO oder BDMV-Ordner) ist möglich; Dolby Vision wird dort aus der zweiten Videospur gelesen. Auch HEVC-Dateien (.hevc, kompletter Videostrom oder nur die Dolby-Vision-Zusatzebene) und RPU-Dateien (.bin) werden akzeptiert; eine RPU-Datei enthält nur Dolby Vision. |
| HDR-Quelle | Optional, nur nötig, wenn HDR10 (Mastering-Display, MaxCLL/MaxFALL) und/oder HDR10+ aus einer anderen Datei kommen soll als Dolby Vision, z. B. weil die Dolby-Vision-Quelle keine HDR-Daten mitbringt. Ist das Feld belegt, haben seine Daten Vorrang. |

Mindestens eine der beiden Quellen muss angegeben sein. Nach dem Ablegen zeigt jedes Feld, was in der Datei steckt, z. B. „HDR10, kein Dolby Vision“ oder „Dolby Vision 8.1 – Fallback: HDR10“.

- **HDR10 und HDR10+ kommen automatisch mit**: Bringt die Dolby-Vision-Quelle HDR10+ oder HDR10-Grunddaten mit, werden sie im selben Durchgang übernommen. Dieselbe Datei muss nicht mehr zusätzlich ins Feld „HDR-Quelle“. Was im Ziel schon vorhanden ist, bleibt erhalten, solange „Vorhandene Daten ersetzen“ nicht gesetzt ist. Reine RPU-Dateien und Dolby Vision Profil 5 enthalten keine solchen Daten.

### Optionen

- **Vorhandene Daten ersetzen** – hat der Zielfilm schon Dolby Vision, HDR10+ oder HDR10-Grunddaten, bleiben diese sonst erhalten. Mit Haken werden sie durch die der Quelle ersetzt.
- **Ziel ist HDR10, auch ohne Kennzeichnung** – für Zielfilme, deren Bild HDR10/PQ ist, die das aber nirgends angeben. Nur setzen, wenn das sicher stimmt; bei einem SDR-Bild wären die Farben falsch.
- **Im Ordner des Zielfilms speichern** – sonst über **Ordner wählen …** einen eigenen Zielordner festlegen. Die neue Datei heißt immer „&lt;Zielfilm&gt;.Rendered.mkv“.

### Nur prüfen und Muxen

**Nur prüfen** führt alle Kontrollen aus, schreibt aber nichts. **Muxen** prüft und erstellt danach die neue Datei. Ergebnisse von „Nur prüfen“ werden gemerkt, sodass beim anschließenden Muxen nicht noch einmal gezählt und verglichen wird. **Neuer Film** leert alle Felder und den Zwischenspeicher.

![„Nur prüfen“: alle Kontrollen bestanden, nichts geschrieben](Bilder/02_injection_pruefen.png)

*„Nur prüfen“: alle Kontrollen bestanden, nichts geschrieben*

### Was dabei geprüft wird

- **Format**: Zielfilm HEVC, 10 Bit 4:2:0, HDR10/PQ; Profil und Vollständigkeit der Dolby-Vision-Daten (für jedes Bild eine RPU); Vollständigkeit von HDR10+.
- **Bildanzahl**: Ziel und Quellen werden Bild für Bild gezählt.
- **Bildausschnitt**: Seitenverhältnis und schwarze Balken werden gemessen und verglichen. Eine andere Auflösung ist erlaubt; der Dolby-Vision-Bildbereich wird dann automatisch umgerechnet.
- **Andere Balken bei gleichem Bild werden automatisch umgerechnet**: Zeigen Ziel und Quelle dasselbe Bild, sind aber unterschiedlich beschnitten (z. B. 3840×1600 gegen 3840×2160 mit Balken), rechnet das Programm den Dolby-Vision-Bildbereich (L5) selbst auf das Ziel um – ein Haken dafür ist nicht mehr nötig. Im Protokoll steht dazu ein roter HINWEIS mit dem Zusatz „Die Prüfung ist trotzdem bestanden“, damit die Abweichung nicht übersehen wird. Nur wenn auch das Bild ohne Balken ein anderes Format hat (eine Datei zeigt mehr Bild), bricht die Prüfung ab.
- **Schnitt und Synchronität**: An 10 Stellen wird das Bild verglichen. Ist die Bildanzahl verschieden (z. B. anderer Vorspann), sucht das Programm den Versatz und gleicht ihn aus: Die Dolby-Vision- und HDR10+-Daten werden passend verschoben, fehlende Bilder am Anfang oder Ende bekommen die Daten des ersten bzw. letzten Quellbildes.
- **Bildrate**: Darf verschieden sein (z. B. 24 gegen 23,976 fps). Die Daten gehören zu einzelnen Bildern und werden Bild für Bild übernommen; die fertige Datei behält die Bildrate des Ziels.
- **UHD-BD-Header**: Fehlende Farbangaben (VUI), AUD und Header-Wiederholung an jedem Zugriffspunkt werden ergänzt.
- **Kontrolle der fertigen Datei**: Am Ende wird die neue Datei noch einmal gezählt und geprüft (Dolby Vision vollständig, HDR10 korrekt, HDR10+ vollständig).

![Fertig: Dolby Vision 8.1 mit HDR10-Fallback](Bilder/03_injection_fertig.png)

*Fertig: Dolby Vision 8.1 mit HDR10-Fallback*

### Was geht

- Dolby Vision aus Profil **5, 7, 8.1 und 10** (auch aus AV1-Quellen) – das Ergebnis ist immer **Profil 8.1** mit HDR10 als Grundlage, also auch auf Geräten ohne Dolby Vision korrekt.
- Profil 7 von UHD-Blu-rays: aus dem kompletten Film oder nur aus der Zusatzebene (EL).
- RPU-Dateien (.bin), z. B. aus dovi_tool.
- HDR10+ und HDR10-Grunddaten (Mastering-Display, MaxCLL/MaxFALL) einzeln oder zusammen mit Dolby Vision.
- Andere Auflösung (z. B. 1080p-Quelle für 2160p-Ziel), andere Balken bei gleichem Bild, andere Bildrate und versetzter Beginn (anderer Vorspann).
- Fehlen dem Ziel die HDR10-Grunddaten, werden sie aus der Dolby-Vision-Quelle übernommen.

### Was nicht geht

- **AV1 als Zielfilm** – Dolby Vision und HDR10+ lassen sich nur in einen HEVC-Zielfilm einsetzen; AV1 geht nur als Quelle.
- **Zielfilm ohne HDR10-Bild**: 8-Bit-Filme, SDR, HLG oder Dolby Vision Profil 5 (dessen Grundbild ist kein HDR10). HDR lässt sich nicht einfach auf ein SDR-Bild setzen – die Farben wären falsch.
- **Dolby-Vision-Quellen ohne HDR10-Basis** wie Profil 8.2 oder 8.4, sowie unvollständige Dolby-Vision- oder HDR10+-Daten.
- **Andere Schnittfassungen**: Wechselt der Versatz zu oft, oder ist an der Sprungstelle zu wenig Bewegung im Bild, bricht das Programm mit einer Erklärung ab.
- **Anderer Bildausschnitt**: Zeigt eine Datei mehr vom Bild als die andere (anderes Format auch ohne Balken), lässt sich das nicht umrechnen.
- **Variable Bildrate** im Zielfilm.
- **HRD-Timing** für strenge Disc-Authoring-Programme lässt sich nachträglich nicht setzen (nur durch Neu-Encode). Das Programm weist darauf hin.

> [!NOTE]
> Die Quelle muss kein eigenes Filmbild haben (RPU-Datei, Zusatzebene). Dann sind Bildvergleich und Synchronprüfung nicht möglich, und die Zuordnung Bild für Bild wird vorausgesetzt. In diesem Fall das Ergebnis an einigen Szenenwechseln selbst ansehen.

## Analyzer

Der Analyzer prüft viele Dateien auf einmal – auch ganze Ordner mit Unterordnern – und findet Filme, bei denen HDR oder Dolby Vision nicht stimmt. Verglichen wird, was **Dateiname** und **Header** versprechen, mit dem, was tatsächlich **im Videostrom** liegt.

![Analyzer mit Befunden; unten die Erklärung zur markierten Datei](Bilder/04_analyzer.png)

*Analyzer mit Befunden; unten die Erklärung zur markierten Datei*

### Bedienung

- Ordner oder Dateien in das Feld ziehen, per Klick einen Ordner wählen oder **Dateien wählen …** benutzen. Dann **Analysieren**.
- **Gründlich: alle Keyframes prüfen** liest die ganze Datei statt Stichproben an fünf Stellen. Dauert länger, findet aber auch Daten, die nur in Teilen des Films fehlen.
- **Gleichzeitig** legt fest, wie viele Dateien parallel geprüft werden (1–16).
- **Anzeigen** filtert die Liste: nur Befunde, alle geprüften, eine einzelne Gruppe oder nur die Dateien in Ordnung. Ein Klick auf eine Spaltenüberschrift sortiert.
- Ein Klick auf eine Zeile zeigt unten die Erklärung. **Doppelklick** öffnet den Ordner im Explorer.
- **Rechtsklick** auf eine Datei: im Explorer zeigen oder direkt in der DV/HDR Injection als Zielfilm, Dolby-Vision-Quelle oder HDR-Quelle verwenden.
- **Listenexport** speichert das Ergebnis als Log-Datei. Vorher lässt sich wählen, welche Gruppen mit allen Dateien hinein sollen; die Übersicht mit den Anzahlen steht immer am Anfang.

### Die Gruppen

| Gruppe | Bedeutung |
| --- | --- |
| A – Nur 8-Bit, aber HDR / Dolby Vision | Der Videostream ist 8 Bit und trägt HDR-Kennungen. Neu encodieren mit H.265 10 Bit. |
| B – HDR / Dolby Vision verloren | Der Name verspricht HDR oder DV, im Videostream ist nichts davon. Meist Tonemapping oder ein HDR-loser Filter. |
| C – Dolby Vision fehlt | HDR ist vorhanden, aber der Name verspricht DV und im Stream liegen keine DV-Daten (RPU). |
| D – Nur im Header | Der Header behauptet HDR oder DV, im Videostream fehlen die Daten. Bitte von Hand prüfen. |
| E – Kein HDR-Fallback unter Dolby Vision | Der Name verspricht HDR, unter Dolby Vision liegt aber keine HDR10/HLG-Basis (meist Profil 5). Geräte ohne DV zeigen falsche Farben. |
| F – Nicht prüfbar | Die Datei konnte nicht gelesen werden, ihr Zustand ist unbekannt. |
| OK – In Ordnung | Videostream geprüft, HDR / Dolby Vision passen zu Name und Header. |

### Grenzen

- Geprüft wird nur das Bild (HDR10, HDR10+, HLG, Dolby Vision, Bittiefe, Encoder). Ton und Untertitel spielen keine Rolle.
- Ohne „Gründlich“ werden Stichproben genommen; Fehler, die nur in kurzen Abschnitten auftreten, können dann übersehen werden.
- Was „versprochen“ wird, liest der Analyzer aus Dateiname und Header. Ein Film ohne HDR-Hinweis im Namen und im Header wird nicht beanstandet, auch wenn er kein HDR hat.

## Audio (FPS-Wandlung)

Hier wird eine Tonspur auf eine andere Bildrate umgerechnet, etwa wenn eine Tonspur von einer PAL-DVD (25 fps) zu einer Blu-ray (23,976 fps) passen soll. Die **Tonhöhe bleibt erhalten**, und das **Format bleibt gleich**: DTS-HD MA bleibt DTS-HD MA, AC3 bleibt AC3, PCM bleibt PCM (als WAV), AAC bleibt AAC, MP3 bleibt MP3.

![Audio – Quelle geladen, 24 → 25 fps gewählt](Bilder/05_audio.png)

*Audio – Quelle geladen, 24 → 25 fps gewählt*

### Bedienung

- Film oder reine Tonspur in das Feld ziehen (MKV, M2TS, TS, MP4, DTS, DTS-HD, AC3, E-AC3, PCM/WAV, AAC, MP3/MP2 u. a.).
- 🔧 **Fehler „tsMuxeR konnte die Tonspur nicht demuxen (Rückgabewert 3)“ behoben**: Er trat bei Audio und Sync auf, wenn Ordner- und Dateiname zusammen sehr lang waren (Windows-Grenze 259 Zeichen). Die Zwischendateien kommen dann automatisch in einen kürzeren Ordner.
- 🆕 Eine **Blu-ray** (ISO oder BDMV-Ordner) geht ebenso: Alle Tonspuren erscheinen mit Sprache. Die neue Tonspur liegt dann neben der ISO bzw. dem Disc-Ordner.
- **Tonspur** wählen. Unter „Erkannt“ steht das Format und die Bildrate des Videos.
- **Ton läuft mit (FPS)**: Die Bildrate des Videos wird vorgeschlagen. Läuft der Ton anders (z. B. wenn nur die Tonspur vorliegt), von Hand wählen.
- **Ziel-FPS** wählen. Daneben steht die Tempoänderung in Prozent.
- **Kanal-Schema**: nur für DTS; „Automatisch (wie Quelle)“ passt fast immer. Möglich sind 1.0, 2.0, 5.0, 5.1, 7.0 und 7.1.
- **Zieldatei**: Standard ist neben der Quelldatei, der Name enthält Spur, Sprache und Ziel-FPS.
- **Temp-Ordner**: leer bedeutet Ordner der Zieldatei. Hier braucht es Platz für etwa das Drei- bis Vierfache der Tonspur.
- **Umwandeln** startet. Mit „Temporäre Dateien nach Abschluss löschen“ wird danach aufgeräumt; ohne Haken bleiben sie zur Fehlersuche erhalten.

![Audio – fertig umgewandelt](Bilder/06_audio_fertig.png)

*Audio – fertig umgewandelt*

### Was geht

- DTS, DTS-HD Master Audio, AC3, E-AC3, PCM/WAV, AAC und MP3/MP2.
- Bildraten 23,976 · 24 · 25 · 29,97 · 30 fps, in jede Richtung.
- Umlaute und Sonderzeichen im Pfad: Das Programm umgeht sie selbst (die DTS-Werkzeuge vertragen sie nicht).
- Ist die Ziel-FPS gleich der Quell-FPS, wird die Spur ohne Neukodierung übernommen.
- **AVI-Dateien** (z. B. DVD-Rips mit AC3): Die Tonspur wird über ffmpeg herausgelöst. tsMuxeR kann AVI nicht lesen und wird dafür nicht verwendet. Das gilt genauso für AVI-Quellen auf der Seite Sync.
- **DTS-Spuren mit Höhenkanälen (5.1.2)**: Manche DTS-HD-Spuren (z. B. DTS-HD HRA, laut eac3to „7.1 (unusual layout)“) haben statt der hinteren Surround-Kanäle zwei Höhenkanäle vorn (Lh/Rh). Damit die Wandlung nicht mit „Kanal Lsr fehlt für Layout 7.1“ abbricht, prüft das Programm jede Tonspur schon bei der Analyse zusätzlich mit ffprobe, zeigt das echte Layout in der Spurliste an („laut ffprobe 5.1.2 mit Höhenkanälen“) und kodiert wieder als 5.1.2: Die acht Kanäle der DTS-HD-MA-Spur sind pegelgleich mit dem Original. Nur für den 5.1-DTS-Core, den ältere Geräte ohne DTS-HD abspielen, werden Lh/Rh mit −3 dB in L/R gemischt, damit dort nichts fehlt. Das gilt auf der Audio-Seite, im Sync und in den Stapelverarbeitungen.

### Was nicht geht

- **TrueHD (auch mit Atmos)** wird nicht unterstützt.
- **DTS und DTS-HD MA** nur mit installierter DTS-HD Master Audio Suite. Die Surround Audio Suite kann nur DTS-Core erzeugen, kein DTS-HD MA.
- **DTS-HD High Resolution** kann die Suite nicht erzeugen – daraus wird DTS-HD Master Audio.
- **Atmos in E-AC3 (JOC)**: Die Objekte gehen beim Neukodieren verloren, das Kanalbett bleibt erhalten.
- AC3, E-AC3, AAC und MP3 werden neu kodiert (mit der Bitrate der Quelle, AC3 höchstens 640 kbps). Das ist verlustbehaftet, aber bei gleicher Bitrate kaum hörbar.

## Sync

Der Bereich Sync gleicht zwei Fassungen eines Films ab und baut Tonspuren und auf Wunsch Untertitel der einen Fassung passend zum Bild der anderen ein. Beispiel: Die Blu-ray hat das bessere Bild, die DVD eine zusätzliche Tonspur – das Ergebnis ist die Blu-ray mit der Tonspur der DVD, exakt synchron.

![Sync – links das Ziel, rechts die Quelle, darunter Spurauswahl und Untertitel (hier mit hinzugefügter Untertiteldatei)](Bilder/07_sync_geladen.png)

*Sync – links das Ziel, rechts die Quelle, darunter Spurauswahl und Untertitel (hier mit hinzugefügter Untertiteldatei)*

### Die beiden Felder

- **Ziel – Bild bleibt** (links): Film, dessen Bild behalten wird, z. B. Blu-ray oder HDTV-Aufnahme. Das Bild wird nie verändert.
- **Quelle – Ton wird übernommen** (rechts): Film, dessen Tonspur übernommen wird, z. B. ein DVD-Rip in anderer Sprache. Die Quelle darf auch eine **reine Tonspur-Datei** sein (z. B. .ec3, .mlp/.thd mit TrueHD/Atmos, .ac3, .dts, .mka, .flac, .wav). Das Feld zeigt dann „Reine Tonspur-Datei (kein Bild)“ und die Dauer.
- **Rohes TrueHD (.thd, .mlp, .thd+ac3 mit eingebettetem AC3)**: ffprobe erkennt solche Dateien nicht sicher (falsches Format, keine Laufzeit). Das Programm packt die Datei deshalb automatisch und verlustfrei mit mkvmerge in eine MKA um und arbeitet mit dieser weiter; im Feld steht währenddessen der Fortschritt, danach „(als MKA zwischengespeichert)“. Die MKA liegt im eingestellten Temp-Ordner, sonst neben der Tonspur, und wird beim Beenden gelöscht, wenn „Temporäre Dateien löschen“ an ist. Bei 4–5 GB dauert das etwa eine Minute.

![Sync – eine rohe TrueHD-Datei (.thd) als Quelle: Sie wird gerade verlustfrei in eine MKA umgepackt, der Fortschritt steht im Feld](Bilder/18_sync_truehd_umwandlung.png)

*Sync – eine rohe TrueHD-Datei (.thd) als Quelle: Sie wird gerade verlustfrei in eine MKA umgepackt, der Fortschritt steht im Feld*

![Sync – eine reine TrueHD-Spur als Quelle, fertig analysiert: Bei reinem Versatz wird sie ohne Wandlung übernommen, auch Atmos bleibt so erhalten](Bilder/19_sync_truehd.png)

*Sync – eine reine TrueHD-Spur als Quelle, fertig analysiert: Bei reinem Versatz wird sie ohne Wandlung übernommen, auch Atmos bleibt so erhalten*

- **Schnelles Zusammenführen mit Nachmessen**: Das Muxen selbst läuft wie in MKVToolNix (mkvmerge, ohne Wandlung). Beim anschließenden Nachmessen wird der Ton des Ziels aus der Analyse wiederverwendet und die fertige Datei nur an 24 gleichmäßig verteilten Stellen angesprungen; reicht das nicht für eine sichere Aussage, wird doch die ganze Spur gelesen. Bei einem 50-GB-Film dauert das etwa 17 s.

Die Sprache spielt beim Vergleich keine Rolle: Verglichen werden Szenenwechsel im Bild und Musik/Geräusche im Ton.

> [!NOTE]
> Bei einer reinen Tonspur-Datei gibt es kein Bild zum Vergleichen. Dann entscheidet allein die Schnellprüfung über den Ton (siehe „Analysieren“). Findet sie keinen passenden Versatz, meldet das Programm das und bittet, als Quelle einen Film mit Bild zu verwenden.

Ziel und Quelle lassen sich per Drag & Drop oder Klick wählen. Angeboten werden alle üblichen Film- und Tonformate (MKV, MP4, M2TS, TS, AVI, MPG, VOB, WMV, WebM … sowie die Tonformate oben).

🆕 Als Quelle geht auch eine **Blu-ray oder UHD-Blu-ray** (ISO oder BDMV-Ordner): Tonspuren und Untertitel (PGS) der Disc erscheinen mit ihrer Sprache in den Listen.

### Spurauswahl

Unter jedem Feld steht die passende Spalte – links alles zum Ziel, rechts alles zur Quelle:

- **Ton … (Vergleich)**: die Tonspur, mit der der Feinabgleich gemacht wird. Am besten eine Spur mit ähnlicher Mischung (z. B. beide 2.0 oder beide 5.1). Hat das Ziel mehrere Tonspuren, ist der **Originalton der Disc** die sicherste Wahl – nachträglich angelegte Synchronspuren (z. B. „AC3D“ in Release-Namen) sind manchmal selbst um einige Bilder versetzt.
- **Aus dem Ziel behalten**: welche Tonspuren des Ziels unverändert in die neue Datei kommen.
- **Aus der Quelle übernehmen**: welche Tonspuren der Quelle angepasst und eingebaut werden. Der gefundene Versatz bzw. die Anpassung gilt für alle angehakten Spuren.
- **Markierte Spur – Sprache / Name der Spur**: Spur in der Liste anklicken, dann Sprache (ISO-Kürzel wie ger, eng, fre) und Namen ändern. Das geht für die Spuren der Quelle und auch für die behaltenen Spuren des Ziels.
- **Untertitel des Ziels behalten (unverändert)**: Liste aller Untertitel des Ziels. Standardmäßig sind alle angehakt; was abgehakt wird, fehlt in der neuen Datei.
- **Untertitel der Quelle oder aus Dateien übernehmen**: Standardmäßig keiner der Quelle. Angehakte Untertitel werden genau wie der Ton angepasst – Versatz, Geschwindigkeit und bei Schnittunterschieden auch die einzelnen Zeitstempel (Einträge in Szenen, die dem Ziel fehlen, entfallen). Sprache, Name und „erzwungen“ werden aus der Quelle übernommen; als Standard markiert wird ein übernommener Untertitel nur, wenn das Ziel keine Untertitel behält.
- **Untertitel umbenennen**: Rechts neben beiden Untertitellisten stehen **Sprache** und **Name der Spur** – die Felder sind in der Mitte geteilt, links bleibt der Anzeigename lesbar. Untertitel in der Liste anklicken, dann Sprache (ISO-Kürzel) und Namen ändern. Das geht für behaltene Untertitel des Ziels, Untertitel der Quelle und hinzugefügte Untertiteldateien. Ein geleertes Namensfeld ergibt eine Spur ohne Namen. Beim Ziel werden nur geänderte Spuren angefasst.
- **An- und Abwählen nur über das Kästchen**: In allen Spur- und Sprachlisten (Sync und Stapelverarbeitung) schaltet nur ein Klick auf das Kästchen (oder die Leertaste) eine Spur an oder ab. Ein Klick auf den Namen markiert die Spur nur – z. B. um sie umzubenennen –, ohne sie abzuwählen.
- **Alle abwählen / Alle auswählen**: Unter Sprache und Name jeder Untertitelliste steht ein Knopf, der alle Untertitel auf einen Klick abwählt (sind keine angehakt, wählt er alle aus). Die Untertitellisten sind höher als zuvor, so viel wie in der Stapelverarbeitung.

### Untertiteldateien (extern)

Neben den Untertiteln in der Quelle lassen sich auch einzelne Untertiteldateien einbauen:

- **Untertiteldatei hinzufügen** öffnet die Dateiauswahl (mehrere Dateien auf einmal möglich). Dateien lassen sich auch direkt auf die Liste ziehen; andere Dateien werden dabei ignoriert.
- Möglich sind **SRT, ASS/SSA, WebVTT, PGS (.sup)** und **VobSub (.idx mit zugehöriger .sub)**.
- Die Dateien stehen angehakt in der Liste, z. B. „Datei: Film.ger.forced.srt [ger] (erzwungen)“. **Sprache** und **erzwungen** liest das Programm aus dem Dateinamen: Sprachkürzel wie ger/deu/de/german, eng/en … sowie forced/erzwungen; SDH/CC/HI wird zum Namen „SDH“. Ohne Kennung bleibt die Sprache „und“ (unbestimmt).
- **Entfernen** nimmt die markierte Datei wieder aus der Liste. Untertitel der Quelldatei selbst lassen sich nur abhaken.
- **Untertiteldateien passen schon zum Ziel**: Ist der Haken gesetzt, werden die Dateien mit ihren Zeiten unverändert übernommen. Ohne Haken gelten ihre Zeiten als passend zur **Quelle** und werden wie der Ton angepasst (Versatz, Geschwindigkeit, Abschnitte).
- Textuntertitel, die nicht in UTF-8 gespeichert sind (ältere ANSI-Dateien mit Umlauten), werden automatisch richtig gelesen.
- Die Dateien bleiben in der Liste, auch wenn die Quelle gewechselt wird.

### Optionen

- **Erste neue Tonspur als Standard** – die erste übernommene Spur wird zur Standardspur. Ohne Haken bleibt die Standardspur des Ziels.
- **Reihenfolge der Spuren**: Die Standard-Tonspur steht in der neuen Datei immer an erster Stelle. Bei den Untertiteln kommen zuerst alle erzwungenen (Forced), danach alle vollständigen. Das gilt auch in der Stapelverarbeitung.
- **Ergebnis nachmessen** – nach dem Zusammenführen wird jede neue Spur noch einmal gegen das Ziel gemessen (an 24 Stichproben, der Ton des Ziels kommt aus der Analyse). Bleibt eine Abweichung von 8 ms oder mehr, wird sie korrigiert und neu gemuxt. Bewusst hingenommene Abweichungen (siehe „Abweichung hinnehmen“) zählen dabei nicht.
- **Temporäre Dateien löschen**.
- **Immer vollständig analysieren (mit Bildvergleich)** – überspringt die Schnellprüfung und vergleicht immer auch das Bild (siehe unten). Dabei wird immer alles genau ausgeglichen, die Einstellung „Abweichung hinnehmen“ gilt dann nicht. Normalerweise nicht nötig.
- 🆕 **Abweichung hinnehmen** – legt fest, welche kleinen Abweichungen nicht ausgeglichen werden. Reicht damit ein fester Versatz für den ganzen Film, wird der Ton nur verschoben: keine Schnitte, keine Neukodierung. Echte Schnittunterschiede werden weiterhin ausgeglichen.
  - **Genau**: gleicht jede gemessene Abweichung aus, auch wenige Millisekunden.
  - **Normal** (Standard): Der Ton darf höchstens 40 ms zu früh oder 60 ms zu spät liegen. Das gilt nach der Rundfunknorm EBU R37 als unauffällig.
  - **Großzügig**: höchstens 60 ms zu früh oder 90 ms zu spät. Das kann bei genauem Hinsehen auffallen.
  - **Nachfrage nach der Analyse**: Wurden kleine Abweichungen gefunden, fragt das Programm, wie es weitergeht. **Wie ermittelt muxen** verschiebt den Ton nur und startet das Zusammenführen. **Tiefe Bildanalyse** vergleicht zusätzlich das Bild und gleicht danach alles ohne Toleranz aus, auch mit Schnitten. Lief der Bildvergleich schon, heißt der Knopf **Genau ausgleichen** und wirkt sofort.
  - Die Einstellung lässt sich auch nach der Analyse umstellen. In der Stapelverarbeitung gilt sie ebenfalls, dort ohne Nachfrage.
- **Bild des Ziels auf die Bildrate der Quelle bringen (z. B. für TrueHD/Atmos)** – nur nach einer Analyse mit Bildraten-Unterschied und ohne Schnittunterschiede wählbar. Das Bild des Ziels wird **ohne Neukodierung** (nur Zeitstempel) auf die Bildrate der Quelle umgestellt, z. B. 23,976 → 24 fps. Dann wird der Ton der Quelle nur verschoben, also auch **TrueHD/Atmos unverändert übernommen**. Die behaltenen Tonspuren des Ziels werden dafür umgerechnet (Tonhöhe bleibt), Untertitel und Kapitel des Ziels zeitlich angepasst. Die Option wird nach der Analyse automatisch angehakt, wenn eine angehakte Tonspur der Quelle nicht umgerechnet werden kann.
- **Neue MKV**: Speicherort der fertigen Datei (Standard: „&lt;Ziel&gt;.sync.mkv“ neben dem Ziel).

### Analysieren

**Analysieren** arbeitet in zwei Stufen:

- **Schnellprüfung über den Ton**: Beide Tonspuren werden gelesen und verglichen, auch für die üblichen Geschwindigkeiten (23,976 · 24 · 25 · 29,97 · 30 fps). Passt **ein fester Versatz über die ganze Laufzeit**, ist die Analyse fertig – der zeitaufwendige Bildvergleich entfällt. Das Protokoll meldet dann „Schnellprüfung: … Bildvergleich nicht nötig“.
- **Vollständige Analyse mit Bildvergleich**: Nur wenn die Schnellprüfung keinen durchgehend gleichen Versatz findet (Schnittunterschiede, ungewöhnliche Geschwindigkeit, zu wenig vergleichbarer Ton, Film kürzer als 10 Minuten), werden zusätzlich die Szenenwechsel beider Fassungen gelesen und zugeordnet.

Das Ergebnis zeigt Geschwindigkeitsunterschied (z. B. PAL-Beschleunigung 25 → 24 fps), Versatz am Anfang und gegebenenfalls Schnittunterschiede (fehlende oder zusätzliche Szenen) mit Zeitangaben.

- **Abschnitte ohne vergleichbaren Ton**: Passen alle Tonmessungen zum selben Versatz, ist der Ton aber an einzelnen Stellen länger als 2,5 Minuten nicht vergleichbar (leise Szene, andere Musik), prüft das Programm nur diese Abschnitte im Bild: Die Szenenwechsel dort müssen in beiden Fassungen mit demselben Versatz zusammenpassen. Ein kompletter Bildvergleich ist dann nicht nötig, das Protokoll nennt die geprüften Abschnitte. Nur wenn das Bild dort nicht passt oder es zu wenige Szenenwechsel gibt, folgt die vollständige Analyse, und das Protokoll nennt den Grund.
- **Kein Versatz**: Liegt der Ton der Quelle schon passend (unter 1 ms), steht im Ergebnis „Versatz: keiner“, und die Spuren werden ohne Verschiebung übernommen.
- **Kleine Sprünge**: Unterscheiden sich zwei Fassungen nur an einzelnen Stellen um ein, zwei Bilder (bis etwa 0,3 s), erkennt schon die Schnellprüfung das abschnittsweise: Jeder Abschnitt bekommt seinen eigenen festen Versatz, ein Bildvergleich ist auch dann nicht nötig. Sprünge unter 0,2 s im Bild allein (doppelte oder fehlende Einzelbilder einer Datei) werden nicht als Schnitt gewertet, solange der Ton durchläuft.
- 🔧 **Einzelner kleiner Tonsprung**: Ein einzelner kleiner Tonsprung wurde bei der Analyse mit Bildvergleich manchmal als winzige Tempoabweichung gedeutet. Er wird jetzt als Sprung erkannt und an der richtigen Stelle ausgeglichen.
- **Schnittunterschied oder Tonsprung**: Springt der Versatz auch im Bild, heißt die Stelle im Ergebnis **Schnittunterschied**. Zeigt sich der Sprung nur im Ton, heißt sie **Tonsprung** – nach der Schnellprüfung mit dem Zusatz „Nur im Ton gemessen“, nach der vollständigen Analyse mit „Das Bild beider Fassungen läuft hier ohne Sprung durch“. Im zweiten Fall warnt das Ergebnis mit **ACHTUNG**: Dann ist eine der beiden verglichenen Tonspuren an diesen Stellen gegenüber ihrem eigenen Bild versetzt. Abhilfe: die Analyse mit einer anderen Spur als „Ton des Ziels (Vergleich)“ wiederholen. Verschwinden die Sprünge, lag der Fehler im bisherigen Vergleichston, und der Ton der Quelle braucht dort keinen Schnitt.
- **Gleich schnell trotz verschiedener Bildrate**: Manche Fassungen wurden durch zusätzliche Doppelbilder auf eine andere Bildrate gebracht, z. B. von 23,976 auf 24 fps (etwa jedes 1001. Bild doppelt), ohne schneller zu werden. Das Ergebnis meldet dann „Hinweis Bildrate: … tatsächlich laufen beide gleich schnell“. Eine Tempo- oder Bildratenänderung ist dann **nicht** nötig – das Ziel auf die andere Bildrate umzustellen, würde den Ton im Lauf des Films auseinanderlaufen lassen (bei 24 gegen 23,976 fps etwa 6 s in 100 Minuten).

> [!NOTE]
> Die Schnellprüfung verlangt, dass über die ganze Laufzeit mindestens 90 % der Messungen auf ±40 ms zum selben Versatz passen und dass Abschnitte ohne vergleichbaren Ton (über 2,5 Minuten) im Bild bestätigt werden. Ein Schnittunterschied in den letzten ein, zwei Minuten kann dabei durchrutschen – wer sicher gehen will, hakt „Immer vollständig analysieren“ an.

![Schnellprüfung über den Ton: PAL-Geschwindigkeit und Versatz erkannt, ohne Bildvergleich](Bilder/08_sync_analyse.png)

*Schnellprüfung über den Ton: PAL-Geschwindigkeit und Versatz erkannt, ohne Bildvergleich*

### Anpassen & zusammenführen

- **Nur Versatz** (gleiche Geschwindigkeit, keine Schnitte): Die Tonspuren werden **ohne Wandlung** nur verschoben – auch TrueHD/Atmos bleibt unverändert.
- **Geschwindigkeit oder Schnitte verschieden**: Die angehakten Spuren werden mit dem Audio-Teil des Programms umgerechnet (Tonhöhe bleibt), Abschnitte werden passend geschnitten bzw. mit Stille aufgefüllt. An jedem Übergang wird der Ton 10 ms aus- und eingeblendet, damit es nicht knackt.
- **Schnittstellen-Protokoll**: Wurde der Ton an Übergängen bearbeitet, legt das Programm neben die fertige Datei eine Textdatei „&lt;Name&gt; - Schnittstellen.txt“ mit allen Übergängen und Zeiten. Am Ende erscheint ein Hinweis, die Stellen anzuhören (jeweils einige Sekunden vor dem Übergang starten). Im Protokoll stehen diese Meldungen in **Violett**.
- **TrueHD** lässt sich nicht umrechnen. Ist eine TrueHD-Spur angehakt, nimmt das Programm automatisch eine umrechenbare Spur derselben Sprache aus der Quelle (bevorzugt DTS, dann PCM, E-AC3, AC3, AAC), passt sie an und übernimmt sie stattdessen. Unterscheidet sich nur die Bildrate (ohne Schnitte), ist die bessere Lösung die Option „Bild des Ziels auf die Bildrate der Quelle bringen“: Dann bleibt TrueHD/Atmos erhalten. Weicht die Geschwindigkeit nur minimal ab (unter 0,005 %, z. B. leicht unterschiedlich gemasterte Fassungen), wird TrueHD ohne Wandlung nur verschoben; der Bezugspunkt ist die Filmmitte, die größte Abweichung am Anfang und Ende steht im Protokoll.
- **TrueHD/Atmos und Sprünge im Versatz** (gleiche Geschwindigkeit, aber abschnittsweise anderer Versatz): Umrechnen geht nicht, und ein Teilen ohne Neukodierung kann an den Übergängen hörbar stottern oder knacksen. Deshalb fragt das Programm vor dem Zusammenführen nach. Erst mit dem Haken „Ich habe verstanden und möchte die Spur auf eigene Gefahr teilen lassen“ wird **Trotzdem durchführen** freigegeben: Die Spur wird dann an den Sprungstellen ohne Neukodierung geteilt und lückenlos neu zusammengesetzt (ein kurzes Stück Ton wird wiederholt bzw. übersprungen). Das Schnittstellen-Protokoll nennt alle Übergänge – bitte dort anhören. Sicherer ist, statt TrueHD eine umrechenbare Spur der Quelle zu nehmen (z. B. DTS-HD MA, DTS, E-AC3, AC3).
- Gemuxt wird mit MKVToolNix. Die Verarbeitung **stoppt immer am Ende der Videospur**, damit überstehender Ton keine Probleme auf Abspielgeräten macht.
- **Untertitel der Quelle und Untertiteldateien**: Ohne Schnittunterschiede werden die Zeiten beim Muxen umgerechnet – das geht mit jedem Format (SRT, ASS, PGS, VobSub, DVB …). Bei Schnittunterschieden wird der Untertitel herausgelöst und jeder Zeitstempel einzeln umgerechnet; das geht mit SRT, ASS/SSA, WebVTT, PGS (Blu-ray) und VobSub (DVD).

### Grenzen

- Für die vollständige Analyse braucht es genügend **Szenenwechsel** in beiden Fassungen. Sehr kurze Ausschnitte oder Filme mit kaum Schnitten lassen sich dann nicht abgleichen. (Die Schnellprüfung über den Ton braucht keine Szenenwechsel, aber mindestens 10 Minuten Laufzeit.)
- Ist der Ton nicht vergleichbar (z. B. völlig andere Mischung), wird der Versatz nur aus dem Bild bestimmt – das ist auf etwa ein Bild genau.
- Für DTS-Spuren mit Geschwindigkeitsänderung wird die DTS-HD Master Audio Suite gebraucht.
- TrueHD/Atmos lässt sich ohne Risiko nur übernehmen, wenn sich die Fassungen höchstens in Versatz und Bildrate unterscheiden (Bildrate über die Option oben). Bei Sprüngen im Versatz nur auf eigene Gefahr (siehe oben), bei Geschwindigkeits- und Schnittunterschieden zugleich gar nicht.
- Untertitel in anderen Formaten (z. B. DVB) werden bei Schnittunterschieden ausgelassen; das Protokoll sagt das.
- Eine reine Tonspur-Datei als Quelle braucht mindestens 10 Minuten Laufzeit und gut vergleichbaren Ton, weil es kein Bild zum Abgleichen gibt.

## Stapelverarbeitung

DV/HDR Injection, Audio-Wandlung und Sync lassen sich für ganze Ordner nacheinander ausführen – etwa für eine komplette Serienstaffel über Nacht. Der Knopf **Stapelverarbeitung** auf der jeweiligen Seite öffnet ein eigenes Fenster. Es arbeitet unabhängig von der Hauptseite; mehrere Stapel-Fenster können gleichzeitig offen sein.

### Gemeinsame Bedienung

- **Ordner** werden über **Wählen …** festgelegt oder einfach aus dem Explorer auf das Feld bzw. die Beschriftung gezogen (das Feld färbt sich dabei blau). Wird eine Datei hineingezogen, gilt ihr Ordner.
- **Unterordner einbeziehen** durchsucht auch alle Unterordner.
- **Dateien lesen & zuordnen** liest alle Dateien und ordnet sie einander zu: bei **Serien** über die Episodenkennung (S01E01, S01E02 …, auch S1E2 oder Doppelfolgen wie S02E05E06), bei **Filmen** über den Namen bis einschließlich Jahr, z. B. „Verrückte Weihnachten (2004)“. Groß-/Kleinschreibung, Punkte, Bindestriche und Umlaute (ü = ue) spielen keine Rolle. Ein Alternativtitel nach „aka“ zählt ebenfalls („Verrückte Weihnachten aka Christmas with the Kranks (2004)“ passt zu beiden Titeln). Dateien ohne Kennung oder ohne Partner werden aufgelistet und übersprungen.
- Berücksichtigt werden dieselben Dateiformate wie auf der jeweiligen Einzelseite.
- **Vorhandene Ergebnisse überspringen**: Liegt die Ausgabedatei schon vor, wird das Paar ausgelassen – praktisch, wenn ein Stapel abgebrochen und neu gestartet wird.
- **Stapel starten** arbeitet die Liste nacheinander ab; die Spalte „Status“ zeigt den Stand je Datei (grün fertig, rot Fehler, violett mit Schnittstellen). Ein Fehler bei einer Datei hält den Stapel nicht an. **Abbrechen** bricht den laufenden Auftrag ab und beendet den Stapel.
- **Protokoll-Fenster beim Start öffnen** und **Protokoll-Datei speichern** (im Ausgabeordner) sind vorbelegt; der Knopf **Protokoll** öffnet das Fenster jederzeit.

### DV/HDR Injection im Stapel

![DV/HDR Injection – Stapelverarbeitung mit drei Filmen](Bilder/15_injection_stapel.png)

*DV/HDR Injection – Stapelverarbeitung mit drei Filmen*

- Ordner für **Zielfilme**, **Dolby-Vision-Quellen** (Filme mit Dolby Vision, DV-Ebenen .hevc oder RPU-Dateien .bin) und **HDR-Quellen**; Dolby-Vision- und HDR-Ordner sind jeweils optional.
- **HDR-Quelle**: HDR10/HDR10+ aus dem Ordner „HDR-Quellen“ (was dort fehlt, kommt aus der Dolby-Vision-Quelle), nur aus der Dolby-Vision-Quelle oder gar nicht übernehmen (nur Dolby Vision).
- **Vorhandene Daten ersetzen** und **Ziel ist HDR10, auch ohne Kennzeichnung** wirken wie auf der Einzelseite.
- Jede Datei wird wie mit „Muxen“ geprüft und eingesetzt. Automatisch angepasst wird alles, was sich anpassen lässt: Versatz (z. B. anderer Vorspann), abweichende Bildanzahl und anders beschnittene Balken. Was sich nicht anpassen lässt (andere Fassung, anderer Bildausschnitt, falsches Format), wird nicht eingesetzt und rot im Protokoll vermerkt.
- Ergebnis: „&lt;Zielfilm&gt;.Rendered.mkv“ im Ordner des Zielfilms oder im Ausgabeordner.

### Audio-Wandlung im Stapel

![Audio-FPS-Wandlung – Stapelverarbeitung](Bilder/16_audio_stapel.png)

*Audio-FPS-Wandlung – Stapelverarbeitung*

- Ordner mit **Filmen oder Tonspuren** und ein **Ausgabeordner** (oder „Neben der Quelldatei speichern“).
- **Tonspuren wandeln – Sprachen**: welche Sprachen gewandelt werden. Ohne „Alle Spuren je Sprache“ wird je Sprache nur die erste Spur genommen.
- **Ton läuft mit (FPS)**: „Aus dem Video erkennen“ oder fest vorgeben; für **reine Tonspuren (ohne Video)** gilt die eigene Angabe daneben. Dazu die **Ziel-FPS**.
- Ergebnis: „&lt;Quelle&gt;.track&lt;Nr&gt;.&lt;Sprache&gt;.&lt;fps&gt;fps.&lt;Format&gt;“ – Tonhöhe und Format bleiben erhalten wie auf der Einzelseite.

### Sync im Stapel (Serien und mehrere Filme)

![Sync – Stapelverarbeitung: Zuordnung über S01E01, Untertitelordner, Sprachen für Ton und Untertitel](Bilder/14_sync_stapel.png)

*Sync – Stapelverarbeitung: Zuordnung über S01E01, Untertitelordner, Sprachen für Ton und Untertitel*

- **Ziele (Bild bleibt)**, **Quellen (Ton/Untertitel)**, **Untertitel (optional)** und **Ausgabe**: je ein eigener Ordner. Als Quellen zählen Filme und auch **reine Tonspur-Dateien** (z. B. .ec3, .mlp, .thd, .dts, .ac3, .mka).
- **Untertitelordner** (optional): Untertiteldateien (SRT, ASS/SSA, WebVTT, PGS .sup, VobSub .idx/.sub) werden wie die Filme über S01E01 bzw. Name + Jahr zugeordnet; Sprache und „erzwungen“ kommen aus dem Dateinamen (z. B. „Serie S01E01.ger.forced.srt“). In der Spalte „Quelle“ steht dann z. B. „+ 1 UT (ger forced)“. Nicht zuordenbare Dateien nennt das Protokoll.
- Danach stehen die **Sprachen** zur Auswahl (mit Anzahl der Dateien): links die **Tonspuren der Quelle**, in der Mitte – mit „Untertitel übernehmen (Quelle und Untertitelordner)“ – die **Untertitel der Quelle** samt Untertiteldateien. Bei Untertiteln lässt sich wählen: **nur erzwungene (Forced)**, **nur vollständige** oder **alle**.
- **Untertitel aus dem Ordner passen schon zum Ziel**: wie auf der Einzelseite – sonst werden ihre Zeiten wie der Ton der Quelle angepasst.
- Rechts **Untertitel des Ziels behalten – Sprachen**: Nicht angehakte Sprachen werden aus dem Ergebnis entfernt.
- **Untertitel benennen**: Neben den Untertitelsprachen der Quelle und des Ziels stehen je zwei Felder, **Name vollständige** und **Name erzwungene**. Sprache in der Liste anklicken und den Namen eintragen – er gilt für alle Untertitel dieser Sprache und Art im ganzen Stapel (z. B. „Deutsch“ und „Deutsch Forced“). Leeres Feld = der Name aus der Datei bleibt.
- Unter den Namensfeldern steht wie auf der Einzelseite **Alle abwählen / Alle auswählen**; an- und abgewählt wird nur über das Kästchen, ein Klick auf die Sprache markiert sie nur zum Benennen.
- „Tonspuren des Ziels behalten“ und „Erste neue Tonspur als Standard“ sind vorbelegt.
- Jedes Paar wird wie auf der Sync-Seite analysiert (erst Schnellprüfung über den Ton, Bildvergleich nur bei Bedarf), angepasst, zusammengeführt und nachgemessen. Ergebnis: „&lt;Ziel&gt;.sync.mkv“ im Ausgabeordner.
- **Bei TrueHD/Atmos und anderer Bildrate: Bild des Ziels umstellen** (vorbelegt): Unterscheidet sich nur die Bildrate, wird das Bild des Ziels umgestellt, damit TrueHD/Atmos unverändert bleibt.
- **TrueHD/Atmos bei Sprüngen trotzdem teilen (auf eigene Gefahr)**: Ohne diesen Haken wird ein Paar mit TrueHD/Atmos und Sprüngen im Versatz nicht bearbeitet und mit Erklärung als Fehler gemeldet; der Stapel läuft weiter. Mit Haken (nach einer Rückfrage) wird die Spur wie auf der Einzelseite an den Sprungstellen geteilt; für jede so bearbeitete Datei entsteht ein Schnittstellen-Protokoll, und im Stapel-Protokoll stehen die Stellen in Violett.

### Protokoll-Fenster

![Protokoll-Fenster: Aufträge oben, Meldungen mit Filter darunter](Bilder/17_protokoll.png)

*Protokoll-Fenster: Aufträge oben, Meldungen mit Filter darunter*

- Oben stehen alle **Aufträge** mit Nummer, Status, Dauer und Anzahl der Warnungen/Fehler. Ein Klick auf einen Auftrag zeigt nur dessen Meldungen; **Alle Aufträge** zeigt wieder alles.
- **Anzeigen**: Infos, Erfolgreich (grün), Warnungen (gelb), Fehler (rot) und Schnittstellen (violett) lassen sich einzeln ein- und ausblenden, ebenso die Uhrzeit. Dazu „Nur Aufträge mit Warnungen/Fehlern“ und „Nur Aufträge mit Schnittstellen“.
- Die Zeile darüber fasst zusammen: Anzahl der Aufträge, fertig (davon mit Schnittstellen), mit Fehler, Warnungen.
- **Exportieren …** speichert genau das, was gerade angezeigt wird, als .log- oder .txt-Datei – mit Kopf, gewähltem Filter und Auftragsübersicht.

## Hinweise und häufige Meldungen

| Meldung | Bedeutung / Abhilfe |
| --- | --- |
| Nichts zu tun: alle Daten sind im Ziel schon vorhanden | Das Ziel hat die Daten bereits. Zum Austausch „Vorhandene Daten ersetzen“ setzen. |
| Der Zielfilm trägt keinerlei HDR-Kennzeichnung | Ist das Bild sicher HDR10/PQ, „Ziel ist HDR10, auch ohne Kennzeichnung“ setzen. Sonst ist der Film als Ziel ungeeignet. |
| HINWEIS: Die schwarzen Balken (bzw. das Seitenverhältnis) sind verschieden … Die Prüfung ist trotzdem bestanden | Kein Fehler: Ziel und Quelle zeigen dasselbe Bild, nur anders beschnitten. Der Dolby-Vision-Bildbereich wird automatisch auf das Ziel umgerechnet; es ist nichts zu tun. |
| Schnitt stimmt nicht / Bildinhalt stimmt nicht überein | Andere Schnittfassung oder anderer Film. Mit diesem Paar ist keine Übernahme möglich. |
| Zu wenig Platz im Zielordner | Anderen Zielordner wählen; gebraucht wird etwa das Dreifache des Zielfilms. |
| Die DTS-HD Master Audio Suite wurde nicht gefunden | Unter „Werkzeuge“ den Ordner mit DtsJobQueue.exe angeben. |
| Zu wenige Szenenwechsel erkannt | Sync: Die Filme sind zu kurz oder zu gleichförmig für einen Abgleich. |
| ACHTUNG: … Tonsprünge zeigen sich nur im Ton | Sync: Das Bild beider Fassungen läuft an diesen Stellen ohne Sprung durch, eine der verglichenen Tonspuren ist dort versetzt. Analyse mit einer anderen Vergleichsspur des Ziels wiederholen, am besten mit dem Originalton. |
| Hinweis Bildrate: … tatsächlich laufen beide gleich schnell | Sync: Eine Fassung wurde mit Doppelbildern auf eine andere Bildrate gebracht. Keine Tempo- oder Bildratenänderung nötig. |

### Einstellungen und Dateien

- Einstellungen und Werkzeugpfade liegen in **%LOCALAPPDATA%\DV HDR Audio-Videotool** (z. B. pfade.txt). Ältere Versionen nutzten „HybridMux“; dieser Ordner wird beim ersten Start automatisch übernommen.
- Die Ausgangsdateien werden nie verändert. Neue Dateien: „.Rendered.mkv“ (DV/HDR Injection), „.sync.mkv“ (Sync), bei Audio eine neue Tonspurdatei.

### Kommandozeile

Für eigene Skripte gibt es Kommandozeilen-Aufrufe der Bereiche, z. B.:

- `--cli Ziel DV-Quelle|- HDR-Quelle|- Ausgabeordner [check] [replace] [pq] [dvonly]` – DV/HDR Injection
- `--analyze Pfad … [--voll] [--threads n] [--log Datei]` – Analyzer
- `--sync-cli Ziel Quelle [--plan] [--full] [--take 1,2] [--subs 1,2] [--keepsubs 1|0] [--vidfps] [--force] [--merge Ausgabe.mkv]` – Sync
- `--tools` und `--updates` – Werkzeuge und Updates anzeigen
