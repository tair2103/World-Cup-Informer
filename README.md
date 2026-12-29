# World Cup Informer

A subscription system for live sports updates. Users join a game's channel, report events from a file, and receive every update that other users send to that channel. Built as a pair project for a systems programming course in the Software Engineering program at Ben-Gurion University.

## How it works

```mermaid
flowchart LR
    C1["C++ client"] <-->|STOMP over TCP| S["Java server"]
    C2["C++ client"] <-->|STOMP over TCP| S
    S <-->|SQL over TCP| P["Python SQL server"]
    P --> DB[("SQLite")]
```

- **Java server:** implements the STOMP 1.2 messaging protocol and forwards each report to the channel's subscribers. It runs in one of two modes: a thread per client, or a reactor with a thread pool and non-blocking I/O.
- **C++ client:** uses two threads, one for keyboard input and one for messages from the server, with a mutex around the shared state.
- **Python SQL server:** runs the SQL commands it receives and stores users, login history and reports in SQLite.

## Running it

Requires a Linux environment (WSL works on Windows) with Python 3, a JDK (8 or later), g++, make and Boost. On Ubuntu:

```bash
sudo apt install default-jdk g++ make libboost-system-dev
```

Run each part in its own terminal, from the project's root folder, in this order.

**1. SQL server**

```bash
python3 data/sql_server.py
```

**2. STOMP server** (`tpc` for a thread per client, or `reactor`)

```bash
javac -d server/target/classes $(find server/src -name '*.java')
java -cp server/target/classes bgu.spl.net.impl.stomp.StompServer 7777 tpc
```

**3. Client** (open more terminals for more clients)

```bash
cd client
make
./bin/StompWCIClient
```

## Client commands

| Command | Action |
|---|---|
| `login 127.0.0.1:7777 alice pass` | Log in. A new username is registered automatically |
| `join Germany_Japan` | Subscribe to a game's channel |
| `report data/events1_partial.json` | Send the events in a file to the channel |
| `summary Germany_Japan alice out.txt` | Save the reports received from a user to a file |
| `exit Germany_Japan` | Leave the channel |
| `logout` | Disconnect from the server |

## What we wrote

The course provided the base networking classes in `server/.../srv`, the client's connection handler and event parser, and a skeleton of the SQL server. We wrote the STOMP protocol on both sides, the subscriptions and connections management, the client's logic, and the database layer.

## Known limitations

- Passwords are stored as plain text. A real system should store a salted hash instead.
- SQL commands are sent as text between the servers. Values are escaped, but parameterized queries would be safer.
