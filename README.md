# Bro Ski: Cryptid Slopes

Version **1**. Each feature PR bumps `GAME_VERSION` in `index.html` by 1, then updates this line and [CHANGELOG.md](CHANGELOG.md).

A low-poly 3D downhill skiing game: bomb the mountain in an over-the-shoulder view, dodge increasingly ridiculous obstacles, jump stuff for bonus points, and throw 360s.

**Play it here:** https://rszrama.github.io/bro-ski/

![Bro Ski gameplay](screenshot.png)

## How to play

You ski downhill automatically; the farther you get, the higher your score (1 point per meter). Speed, obstacle density, and weirdness ramp up with distance. Hit anything solid and it's a wipeout.

### Hazard tiers

| Distance | Tier | What shows up |
| --- | --- | --- |
| 0 m | **Bunny Hill** | Trees, rocks, fallen logs, moguls (moguls launch you into the air) |
| 350 m | **Wildlife Crossing** | Deer, mountain goats, bears, moose, marching penguin lines |
| 900 m | **Ridiculous Run** | Walking snowmen, couches sliding downhill, porta-potties, runaway grand pianos, rogue snowplows driving uphill at you (they honk) |
| 1,600 m | **Cryptid Country** | Bigfoot, a Yeti that tracks you, Mothman swooping low, the hopping Jersey Devil, a fast Chupacabra, and Nessie popping out of frozen ponds |
| 2,600 m | **Cryptid Apocalypse** | All of it, faster |

### Scoring

- **Distance:** 1 point per meter
- **Jump over an obstacle:** 100–500 points depending on what it is (multiplied past 1,500 m and 3,000 m). Trees, moose, porta-potties, snowplows, Bigfoot, and the Yeti are too tall to clear
- **Combo:** clear two or more things in one jump for a combo bonus
- **360:** double-tap jump while holding left or right to spin. +500 for a 360, +1,000 more for a 720 in the same air. Land before you're 60% around and you wipe out
- **Limbo:** pass under a high-flying Mothman; **Close call:** brush past something without touching it
- Your best score is saved in the browser

## Controls

### Desktop

- **← / →** or **A / D** steer
- **↑ / W** tuck (faster), **↓ / S** brake
- **Space** jump; press **Space** again in the air while holding a direction for a 360
- **P** or **Esc** pause, **M** mute, **Enter** / **Space** to start or ride again

### Mobile / touch

- Big fixed **joystick** in the bottom-left steers (push up to tuck, down to brake). After you press it, that finger keeps steering even if you slide off the pad, like Dino Wand
- **JUMP** button on the right; double-tap it while steering for a 360. Steering and jumping work at the same time (multi-touch)
- On phones and tablets, **Play** goes full screen. **iPhone:** Safari can't go full screen in the browser; use **Share → Add to Home Screen** and launch Bro Ski from that icon. Keep the Ring/Silent switch off so audio isn't muted

![Bro Ski on mobile](screenshot-mobile.png)

## Technical notes

Single HTML file using [three.js](https://threejs.org/) r160 from a CDN. All models, sounds, and textures are generated in the page. A small `manifest.json` and icons are included so you can add it to a home screen. No build step: open `index.html` locally or serve it over `https://`.
