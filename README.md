# MusicSoftwareTest

Browser-Music-Box im Retro-Pixelart-Stil. Komplette App in einer einzigen Datei (`index.html`), kein Build, keine Dependencies — einfach im Browser öffnen.

## Features

- **5 parallele Spuren** mit **auswählbarem Instrument pro Spur** (Dropdown): Lead, Saw, Pluck, Bass, Sub, Bell, Keys, Pad (Akkorde), Drum (Drumkit)
- **Polyphonie:** Pro Step mehrere Notes — Akkorde im Piano Roll, Drum-Layer wie Kick+Hat auf einem Step; Step-Labels zeigen `+n` weitere Notes
- **16-Step-Sequencer** mit klickbaren Kacheln — bewusst keine Klavier-Tastatur
- **Piano Roll** als Kacheln-Raster für alle pitchten Spuren: Zeilen = Tonhöhen (24 Halbtöne), Spalten = Steps, Zellen anklicken zum Setzen/Löschen
- **4 Sound-Pads pro Spur:** Der zuletzt gewählte Pad bestimmt die Note, die die Steps der Spur spielen
- **8 Pattern-Slots** zum Speichern/Laden plus Autosave — inkl. Instrument-Belegung, lokal im Browser (localStorage)
- **Song-Modus:** Bis zu 8 Patterns zu einer Abfolge verketten; der Transport spielt sie der Reihe nach und stoppt am Ende automatisch
- **FX-Regler:** Delay und Reverb (Convolver mit generiertem Impulse Response) per Slider, Live regelbar
- **Loop & Record:** Transport spielt alle Spuren synchron im Loop; per REC pro Spur werden Live-Pad-Eingaben quantisiert in die Steps geschrieben ( layered zu Akkorden)
- **Tempo 60–180 BPM**, Mute und Clear pro Spur
- **Retro-Pixelart-UI:** dunkles Panel-Layout, neonfarbene Kacheln, Pixel-Ränder, Playhead-Animation — komplett ohne externe Assets (Web Audio API + CSS)

## Usage

1. `index.html` in einem modernen Browser öffnen.
2. Instrument pro Spur über das Dropdown wählen (Wechsel innerhalb derselben Familie behält die Steps, sonst werden sie zurückgesetzt).
3. **PLAY** drücken — der Loop startet.
4. Step-Kacheln oder Piano-Roll-Zellen anklicken, um Notes zu togglen; mehrere Notes pro Step ergeben Akkorde/Layer. Pads anklicken, um live zu spielen.
5. **REC** an einer Spur aktivieren und während des Loopings Pads spielen, um die Eingaben aufzunehmen.
6. **Pattern speichern:** Mode-Button auf `Save` stellen, dann Slot P1–P8 klicken. Zum Laden auf `Load` stellen und Slot klicken.
7. **Song bauen:** Slot-Zellen in der Song-Zeile anklicken (zykad zwischen leer und gespeicherten Patterns), dann `Song` auf `On` und Play.
8. **FX:** Delay- und Reverb-Slider in der Pattern-Leiste regeln.
