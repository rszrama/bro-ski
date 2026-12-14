# Bro Ski: Cryptid Slopes

Version **5**. Each feature PR bumps `GAME_VERSION` in `index.html` by 1, then updates this line and [CHANGELOG.md](CHANGELOG.md).

A low-poly 3D downhill skiing game: bomb the mountain in an over-the-shoulder view, dodge increasingly ridiculous obstacles, jump stuff for bonus points, and throw 360s.

**Play it here:** https://rszrama.github.io/bro-ski/

![Bro Ski gameplay](screenshot.png)

## How to play

You ski downhill automatically; the farther you get, the higher your score (1 point per meter). Speed, obstacle density, and weirdness ramp up with distance. Hit anything solid and it's a wipeout.

### Hazard tiers

| Distance | Tier | What shows up |
| --- | --- | --- |
| 0 m | **Bunny Hill** | Trees, rocks, fallen logs, and kicker ramps (they launch you as high as a normal jump; time a tap at the lip for a boost) |
| 350 m | **Wildlife Crossing** | Deer, mountain goats, bears, moose, marching penguin lines |
| 900 m | **Ridiculous Run** | Walking snowmen, couches sliding downhill, porta-potties, runaway grand pianos, rogue snowplows driving uphill at you (they honk) |
| 1,600 m | **Cryptid Country** | Bigfoot, a Yeti that tracks you, Mothman swooping low, the hopping Jersey Devil, a fast Chupacabra, and Nessie popping out of frozen ponds |
| 2,600 m | **Cryptid Apocalypse** | All of it, faster |

### Scoring

- **Distance:** 1 point per meter
- **Jump over an obstacle:** 100–700 points depending on what it is (multiplied past 1,500 m and 3,000 m). Trees are too tall to clear; moose, porta-potties, snowplows, Bigfoot, and the Yeti (2.5–3 m) need a **kicker boost**
- **Combo:** clear two or more things in one jump for a combo bonus
- **Tricks:** just double-tap jump (a second press while airborne). If you were moving left or right when you jumped, you do a **360 that way (+200**, **+400** for a 720 in the same jump). If you were going straight, you do a **spread eagle (+100)**. Tricks are forgiving: land with one at least 40% done and it counts; land earlier and it just cancels, with no crash
- **Ramp Chain:** launch with a boost off one ramp and boost again off the next one (land on it and ride off the lip, or tap jump on it) to score a **Ramp Chain**: x2 = +300, x3 = +600, and so on (+300 per extra link). Ramp series of 2-3 in a line show up now and then
- **Ramp lines:** ramp series are more common now; later tiers get lines of 3-5 ramps for longer chains
- **Tall ramps** (Ridiculous Run and later, pink-striped with a pink lip): at full speed they launch you higher than a boosted normal ramp, enough to clear trees. A lip-timed boost stacks on top for even more height. Tree lines, goalposts or big creatures wait past some tall ramps
- **Through the uprights:** fly between two trees standing close together while airborne for +400. Tree pairs ("goalposts") appear from Wildlife Crossing on, sometimes after tall ramps
- **Multi-clear:** clear several obstacles in one jump and that jump's clear bonuses are multiplied by how many you cleared (x2 for 2, x3 for 3...), shown on landing. This replaces the old combo bonus
- Animals and other moving obstacles turn away from or go around ramps instead of walking through them
- **Kicker boost:** hit a kicker and tap jump near the lip (the orange strip) for a boosted jump (about 3.3–3.8 m peak) that clears a moose or other big obstacle. Miss the timing and you still get a normal-height launch. Tap within a split second after leaving the lip also counts
- **Limbo:** pass under a high-flying Mothman; **Close call:** brush past something without touching it
- Your best score for the current version is saved in the browser (the start screen shows the version, e.g. "v3"; a new version starts with a fresh best)

## Controls

### Desktop

- **← / →** or **A / D** steer
- **↑ / W** tuck (faster), **↓ / S** brake
- **Space** jump; press **Space** again in the air for a trick (360 the way you were moving, spread eagle if straight)
- **P** or **Esc** pause, **M** mute, **Enter** / **Space** to start or ride again

### Mobile / touch

- Big fixed **joystick** in the bottom-left steers (push up to tuck, down to brake). After you press it, that finger keeps steering even if you slide off the pad, like Dino Wand
- **JUMP** button on the right; double-tap it in the air for a trick (360 the way you were moving, spread eagle if straight). Steering and jumping work at the same time (multi-touch)
- On phones and tablets, **Play** goes full screen. **iPhone:** Safari can't go full screen in the browser; use **Share → Add to Home Screen** and launch Bro Ski from that icon. Audio uses the same silent-<audio> unlock as Dino Wand, so sound plays even with the Ring/Silent switch on

![Bro Ski on mobile](screenshot-mobile.png)

## Technical notes

Single HTML file using [three.js](https://threejs.org/) r160 from a CDN. All models, sounds, and textures are generated in the page. A small `manifest.json` and icons are included so you can add it to a home screen. No build step: open `index.html` locally or serve it over `https://`.
