# MusicSoftwareTest

Browser-Music-Box im Retro-Pixelart-Stil. Komplette App in einer einzigen Datei (`index.html`), kein Build, keine Dependencies — einfach im Browser öffnen.

## Features

- **5 parallele Spuren:** Lead, Bass, Bell, Pad, Drum
- **16-Step-Sequencer** mit klickbaren Kacheln — bewusst keine Klavier-Tastatur
- **4 Sound-Pads pro Spur:** Der zuletzt gewählte Pad bestimmt die Note, die die Steps der Spur spielen
- **Loop & Record:** Transport spielt alle Spuren synchron im Loop; per REC pro Spur werden Live-Pad-Eingaben quantisiert in die Steps geschrieben
- **Tempo 60–180 BPM**, Mute und Clear pro Spur
- **Retro-Pixelart-UI:** dunkles Panel-Layout, neonfarbene Kacheln, Pixel-Ränder, Playhead-Animation — komplett ohne externe Assets (Web Audio API + CSS)

## Usage

1. `index.html` in einem modernen Browser öffnen.
2. **PLAY** drücken — der Loop startet.
3. Step-Kacheln anklicken, um Notes zu togglen; Pads anklicken, um live zu spielen.
4. **REC** an einer Spur aktivieren und während des Loopings Pads spielen, um die Eingaben aufzunehmen.
