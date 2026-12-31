# Living CTF

[![A round space station with a market, a garden and a landing deck](media/station.jpg)](media/living-ctf.mp4)

**Watch it (67 seconds):** [with voices](media/living-ctf.mp4) or [without voices](media/living-ctf-no-voice.mp4). Both have subtitles.

A concept for an interactive hacking game that you set up for a young person. They learn by living in the story.

A normal CTF (capture the flag) is a list of puzzles: solve one, paste the flag, take the next. In a living CTF the player is the pilot of a ship. The ship talks to the world through a real API, and the player builds it. People call on the radio, places open as the story moves, and hacking is how you help them.

We built one at home for a single player, who is still playing it. This repository describes the idea so that others can make their own. It has no code and no spoilers from our game.

## What is different

- **Players build their own interface.** The game gives them an API, not a finished app. The ship is a small program that they write and keep improving.
- **Commands are real.** Players move by typing an HTTP request, so they learn APIs by using them.
- **Flags change the world.** A solved puzzle opens a place, changes a conversation or brings a new call.
- **It is made for someone.** The story and the difficulty can follow one player or a small group.
- **AI helps you build, not cheat.** The player can build the ship with an AI assistant, but the assistant does not solve the puzzles.

## Read more

1. [How the game works](docs/how-it-works.md)
2. [How it teaches](docs/teaching.md)
3. [A small example](docs/example.md)
4. [Make your own](docs/make-your-own.md)
5. [Set it up for a young player](docs/for-young-players.md)

## About the pictures and the film

The places and the two characters come from the game we made at home. The dialogue, the puzzle and the alarm in the film were written for this page, so they spoil nothing.

- The green cockpit is the ship built by our player. It is their work, shown here as an example.
- The other pictures were made with AI image tools.
- The characters are layered 2D drawings that we animate in the browser. Their mouths follow the volume of the voice.
- The voices are synthetic, made with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), an open model (Apache 2.0).
- The film was assembled with a web page, Playwright and FFmpeg.

## License

Except for the green cockpit, which belongs to the player who built it, the text, pictures and film are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it, change it and share it, with credit. If you make a game from it, open an issue and tell us about it.

Written with help from an AI assistant.
