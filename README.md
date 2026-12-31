# Living CTF

A concept for a hacking game that teaches by letting you live in it.

A normal CTF (capture the flag) is a list of puzzles: solve one, paste the flag, take the next. In a living CTF you are the pilot of a ship. Your ship talks to the world through a real API, and you build that ship yourself. People call you on the radio, places open as the story moves, and hacking is how you help them.

We built one at home for a single player, who is still playing it. This repository describes the idea so that others can make their own. It has no code and no spoilers from our game.

## What is different

- **You build your own interface.** The game gives you an API, not a finished app. Your ship is a small program that you write and keep improving.
- **Commands are real.** You move by sending an HTTP request that you typed, so you learn APIs by using them.
- **Flags change the world.** A solved puzzle opens a place, changes a conversation or brings a new call.
- **It is made for someone.** The story and the difficulty can follow one player or a small group.
- **AI helps you build, not cheat.** The player can build the ship with an AI assistant, but the assistant does not solve the puzzles.

## Read more

1. [How the game works](docs/how-it-works.md)
2. [How it teaches](docs/teaching.md)
3. [A small example](docs/example.md)
4. [Make your own](docs/make-your-own.md)

## License

The text is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it, change it and share it, with credit. If you make a game from it, open an issue and tell us about it.

Written with help from an AI assistant.
