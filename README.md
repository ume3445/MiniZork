# Mini Zork

Inspired by the classic text adventure [Zork](https://en.wikipedia.org/wiki/Zork).

I built this as a small Java text adventure where you move between rooms, pick up and drop items, and put things into containers. I wrote it to practice core object-oriented design in a simple game loop.

<p align="center">
  <img src="docs/demo.gif" alt="Playing Mini Zork: walking from the hallway to the kitchen, taking items from a chest, carrying gold to the bedroom and putting it in a desk" width="800">
</p>

*A real playthrough: grab the knife, take gold out of the chest, walk to the bedroom, stash the gold in the desk, and pick up the Advil.*

The project uses:

- Inheritance (`ContainerItem` extends `Item`)
- Polymorphism (a container is an item, so rooms and inventories treat both the same way)
- The Composite design pattern (containers hold items, including other containers)

## The map

```
        kitchen  ---east---  hallway
           |                    |
         south               south/north
           |                    |
        bedroom  ---east---  playroom
```

You start in the hallway. Every room is connected both ways.

## How to run

You need a real JDK installed (macOS's default `/usr/bin/java` stub is not enough). Point `JAVA_HOME` at your JDK if needed, then:

```bash
cd Source-Code
javac *.java && java Driver
```

## Commands

| Command | What it does |
|---|---|
| `look` | Show the current room and what is in it |
| `examine <item>` | Show an item's type and description (for a container, what is inside) |
| `go <north\|south\|east\|west>` | Move to the connected room |
| `take <item>` | Pick an item up from the room |
| `take <item> from <container>` | Take an item out of a container in the room |
| `put <item> in <container>` | Put an item from your inventory into a container in the room |
| `drop <item>` | Drop an item in the current room |
| `inventory` | List what you are carrying |
| `help` / `quit` | Command list / exit |

Successful moves and pickups are silent, so use `look` and `inventory` to see what changed.
