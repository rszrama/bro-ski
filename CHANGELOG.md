# Changelog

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
