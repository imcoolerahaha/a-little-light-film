# A Little Light

A two minute wordless animated short, built entirely from code. A lantern robot finds a fallen star.
Download the zip to build it on your own, or grab the MP4! (In the 'Releases' section).

## Build

Needs Python 3.11+ (Node is not required).

    pip install -r requirements.txt
    python3 build.py

The film is written to `out/A_Little_Light.mp4` (1920x804, 24 fps, stereo AAC).
Rendering is CPU only; expect roughly 40 to 60 minutes on a 2 core machine.
Finished shots are kept in `out/segments`, so an interrupted build resumes where it stopped.

## Working on it

    python3 build.py preview s25 s26   # contact sheet of chosen shots
    python3 build.py frames s25 3.0    # one still
    python3 build.py picture s25       # re-render one shot
    python3 build.py audio             # soundtrack only
    python3 build.py mux               # join picture and sound

After changing a model, material or shot, re-render the affected shots with `picture`.

## Layout

| Path | Contents |
|---|---|
| `engine/` | software renderer: rasteriser, shading, procedural materials, sky, post effects |
| `film/` | characters, world, props, animation, shots, and the edit (`edit.py`) |
| `audio/` | synthesized instruments, score, voices, foley and mix |
| `assets/fonts/` | Cormorant Garamond and Quicksand (SIL Open Font License) |

All models, textures, animation, music and sound are original and generated at build time.
