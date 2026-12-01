# Vishnu_Ascri_Art

An interactive black and white portrait made of thousands of tiny pixel boxes or ASCII characters. It blinks, trembles gently and sits on a black background with small drifting yellow sparks.

![Screenshot of the page](docs/screenshot.png)

## Features

- Portrait cut out on a pure black background
- Natural blinking at uneven intervals, with an occasional double blink
- Pixel box and ASCII styles
- Subtle constant movement, plus a gentle push around the mouse pointer
- Small yellow sparks floating behind the person
- Rendered with WebGL2, with no libraries or build step

## Run it

1. Download or clone this repository.
2. Open `index.html` in a recent version of Chrome, Edge, Firefox or Safari.

```bash
git clone https://github.com/NANTHIESH/Vishnu_Ascri_Art.git
cd Vishnu_Ascri_Art
```

Keep `index.html` and `photo.js` in the same folder.

## Controls

The menu hides after a few seconds. Move the mouse or press a key to bring it back.

| Control | Key | What it does |
|---|---|---|
| Boxes | `1` | Shows the portrait as pixel boxes |
| ASCII | `2` | Shows the portrait as text characters (easier to read at box size 10 or so) |
| Box size | | Changes the size of each box; it starts at the smallest |
| Motion | `M` | Pauses or resumes the trembling and the sparks |
| Full view | `F` | Switches between head and shoulders and the whole figure |
| Blink | `B` | Blinks now |
| Photo | `P` | Fades to the plain black and white photo |
| Replay | `R` | Runs the opening animation again |
| Full screen | `Enter` | Enters or leaves full screen |
| Save | `S` | Downloads the current view as a PNG |

## Files

| File | Purpose |
|---|---|
| `index.html` | The page, styles, rendering and animation |
| `photo.js` | The photo and its cutout mask, embedded as data |
| `docs/screenshot.png` | The screenshot shown above |

## Using another photo

Replace the images in `photo.js`, then update the framing boxes (`CLOSE`, `FULL`) and eye outlines (`EYES`) near the top of the script in `index.html`. These values are specific to the current photo.
