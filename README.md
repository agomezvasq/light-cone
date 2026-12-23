# Light cone

Play a video in any direction. **[Try it](https://agomezvasq.github.io/light-cone/)**

A video is a stack of frames, so it can be treated as a solid block: width × height × time. Normal playback pushes a flat plane through that block with its normal pointing along time. Light cone lets you point that plane anywhere, move it along its own normal, and see what it cuts. You can also bend it into a light cone, so one picture shows the present at its centre and the past towards its edges.

![A sunset timelapse cut diagonally, so one image runs from dusk to night](screenshot.png)

## Run it

It is one HTML file with no build step. It loads its sample clip with `fetch`, so serve the folder instead of opening the file directly:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. It needs a browser with WebGL 2.

Use **Open video** to load your own clip. It is processed in your browser and is not uploaded.

Use **Free videos** to search [Wikimedia Commons](https://commons.wikimedia.org) and slice any freely licensed clip. Your browser fetches it straight from Wikimedia, so nothing is stored in this repo. The author and licence are shown under the picture while the clip is loaded.

## Controls

| Input | Action |
| --- | --- |
| W / S | Move forward and back along the plane's normal |
| A / D | Move sideways within the plane |
| Q / E | Turn (hold Shift to roll) |
| Arrow keys | Tilt and turn |
| Z / X | Smaller / larger plane, keeping its aspect ratio |
| C / V | Taller / wider plane (hold Shift to reverse) |
| Space | Play or pause |
| , / . | Step back / forward |
| 1 to 6 | Presets: Standard, Columns, Rows, Diagonal, Corner, Cone. Choose the same one again to reverse it; Diagonal steps through its four directions, Corner through its eight, and Cone turns inside out |
| Drag the slice | Tilt the plane |
| Scroll on the slice | Move along the normal |
| Adjust | Drag a slider or type its number; double-click a row for the default |
| Double-click the slice | Reset the plane's size and position |

## How it works

- Frames are drawn to a canvas and uploaded as layers of one WebGL 3D texture.
- The slice view maps each pixel to a point on the plane, `p = u·x + v·y + n·s`, and samples the texture there.
- **Cone** bends the plane into a light cone: `n·(s − k·r)`, where `r` is the distance from the cone's tip. The centre of the picture is the latest moment and the edges are earlier, the way light from further away left longer ago. A negative cone opens the other way: the centre is the earliest moment and the edges are later.
- The block view casts one ray per pixel against the box, cut by the plane or the cone.
- The plane turns, then tilts, then rolls. Turning and tilting never add roll, so level lines in the video stay level. It turns around the point where you are standing.

The whole video is loaded, but at most 480 frames of it, to fit in graphics memory. Shorter videos move more smoothly.

## Files

- `index.html`: the whole app
- `f1.jpg` to `f8.jpg`: 480 frames of the sample clip, for a fast first view
- `sunset.mp4`: the full sample clip, for the start and length controls, which are hidden for now
- `thumb.jpg`: the sample clip's picture in the free videos list
- `card.jpg`: the picture shown when the link is shared

---

<a href="https://claude.ai"><img src="https://cdn.simpleicons.org/claudecode" width="18" height="25" align="texttop" alt="Claude Code"></a>&nbsp; Built with the help of Claude.
