Designing your game to run at any resolution is useful for a couple of reasons:

* Quite often nowadays, `ALLEGRO_FULLSCREEN` display modes - that is, those that actually alter the resolution of the user's display to accommodate your game - simply aren't possible with Allegro. There are [various](https://github.com/liballeg/allegro5/issues/566) [issues](https://github.com/liballeg/allegro5/issues/596) preventing them.
* Minimal work is required to scale your graphics up to larger displays, or down to an arbitrarily sized window.

Back in the days of DOS gaming and CRT monitors, resolution changes were much more common and expected given the lack of video memory. Nowadays, users expect your to run your game at native resolution.

There are two ways of dealing with this:

* Choose the low-res, pixelated look. Design your graphics as if the user's screen was natively eg. 640x480 pixels, and shamelessly scale up your graphics to fill the user's screen.
* Use vector graphics. This means you'll effectively draw the majority of your graphics as primitives rather than sprites - and rather than thinking in positioning in terms of pixels, you'll tend to think in terms of "fractions of the display". You'll also need to consider that different displays have different aspect ratios.

> TODO