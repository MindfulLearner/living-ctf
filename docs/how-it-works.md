# How the game works

## The loop

1. A character calls on the radio and needs help.
2. You fly there by sending a command from your ship.
3. You look around, talk to people and find the machine to investigate.
4. You hack it, learn something and find a flag.
5. You send the flag by radio. The story moves, and something new opens.

A character calls:

![Two characters talk about harbor lights that went out at midnight](../media/call.gif)

You investigate:

![A terminal shows a log, a file that everyone can read, and the flag](../media/investigate.gif)

## The parts

**The radio** is a web API and the heart of the game. It knows where you are, what you have solved and who wants to talk to you. Everything else reads its state from there.

![The hangar, with a small ship and a workbench](../media/hangar.jpg)

**The ship** belongs to the player. It starts almost empty and shows whatever the player teaches it to show: position, messages, alarms, a map.

![The dock of the station, with a ship at the gate](../media/dock.jpg)

**The station** is a website where you meet characters, take jobs and spend what you earn. You find its address inside the game, once you have docked.

**The worlds** are real machines, isolated from everything else. Each has its own theme, people and kind of puzzle. A world stays closed until the story reaches it.

## A real ship

This is the ship of our player, who built it with an AI assistant and keeps improving it. It is a 3D cockpit in a web page. The screens read the radio, the gauges move and the coffee is always hot.

[![A green cockpit with screens, switches, a plant and a steaming mug](../media/ship.gif)](../media/ship.mp4)

Here the radio is off, so the screens show no signal and no secrets.

## The ship grows with the game

The radio publishes a list of what a ship should be able to do. When a new feature arrives, the list gets longer:

```json
{"id": "alarms", "door": "GET /status", "what": "Show the hull and any active alarm."}
```

The ship compares itself with the list. If something is missing, it can show an emergency: red lights, a siren and a message that says what to build. A software update becomes part of the story, and the player has a reason to write code.

![A red alarm says that a part is missing. The player adds it and the alarm stops](../media/alarm.gif)

## Characters and events

- Characters have voices, and they react when you solve something near them.
- Sometimes two characters talk to each other, and a call invites you to come and listen.
- A person can act as game master, sending a call or starting an emergency at the right moment.
