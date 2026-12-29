<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ghost-language/.github/raw/HEAD/profile/images/banner-dark.svg">
  <img alt="Programs in Ghost. Games with Lumen. Wisp, a ghost drawn in dots, watches a small light." src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/banner-light.svg" width="100%">
</picture>
</p>

**[Ghost](https://github.com/ghost-language/ghost)** is a small, fast scripting language that is a joy to read and write.
**[Lumen](https://github.com/ghost-language/lumen)** is a 2D game engine for it, with an app to make games in.
The ghost watching the light is Wisp, our mascot.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/ghost-language/.github/raw/HEAD/profile/images/ghost-dark.svg"><img alt="" src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/ghost-light.svg" width="28" align="top"></picture> Ghost

Ghost runs scripts, web servers and apps in the terminal by itself, and it is made to live inside other programs, such
as games. This is a whole website:

```tsx
import { Route, listen } from "ghost:http";

const haunts = ["attic", "cellar", "library"];

Route.get("/", () => (
    <ul>
        {haunts.map(place => <li>{place}</li>)}
    </ul>
));

console.log(`Haunting ${listen(8000).url}`);
```

- **Familiar.** Classes, arrow functions, `async` and `await`, and tags read as they do in JavaScript. Types are optional.
- **Complete.** Files, dates, JSON, a web server, `fetch()` and tests come with it. So do a formatter and a checker.
- **Helpful.** Errors say what went wrong, what the values were, and what would fix it.

On Windows, [download the latest release](https://github.com/ghost-language/ghost/releases/latest). On macOS and Linux, install it with:

```bash
curl -fsSL https://github.com/ghost-language/ghost/raw/HEAD/install.sh | sh
```

**[Take the tour](https://github.com/ghost-language/ghost/blob/HEAD/docs/tour.md)** ·
[Reference](https://github.com/ghost-language/ghost/tree/HEAD/docs/reference) ·
[Embed it in Rust](https://github.com/ghost-language/ghost/blob/HEAD/docs/embedding.md) ·
[Source](https://github.com/ghost-language/ghost)

## <img alt="" src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/lumen.png" width="28" align="top"> Lumen

Lumen gives Ghost a game loop, a renderer, input and sound, so a whole game can be written in Ghost and nothing else.

```ts
import "lumen:keyboard";
import { Image } from "lumen:image";

const wisp = new Image("wisp.png");
let x = 100;

function update(dt) {
    if (keyboard.isDown("right", "d")) { x += 120 * dt; }
}

function draw() {
    wisp.draw(x, 100);
}
```

**Lumen Studio** is the app to make games in. It has editors for code, sprites, maps, particles, sound effects and music.
Save a file, and the running game picks it up. When the game is done, build it for macOS, Windows and Linux.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ghost-language/.github/raw/HEAD/profile/images/studio-dark.webp">
  <img alt="The code and the map of a role-playing game, side by side in Lumen Studio" src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/studio-light.webp" width="100%">
</picture>
</p>

<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/ghost-language/.github/raw/HEAD/profile/images/studio-sprite-dark.webp"><img alt="A slime in the sprite editor, with its layers, frames and palette" src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/studio-sprite-light.webp" width="49%"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/ghost-language/.github/raw/HEAD/profile/images/studio-song-dark.webp"><img alt="A song of four tracks in the music editor" src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/studio-song-light.webp" width="49%"></picture>
</p>

Lumen is only built for Macs so far. On other systems,
[build it from source](https://github.com/ghost-language/lumen#building-lumen). On a Mac, install Lumen Studio and the
`lumen` command with:

```bash
curl -fsSL https://github.com/ghost-language/lumen/raw/HEAD/install.sh | sh
```

**[Make your first game](https://github.com/ghost-language/lumen/blob/HEAD/docs/guides/first-game.md)** ·
[Lumen Studio](https://github.com/ghost-language/lumen/blob/HEAD/docs/editor.md) ·
[Examples](https://github.com/ghost-language/lumen/tree/HEAD/examples) ·
[Source](https://github.com/ghost-language/lumen)

## Say hello

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ghost-language/.github/raw/HEAD/profile/images/wave-dark.svg">
  <img alt="Wisp waves" src="https://github.com/ghost-language/.github/raw/HEAD/profile/images/wave-light.svg" width="80" align="right">
</picture>

Both projects are written in Rust, and free to use under the MIT license. Found a bug, or have an idea? Open an issue
for [Ghost](https://github.com/ghost-language/ghost/issues) or [Lumen](https://github.com/ghost-language/lumen/issues).
