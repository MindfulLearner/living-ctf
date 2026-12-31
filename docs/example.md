# A small example

This scene was invented for this page. It is not from our game.

**The setting.** You keep a chain of lighthouses running. Your control panel talks to them by radio.

**The call.** Ada, who looks after the north light, says: "The north light went out at midnight. The log says that I turned it off, but I was asleep."

**The move.** You have to go there first:

```sh
curl -X POST http://radio.example/travel -d '{"to": "north"}'
```

The radio answers that you have arrived, and gives you a guest login for the lighthouse computer.

**The puzzle.** On that machine, the player:

1. finds the log and sees that Ada's account logged in at midnight;
2. notices that the login came from an unknown machine;
3. discovers that Ada's password was written in a file that everyone can read;
4. finds the flag next to it.

**The lesson.** Logs tell a story, and file permissions matter. Nobody has to say it: the player has just seen it happen.

**The change.** The player sends the flag. The north light comes back on the map, Ada thanks them and changes her password. Then she remembers that the south light uses the same one. A new place opens.

**The build task.** The radio now offers `GET /lights`. The player's panel does not show it yet, so that is the next thing to build.
