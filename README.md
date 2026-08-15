# 🎹 Neon Gesture Piano

Neon Gesture Piano is an offline piano game that uses your webcam to track your hands and fingers and lets you play a virtual 88-key piano without a physical keyboard.

The project combines hand tracking, MIDI files, falling-note visuals and a virtual piano into one application.

## ✨ Features

- 🎹 Full 88-key piano layout
- 🖐️ Real-time hand and finger tracking using the webcam
- ✋ Supports two hands and all ten fingertips
- ⚫ White and black piano keys
- 🎵 MIDI file support
- 🌈 Neon falling tiles
- 👻 Transparent tiles so the hands can still be seen
- 🎮 Free Play mode
- ▶️ Autoplay mode
- 🔍 Zoom controls for easier playing
- ↔️ Move across the keyboard using A and D
- ⚡ Adjustable falling-note speed
- 📂 Import MIDI files without changing the source code
- 💻 Runs locally and does not require an internet connection once the required Python packages are installed

## 🎮 How it works

The webcam captures the player's hands while the program uses MediaPipe to detect the hand landmarks.

The fingertips are mapped to the corresponding piano keys on the screen.

When a fingertip reaches a key:

1. The program identifies the piano note.
2. The corresponding piano sound is played.
3. The key lights up.
4. The falling tile shows which note should be played.

This allows the player to interact with the piano using hand movements instead of a physical keyboard.

## 🎵 MIDI Songs

MIDI files can be imported directly from the application.

Press:

    F

and select a `.mid` or `.midi` file.

The program reads the notes and timing from the MIDI file and creates the falling-note sequence automatically.

The piano supports the standard MIDI piano range:

    A0 → C8

Not every MIDI file is necessarily a piano-only MIDI, so results can vary depending on how the MIDI file was created.

## 🎮 Controls

| Key | Action |
|-----|--------|
| `F` | Import MIDI |
| `SPACE` | Play / Pause |
| `R` | Reset song |
| `A` | Move keyboard left |
| `D` | Move keyboard right |
| `[` | Zoom out |
| `]` | Zoom in |
| `+` | Increase song speed |
| `-` | Decrease song speed |
| `ESC` | Quit |

## ▶️ Running the Project

The project was developed and tested with Python 3.11.

Create the virtual environment:

    py -3.11 -m venv .venv

Activate it in PowerShell:

    .\.venv\Scripts\Activate.ps1

Install the required packages:

    pip install -r requirements.txt

Then run:

    python falling_tiles_offline\falling_tiles_offline.py

You can also run it directly through the virtual environment without activating it:

    .\.venv\Scripts\python.exe falling_tiles_offline\falling_tiles_offline.py

## 📦 Requirements

The main Python libraries used by the project are:

- Python 3.11
- OpenCV
- MediaPipe
- Pygame
- NumPy
- Mido

The exact packages are listed in `requirements.txt`.

## 📁 Project Structure

    Neon-Gesture-Piano/
    │
    ├── falling_tiles_offline/
    │   ├── falling_tiles_offline.py
    │   └── songs/
    │
    ├── songs/
    │
    ├── requirements.txt
    ├── .gitignore
    └── README.md

## 🖥️ Hardware

You don't need a MIDI keyboard or a physical piano.

The basic setup is:

- A Windows PC or laptop
- A working webcam
- Speakers or headphones
- Python 3.11

A larger screen is recommended because the piano is easier to interact with when the keys are more visible.

## 🔒 Offline

The application itself is designed to run locally.

After Python and the required packages have been installed, the program does not need an internet connection while running.

This makes it useful for demonstrations where internet access may not be available.

## 🚧 Current Limitations

This is an ongoing project, so there are still areas that can be improved.

Some of them include:

- Hand tracking can become less reliable in poor lighting.
- Very fast finger movements can sometimes be missed.
- MIDI files created for instruments other than piano may not behave exactly as expected.
- Sound generation is currently a lightweight synthesized piano sound rather than a sampled concert piano.
- Performance depends on the computer and webcam being used.

## 🔮 Possible Future Improvements

Some features I would like to add in future versions include:

- Better piano sound samples
- More accurate finger-to-key detection
- Adjustable camera settings
- Better song timing
- Recording performances
- High-score and accuracy tracking
- More visual themes
- Song libraries
- Improved settings menu
- Installer/executable version so Python is not required

## 📸 Project

Neon Gesture Piano started as an experiment with using computer vision to turn hand movements into musical input.

The goal is to make playing a virtual piano feel more interactive than simply pressing keys on a screen.

---

### License

This repository does not currently include an open-source license.

The project and its source code remain the property of the author.

For commercial use, redistribution, or licensing inquiries, please contact the author.
