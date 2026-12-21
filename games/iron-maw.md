# Iron Maw

**[▶ Play Iron Maw](https://amusehall.com/games/iron-maw/)** · [Original post](https://x.com/vib3coded/status/2134601915220533466)

<a href="https://amusehall.com/games/iron-maw/"><img src="https://media.amusehall.com/iron-maw/preview.webp?v=57484ad49a" alt="Iron Maw by @vib3coded" width="100%"></a>

- **Made with:** GPT-6.3 Astra, Tripo (model not named)
- **Where they name the AI:** [“GPT-6.3 Astra + Tripo - 2+ hours and $39.35”](https://x.com/vib3coded/status/2134601915220533466)
- **Creator:** [@vib3coded](https://x.com/vib3coded)
- **Genre:** Racing, Action
- **Plays on:** Computer
- **Price:** Free
- **Controls:** Drive with WASD. Use Shift for nitro, E for weapons, T to repair and C to switch cameras.
- **Likes on the original post:** 513, counted 2026-12-21

Pick a vehicle and fight seven rivals through a copper quarry. The first crusher is just past the starting grid.

[Play notes →](https://amusehall.com/games/iron-maw/)

[How the creator made it →](https://amusehall.com/games/iron-maw/#making-of)

## Full prompt

```text
Create Iron Maw, an original single-player 3D vehicular combat racing game that runs in a browser. Use JavaScript, Three.js, WebGL 2, Rapier 3D and the Web Audio API. Make a complete playable game with an English interface, a vehicle garage, a one-lap race, a non-combat track tour, pause and restart controls, a finishing order and a saved personal best.

Art direction
Set the race in a flooded copper quarry at golden hour. Wind a 1.56 km circuit past layered cliffs, a working foundry, rusty gantries, a narrow bridge and a rock tunnel. Give the road worn gravel, tire tracks, wet patches and reflective puddles. Add deep shadows, shafts of sunlight and airborne dust. Build an original industrial style with riveted armor, improvised machinery, chipped paint and bold racing stripes. Keep each vehicle recognizable by silhouette. Use original assets or the vehicle models and textures I provide. Use 4K color textures where supported and a lower-memory mobile preset.

Garage and combat
Offer eight playable vehicles and fill the remaining seven grid slots with AI drivers. Give each vehicle distinctive mass, acceleration, steering, suspension and working weapons.

- Shakal uses twin machine guns with alternating barrels.
- Kostolom carries a heavy gun and a reinforced front ram.
- Grom launches explosive rockets.
- Pilorez extends two powered saws on side arms. The discs must clear its own wheels and body through the entire rotation. Only actual blade contact can cut an opponent.
- Bastion is a heavy truck with a rotary cannon.
- Klyk is a light three-wheeler with two pulse cannons.
- Zhar uses short-range flame jets.
- Skorpion has a telescoping harpoon. Raise and rotate the arm for forward fire, fire directly backward in its lowered position, and apply cable tension to both vehicles.

Driving and damage
Run physics at a fixed 120 Hz. Model weight transfer, independent wheel contact, tire grip, suspension travel, braking, drifting and limited nitro. Calculate collision damage from relative speed at the contact point, impact angle, mass and the impulse measured by the solver. Make a glancing scrape distinct from a direct hit. Dent armor locally, bend wheel mounts, puncture tires, let panels swing loose, and allow wheels and weapons to break off. Damage must affect handling and performance. Add a rolling repair that takes two seconds and has a 25-second cooldown. Keep the car vulnerable during the repair. Provide a separate recovery and rebuild action with a safe placement check.

Opponents and track hazards
Make rivals race for position, read traffic, overtake, avoid debris and exploit their weapon's effective range. Give them a preference for attacking the player when they have a clear shot. Let them counterattack after an overtake, move around a blocking vehicle, and hold a firing angle briefly. Limit simultaneous ranged targeting of the player to two rivals. Respect recovery protection and weapon damage. Place two moving crushers and a rockfall along the course. Telegraph each hazard with lights, sounds and a clear escape route.

Presentation and delivery
Use a smooth collision-aware chase camera, a road camera, a high chase camera and a rear view. Keep explosions and smoke clear of the driving line. Add spatial engine and weapon audio, short muzzle flashes, tracers, sparks, dust and distinct impact sounds. Show position, lap time, hull condition, weapon heat, repair cooldown, speed, nitro and a minimap. Support keyboard, mouse, touch and standard gamepads.

Use WASD or arrows to drive, Space to drift, Shift for nitro, E for assisted fire, mouse click to aim and fire, Q for the rear harpoon, T to repair, X to recover or rebuild, C for cameras, V for rear view and Escape to pause.

Deliver a static web build for Vercel with a progress indicator, compressed assets, an offline version, readable source code and asset credits. Test a full race with all eight vehicles, including collisions, weapon clearance, recovery, repair timing, AI aggression, camera visibility and mobile controls.
```

[Where the creator shared it](https://x.com/vib3coded/status/2134602124625387756)

<sub>The game and its prompt belong to @vib3coded. Preview recorded by us. [Ask for a change or removal](https://github.com/evorjh/awesome-games-made-with-ai/issues/new?template=change-or-removal.yml).</sub>
