# MusicSoftwareTest

Browser-Music-Box im Retro-Pixelart-Stil. Komplette App in einer einzigen Datei (`index.html`), kein Build, keine Dependencies — einfach im Browser öffnen. Beim ersten Start spielt ein Demo-Beat, damit sofort etwas zu hören und zu sehen ist.

## Features

- **5 parallele Spuren** mit **auswählbarem Instrument pro Spur** (Dropdown): Lead, Saw, Pluck, Bass, Sub, Bell, Keys, Pad (Akkorde), Drum (Drumkit)
- **Polyphonie:** Pro Step mehrere Notes — Akkorde im Piano Roll, Drum-Layer wie Kick+Hat auf einem Step; Step-Labels zeigen `+n` weitere Notes
- **16-Step-Sequencer** mit klickbaren Kacheln — bewusst keine Klavier-Tastatur
- **Piano Roll** als Kacheln-Raster für alle pitchten Spuren: Zeilen = Tonhöhen (24 Halbtöne), Spalten = Steps, Zellen anklicken zum Setzen/Löschen
- **Notenlänge einstellbar:** Längen-Buttons 1/2/4/8 Steps; neue Notes übernehmen die gewählte Länge, Klick auf eine existente Note ändert ihre Länge (gleiche Länge = löschen). Längere Notes werden im Raster als abgesetzte Folgezellen sichtbar
- **4 Sound-Pads pro Spur:** Der zuletzt gewählte Pad bestimmt die Note, die die Steps der Spur spielen; Pads sind per Maus, Touch **und Tastatur (Enter)** spielbar
- **Bedienung:** Leertaste = Play/Stop, **Solo**-Button pro Spur isoliert Kanäle, **Master-Lautstärke**-Regler, Tooltips an Pattern-/Song-Zellen, Tastatur-Fokus-Ringe
- **8 Pattern-Slots** zum Speichern/Laden plus Autosave — inkl. Instrument- und FX-Belegung, lokal im Browser (localStorage)
- **Einstellungen persistent:** BPM, Master-Lautstärke und Master-FX (Delay/Reverb/Chorus/Drive) werden ebenfalls lokal gespeichert und beim Start wiederhergestellt
- **Song-Modus:** Bis zu 8 Patterns zu einer Abfolge verketten; der Transport spielt sie der Reihe nach und stoppt am Ende automatisch
- **Spurenspezifische Effects:** Pro Spur Delay-Send, Reverb-Send und Lowpass-Filter (Slider D/R/F in jeder Spur); Defaults passen zum Instrument, Instrumentenwechsel behält die FX-Einstellungen
- **Mehr Effects global:** Delay- und Reverb-Return, dazu **Chorus** (LFO-moduliertes Delay) und **Drive** (WaveShaper-Sättigung) als Master-Effects — FX-Belegung wird pro Pattern gespeichert
- **Loop & Record:** Transport spielt alle Spuren synchron im Loop; per REC pro Spur werden Live-Pad-Eingaben quantisiert in die Steps geschrieben (legiert zu Akkorden)
- **Tempo 60–180 BPM**, Mute, Solo und Clear pro Spur
- **Retro-Pixelart-UI:** dunkles Panel-Layout mit Titelzeilen, neonfarbene Kacheln, Pixel-Ränder, Playhead-Animation, Hover-/Fokus-States — komplett ohne externe Assets (Web Audio API + CSS)

## Usage

1. `index.html` in einem modernen Browser öffnen — ein Demo-Beat startet bereit.
2. **Leertaste** oder **PLAY** startet/stoppt den Transport.
3. Instrument pro Spur über das Dropdown wählen (Wechsel innerhalb derselben Familie behält die Steps, sonst werden sie zurückgesetzt).
4. Step-Kacheln oder Piano-Roll-Zellen anklicken, um Notes zu togglen; mehrere Notes pro Step ergeben Akkorde/Layer. Pads anklicken (oder per Enter) zum Live-Spielen.
5. **REC** an einer Spur aktivieren und während des Loopings Pads spielen, um die Eingaben aufzunehmen.
6. **Solo** isoliert eine Spur; **Mute** stummt sie; **Clr** leert sie.
7. **Pattern speichern:** Mode-Button auf `Save` stellen, dann Slot P1–P8 klicken. Zum Laden auf `Load` stellen und Slot klicken.
8. **Song bauen:** Song-Zellen anklicken (zykad zwischen leer und gespeicherten Patterns), dann `Song` auf `On` und Play.
9. **FX & Lautstärke:** Delay-, Reverb- und Vol-Slider regeln.
