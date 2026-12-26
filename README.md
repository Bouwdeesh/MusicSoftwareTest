# MusicSoftwareTest

Browser-Music-Box im Retro-Pixelart-Stil. Komplette App in einer einzigen Datei (`index.html`), kein Build, keine Dependencies — einfach im Browser öffnen.

## Features

- **5 parallele Spuren:** Lead, Bass, Bell, Pad, Drum
- **16-Step-Sequencer** mit klickbaren Kacheln — bewusst keine Klavier-Tastatur
- **Piano Roll** als Kacheln-Raster für Lead, Bass und Bell: Zeilen = Tonhöhen (24 Halbtöne), Spalten = Steps, Zellen anklicken zum Setzen/Löschen
- **4 Sound-Pads pro Spur:** Der zuletzt gewählte Pad bestimmt die Note, die die Steps der Spur spielen
- **8 Pattern-Slots** zum Speichern/Laden plus Autosave — alles bleibt lokal im Browser (localStorage) erhalten
- **Song-Modus:** Bis zu 8 Patterns zu einer Abfolge verketten; der Transport spielt sie der Reihe nach und stoppt am Ende automatisch
- **FX-Regler:** Delay und Reverb (Convolver mit generiertem Impulse Response) per Slider, Live regelbar
- **Loop & Record:** Transport spielt alle Spuren synchron im Loop; per REC pro Spur werden Live-Pad-Eingaben quantisiert in die Steps geschrieben
- **Tempo 60–180 BPM**, Mute und Clear pro Spur
- **Retro-Pixelart-UI:** dunkles Panel-Layout, neonfarbene Kacheln, Pixel-Ränder, Playhead-Animation — komplett ohne externe Assets (Web Audio API + CSS)

## Usage

1. `index.html` in einem modernen Browser öffnen.
2. **PLAY** drücken — der Loop startet.
3. Step-Kacheln oder Piano-Roll-Zellen anklicken, um Notes zu togglen; Pads anklicken, um live zu spielen.
4. **REC** an einer Spur aktivieren und während des Loopings Pads spielen, um die Eingaben aufzunehmen.
5. **Pattern speichern:** Mode-Button auf `Save` stellen, dann Slot P1–P8 klicken. Zum Laden auf `Load` stellen und Slot klicken.
6. **Song bauen:** Slot-Zellen in der Song-Zeile anklicken (zykad zwischen leer und gespeicherten Patterns), dann `Song` auf `On` und Play.
7. **FX:** Delay- und Reverb-Slider in der Pattern-Leiste regeln.
