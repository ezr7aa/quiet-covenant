# quiet-covenant

A Bible-themed, first-person escape-room game built with Three.js. Explore six connected chambers, examine inscriptions and relics, solve Bible-based puzzles and a timed first-gate memory challenge, and find the garden beyond the final chamber.

## Run locally

The Three.js module is loaded from jsDelivr, so an internet connection is required. From this folder, start a local web server:

```powershell
py -m http.server 8000
```

If `py` is not available, try `python -m http.server 8000`. Then open [http://localhost:8000](http://localhost:8000) in a modern browser.

## Controls

### Desktop

- **Hold W / A / S / D** — move
- **Hold left mouse button and drag** — look around
- **Space** — jump
- **E** — examine a nearby object
- **Esc** — pause or resume

### Phone or tablet

- Use the on-screen joystick to move.
- Swipe the game view to look around.
- Tap **Jump**, **Examine**, or **Pause**.

Floating examine markers identify interactive objects in the current chamber. Get close to an object to examine it.
