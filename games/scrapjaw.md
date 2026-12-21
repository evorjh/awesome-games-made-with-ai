# Scrapjaw

**[▶ Play Scrapjaw](https://amusehall.com/games/scrapjaw/)** · [Original post](https://x.com/vib3coded/status/2133669351354147004)

<a href="https://amusehall.com/games/scrapjaw/"><img src="https://media.amusehall.com/scrapjaw/preview.webp?v=81a3d66a8f" alt="Scrapjaw by @vib3coded" width="100%"></a>

- **Made with:** GPT-6.3 Astra
- **Where they name the AI:** [“GPT-6.3 Astra - 22 minutes and $8.58”](https://x.com/vib3coded/status/2133669351354147004)
- **Creator:** [@vib3coded](https://x.com/vib3coded)
- **Genre:** Flight, Shooter, Arcade
- **Plays on:** Computer
- **Price:** Free
- **Controls:** Steer with the mouse. Hold the left button to boost and the right to fire. Press R to roll, Space to switch views and M for sound.
- **Likes on the original post:** 2,415, counted 2026-12-21

Fly a twin-engine fighter through an orbital scrapyard. Skim the foundry floor, roll past smokestacks and fire both guns.

[Play notes →](https://amusehall.com/games/scrapjaw/)

[How the creator made it →](https://amusehall.com/games/scrapjaw/#making-of)

## Full prompt

```text
Build “Scrapjaw”, a fast, playable 3D arcade flight game set above an endless orbital scrapyard. The player is a green orc pilot flying a homemade twin-engine interceptor through a giant industrial foundry. Give the game an original, gritty, hand-crafted pixel-art style with a sense of speed, weight and mechanical chaos.

TECHNICAL REQUIREMENTS
Deliver one self-contained Scrapjaw.html file that runs offline in a modern browser. Use vanilla JavaScript, raw WebGL 2, GLSL ES 3.0, Canvas 2D and the Web Audio API. Do not use Three.js, external libraries, fonts, images, models or audio samples. Generate everything in code. Keep all UI text in English.

ART DIRECTION
Render the world at about 340 pixels tall and upscale with nearest-neighbour sampling. Use flat-shaded low-poly geometry, four-tone colour ramps, selective 4×4 Bayer dithering and a final colour posterisation pass. Add a one-pixel dark outline and warm rim lighting to the fighter. Keep broad surfaces clean and reserve fine detail for focal points.

Use rusty red armour, chipped yellow paint, black-and-ivory checkerboards, hazard stripes, oversized rivets and jagged teeth. Contrast orange furnace light with cold blue shadows and acid-green instruments. Place a low sun on one side, a cracked volcanic planet with a broken mechanical ring on the other, and a green nebula behind drifting asteroids and distant freighters.

WORLD
Generate a seamlessly repeating 6,144 × 6,144 metre station in Web Workers. Ray-march a height field in the fragment shader and use a grid traversal for thousands of box-shaped structures. Bake long directional shadows. Build deep flight trenches, glowing molten-metal channels, armoured towers, cannon batteries, hangars, domes, smoking furnaces and lattice cranes carrying suspended cargo. Add flowing slag, rising embers and reflected heat on nearby metal.

FIGHTER AND COMBAT
Design an asymmetrical red interceptor with curved ivory wingtip tusks, exposed exhaust pipes, a grinning metal jaw, twin guns and a visible orc pilot wearing goggles. Animate the pilot’s expressions. Give both engines white-hot exhaust cores with orange plumes that stretch and turn acid green under boost.

Fire paired tracer bolts with muzzle flashes, shell ejection, sparks and scorch marks. Let shots pass through gaps between crane beams. Break asteroids and floating mines into debris with a fireball, an expanding shock ring and lingering smoke. Award scrap for destroyed targets. Show eight heat cells and lock the guns at maximum heat until they cool.

FLIGHT AND CAMERAS
Make flight responsive, with smooth banking, acceleration, barrel rolls and gentle trench-centering assistance. Prevent the fighter from clipping through the deck, towers or cranes. Before the first input, let it weave through the station on autopilot.

Blend smoothly between a north-up overhead view, a chase camera and a first-person cockpit. Draw a hand-plotted pixel cockpit with riveted steel panels, exposed wiring, glass reflections and a hanging ivory fang that swings in turns. Drive the speed, altitude, heading, artificial horizon, target range, heat gauge and radar from actual game state.

CONTROLS
Mouse to steer. Click to roll. Hold left mouse to boost. Hold right mouse to fire, including while boosting. Space cycles cameras. Keys 1, 2 and 3 select views. R rolls, F fires and M toggles sound. Support touch steering, double-tap rolls and on-screen View, Boost and Guns buttons.

PRESENTATION AND AUDIO
Show a custom pixel-art SCRAPJAW logo, an orc portrait and the subtitle “ORC PILOT // THE BREAKER YARD” over the live scene. Fade the title on first input. Keep the controls unobtrusive. Synthesise a rough engine rumble, turbine whine, boost ignition, heavy autocannon bursts, metallic impacts and deep explosions. Start muted.

QUALITY
Adapt internal resolution to frame rate. Respect reduced-motion preferences. Test all three views, trench flight, simultaneous boost and firing, overheating, collisions and mobile layouts in a browser. Run at least eight minutes of simulated random input, inspect screenshots and fix any issues before delivery.
```

[Where the creator shared it](https://x.com/vib3coded/status/2133669484053348587)

<sub>The game and its prompt belong to @vib3coded. Preview recorded by us. [Ask for a change or removal](https://github.com/evorjh/awesome-games-made-with-ai/issues/new?template=change-or-removal.yml).</sub>
