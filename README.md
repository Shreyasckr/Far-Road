# FAR ROAD

Endless roads. No destination.

FAR ROAD is a relaxed driving game in a single HTML file. You pick a seed, press Begin, and drive through a landscape that keeps going. There is no score, no timer and nothing to win.

It is written in plain JavaScript and WebGL 2. It uses no libraries, no external files and no network.

## Run it

1. Download `index.html`.
2. Open it in a current desktop browser, such as Chrome.

There is nothing to install, and it works offline. If the browser has no WebGL 2, you get a message that explains what to check.

Sound is off at first. Turn it on with the button on the start screen, or press `M` while driving.

## Controls

| Key | Action |
|---|---|
| `W` or `Up` | Accelerate |
| `S` or `Down` | Brake, then reverse |
| `A` / `D` or `Left` / `Right` | Steer |
| `Space` | Handbrake |
| `F` | Autodrive on or off |
| `C` | Switch between chase and hood camera |
| Drag the mouse | Look around |
| `R` | Put the car back on the road |
| `Q` / `E` | Change the weather |
| `M` | Sound on or off |
| `H` | Hide the display |
| `P` | Photo mode |
| `/` | Show or hide the key help |
| `Esc` | Pause or resume |
| `F3` | Debug overlay |

While autodrive is on, hold `W` to go faster for a while. Steering, braking or the handbrake gives you back control.

In photo mode, drag to look, move with `W` `A` `S` `D`, use `Q` and `E` for height, and hold `Shift` to move faster. The picture is saved as a PNG.

## Seeds

A seed is up to 12 letters and numbers. The same seed with the same world settings always gives the same road and landscape. The car wears the seed on its number plate.

Time of day, weather, season and road surface change how a world looks, but not its shape.

## Weather

Press `Q` or `E` while driving, or choose one in Settings.

| Weather | What you get |
|---|---|
| Clear | Blue sky, sun and drifting cloud shadows |
| Overcast | Grey sky, soft light, more haze |
| Snow | Falling snow, white ground, frosted trees |
| Sunset | The sun touching the hills ahead, with orange across the whole sky |
| Dawn | A quiet blue-grey sky around 5 to 6 in the morning, a faint warm horizon and mist in the valleys |

Sunset and Dawn come with their own time of day. Moving the time slider takes you back to Clear, at the time you picked. All five work with every season, so you can have a winter sunset.

## Birds

Flocks cross the sky as you drive: V formations, loose groups and single birds circling with still wings. On the coast there are gulls. Fewer birds fly in the snow. You can switch them off under Atmosphere in Settings.

## Settings

| Section | What you can change |
|---|---|
| World | Seed, environment, road style, width and surface, vegetation density, roadside objects |
| Atmosphere | Time of day, passing time, weather, birds, season |
| Vehicle | Body colour, driving assistance, handling, autodrive speed and position |
| Graphics | Quality, view distance, resolution, vegetation detail, field of view |
| Sound | Mute, overall volume, engine and tyres, wind and air |

Settings are saved in the browser. If storage is blocked, they last until you close the page.

## If it runs slowly

1. Press `F3` to see the frame rate.
2. Set Quality to Low.
3. Lower Resolution, then View distance.

"Lower resolution when slow" is on by default and reduces the resolution by itself when frames take too long.

## How it works

- **The road never crosses itself.** It always moves forward and only its sideways position changes, so it cannot loop back.
- **Road and land are one mesh.** The ground grid follows the road, so there is no gap between the two.
- **The car drives on what you see.** Physics and graphics use the same ground height function.
- **Nothing depends on order.** Every tile is calculated from the seed and its position, so it can be thrown away and rebuilt exactly the same.
- **Long drives stay precise.** Everything is drawn relative to the camera, so positions stay accurate far from the start.

## Finding your way in the code

All the code is in `index.html`. Each part sits between `SECTION START` and `SECTION END` comments, so you can search for its name:

| Section | Contents |
|---|---|
| `CONFIG` | All the important numbers |
| `MATH` | Small vector, matrix and smoothing helpers |
| `WORLD GENERATOR` | Seeds, noise, terrain, road, plant placement |
| `SHADERS` | All GLSL code |
| `PROCEDURAL TEXTURES` | Noise, leaves, number plate |
| `RENDERER` | WebGL setup, sky, water, snowfall |
| `TERRAIN STREAMING AND DRAWING` | Ground tiles and detail levels |
| `PLANT AND PROP MESHES` | Shapes of trees, grass, fences and signs |
| `VEGETATION AND ROADSIDE DRAWING` | Loading and drawing those shapes |
| `BIRDS` | Flocks and their wingbeat |
| `VEHICLE PHYSICS` | Driving, assistance, autodrive, collisions |
| `VEHICLE MODEL AND DRAWING` | The car |
| `CAMERA` | Chase, hood, start screen and photo cameras |
| `ATMOSPHERE` | Time of day, weather, seasons |
| `AUDIO` | Synthesised sound |
| `SETTINGS`, `INPUT`, `INTERFACE` | Options, keys, menus and display |
| `DIAGNOSTICS` | Debug overlay and world checks |
| `APPLICATION` | Start-up and main loop |

### Common changes

- **How the car drives:** edit `VEHICLE_TUNING`.
- **A new body colour:** add a line to `BODY_COLOURS`. It appears in the settings by itself.
- **A new road style:** add an entry to `ROAD_STYLES`. Bends that would be too tight are softened automatically.
- **A new weather:** add an entry to `WEATHER`. To give it its own sky, copy `SUNSET_SKY` and change the colours.
- **A new environment:** add an entry to `ENVIRONMENTS`, plus matching ones in `GROUND_ACCENTS` and `WATER_COLOURS`.

If a change makes old seeds produce a different world, raise `WORLD_GENERATOR_VERSION`.

### World checks

Press `F3` and choose "Run world checks", or run this in the browser console:

```js
farRoad.diagnostics.runAll()
```

It checks that the world is repeatable, that road bends and slopes stay within their limits, that the road never meets itself, and that the ground has no steps or gaps between tiles.

## Known limitations

- There is one car.
- There are no bridges, rain, traffic, gamepad support or touch driving controls.
- Snow changes the look, not the grip.
- Birds make no sound.
- Trees cast soft shadows on the ground, but not on the car.
- Close trees can show a faint dot pattern for a moment when their detail level changes.

## Test status

Tested in headless Chromium with software rendering: world checks over 15 km on seven worlds, autodrive runs of 16 to 20 km in each environment, a 16 km drive in Sunset, and a scripted run through the menus, settings, weathers and error cases.

Not tested yet: frame rate on a real graphics card (60 FPS at Medium is a goal, not a measurement), Firefox, Safari, Edge and mobile browsers.

The full report is in the comment at the top of `index.html`.
