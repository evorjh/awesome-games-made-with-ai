# Pocket Salvage

**[▶ Play Pocket Salvage](https://amusehall.com/games/pocket-salvage/)** · [Original post](https://github.com/lappemic/awesome-ai-built-games/issues/49)

<a href="https://amusehall.com/games/pocket-salvage/"><img src="https://media.amusehall.com/pocket-salvage/preview.webp?v=e62d69c2b8" alt="Pocket Salvage by @RaresKeY and @dalejmooney" width="100%"></a>

- **Made with:** Claude, Codex
- **Where they name the AI:** [“Claude, Codex, Dale&#39;s custom https://bitwright.app/ for art”](https://github.com/lappemic/awesome-ai-built-games/issues/49)
- **Creators:** [@RaresKeY](https://github.com/RaresKeY), [@dalejmooney](https://github.com/dalejmooney)
- **Genre:** Arcade, Puzzle
- **Plays on:** Computer
- **Price:** Free
- **Controls:** A and D to move, W and S to raise and lower, Space to grab, E to swap heads, or a gamepad
- **Likes on the original post:** Unknown

Drive a swinging scrapyard crane, swap between a magnet and a claw, and sort steel, copper and rubber into bins before the clock runs out.

[Play notes →](https://amusehall.com/games/pocket-salvage/)

[How the creators made it →](https://amusehall.com/games/pocket-salvage/#making-of)

## Multiple prompts

### Original request

```text
prepare a rope submodule for Pocket Salvage: control a magnetic crane, collect scrap, and sort it before the timer expires.
from white approach and plug and prosper first take the code and then copy it, then from the more refined one make a submodule we can use in the game in the repo for rope physics and a lab to showcase it
also make official name Pocket Salvage, do not change repository name though so upstream remains like before, do it in README, design, specs and whatnot

also after you are done with those and they are pushed and commited

make the physics subsystem itself for objects, let's make a simple masked physics to objects, the magnet, etc...

then after that let's make these rules explicit in README and my local AGENTS.md: always rebase when origin is forward before push, always keep all work if conflict resolution is simple, else if conflicting such that an AI cannot keep all work or the direction is bifurcating stop and ask user direction
```

[Where the creator shared it](https://github.com/RaresKeY/pocket-salvage/blob/main/prompts/source/pocket-salvage.md)

### Physics clarification

```text
we can delay that as just subsystem that does it, we want colision box, mask to hide parts behind for now, as for other boxes for physics keep separate, we want to make the submodule that would let use use these not the boxes themselves for now btw
```

[Where the creator shared it](https://github.com/RaresKeY/pocket-salvage/blob/main/prompts/source/pocket-salvage.md)

<sub>The game and its prompt belong to @RaresKeY and @dalejmooney. Preview recorded by us. [Ask for a change or removal](https://github.com/evorjh/awesome-games-made-with-ai/issues/new?template=change-or-removal.yml).</sub>
