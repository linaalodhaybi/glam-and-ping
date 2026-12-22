# Glam & Ping

A multiplayer desktop game in Java. Players race to name the cosmetics brand in the picture. University team project, King Saud University (IT328).

## How it works

- A socket server on port 4000 gives each player their own thread
- 2 to 4 players join a play room; the game starts when everyone is ready, or automatically after 30 seconds
- Six rounds of up to 60 seconds, in random order
- The first correct answer earns 10 points, and the highest score wins

## Built with

Java, Swing, TCP sockets, and threads.

## Run it

Needs JDK 10 or later. From the project folder:

```bash
javac -d out *.java
java -cp out NewServer
```

Then start one client per player, each in a new terminal:

```bash
java -cp out com.mycompany.networkphase2.ClientGUI
```

The client connects to `localhost`. Brand names and logos belong to their owners.

## Team

Original repository: [roseal3tb/IT328](https://github.com/roseal3tb/IT328).
