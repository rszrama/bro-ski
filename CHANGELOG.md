# Changelog

Each release bumps GAME_VERSION in index.html by 1, adds a section here, and updates the version in the README. The start screen reads GAME_VERSION and shows it as "v1", "v2", and so on.

## 4

- Game over: press **Space** to play again (the hint now says so); Enter still works. Restarts are ignored for 0.7 s after game over, and a Space that was held down through the crash only counts after it is released and pressed again.
- Stage announcements and score/trick popups moved up into the sky, well above the horizon, so they no longer hide oncoming obstacles (desktop, mobile landscape and portrait).
- Ramp Chain bonus: boost off one ramp and boost again off the next ramp in a row for "RAMP CHAIN x2" (+300), x3 (+600), x4 (+900)... About 40% of ramp spawns are now a series of 2-3 ramps in a line, spaced to be reachable with boosted launches.

## 3

- The start screen shows the version (e.g. "v3") under the subtitle, like Dino Wand.
- Best score is now saved per version (broski.best.v3), so a new version starts with a fresh high score. Older saved scores, including the unversioned broski.best from v1/v2, are removed on load.
- Fixed kicker ramps facing backwards: the low end now faces the approaching skier and the tall end with the orange lip is the far (downhill) end. The ride-up height profile, lip launch and boost window (back half of the ramp, or just after the lip) were already computed for this orientation, so they now match what you see.


## 2

- Faster: base speed raised from 15 to 21 m/s at the start (ramps to 35 m/s by ~2,100 m, then keeps climbing slowly); a bit more room between obstacle rows to compensate
- Mobile performance: far fewer sideline trees (150 to 60) and mountains (16 to 7), lower segment counts on most models, smaller snow/spray particle pools, no MSAA on touch devices
- Tricks: double-tap jump is all it takes. 360 in the direction you were moving (+200, +400 for a 720), spread eagle if you jumped straight (+100). 360 was +500. Landing a trick at least 40% done counts; earlier just cancels (no more crashing on a botched spin)
- Kickers: the little moguls are now longer, steeper ramps that launch you as high as a normal jump. Tap jump at the lip for a boosted jump that clears moose, porta-potties, Bigfoot and other tall obstacles; clearing those now scores 350-700. From Wildlife Crossing on, some kickers have a tall obstacle waiting past them
- Audio: plays with the iPhone Ring/Silent switch on, using Dino Wand's approach (resume the AudioContext and play a silent looping <audio> element inside the first touch/tap, and re-resume when the tab becomes visible again)

## 1

- First release: 3D over-the-shoulder downhill skiing with five hazard tiers (trees → wildlife → ridiculous stuff → cryptids → apocalypse)
- Jump bonuses, combos, 360/720 spins, close calls, Mothman limbo, best score saved in the browser
- Keyboard (arrows/WASD + Space) and touch controls (Dino Wand-style fixed joystick + JUMP button, multi-touch)
- Generated low-poly models, snowfall, ski tracks, snow spray, and Web Audio sound effects
