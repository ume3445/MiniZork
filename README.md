# Mini Zork

Inspired by the classic text adventure [Zork](https://en.wikipedia.org/wiki/Zork).

I built this as a small Java text adventure where you move between rooms, pick up and drop items, and put things into containers. I wrote it to practice core object-oriented design in a simple game loop.

The project uses:

- Inheritance
- Polymorphism
- The Composite design pattern

## How to run

You need a real JDK installed (macOS's default `/usr/bin/java` stub is not enough). Point `JAVA_HOME` at your JDK if needed, then:

```bash
cd Source-Code
javac *.java && java Driver
```

Type `help` in the game for the list of commands.
