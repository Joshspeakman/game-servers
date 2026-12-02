# game-servers

The online servers for these Mac (and PC) ports, ready to run on **Fly.io** or **Edgegap**, or on any computer.
None of the games has a server built in, and their launchers keep no account, key or token: someone in your group
runs a server, and everyone pastes its address into their launcher.

| Game | Server | Port | In the launcher |
|---|---|---|---|
| GoldenEye 007 (goldeneye-uplink) | `servers/goldeneye-uplink` | TCP 2360 | **Match Server**; the **Online** tile has Listing, Password and **Find a Game** |
| Rainbow Six (rainbow-six-macos) | `servers/rainbow-six-relay` | TCP 2346 | Multiplayer, **Relay**; a host's Listing, Room Name and Password; a joiner's **Find a Game** |
| TimeSplitters 2 / Future Perfect (timeslip) | `servers/recompose-online-server` | UDP 27630 | Play Together, Through an online server: **Server address**; Listing, Session name, Password; **Find a Game** |
| Diablo II (diablo-2-macos) | `servers/diablo-2-relay` | TCP 4000 | Multiplayer, Type: Online Server: **Server**; Listing, Room Name, Password; **Find a Game** |
| Delta Force 1 and 2 (delta-force-macos) | `servers/delta-force-relay` | UDP 3568 | Multiplayer, Online: Online Server: **Server**; Listing, Room Name, Password; **Find a Game** |

The launchers' room rows (Listing, Room Name, Password, Find a Game) come with each game's next release; until then
these servers take the launchers already out there as they are (private rooms, joined by code). TimeSplitters' Windows
and Linux launcher and Rainbow Six's Windows and Linux launcher join by code; their room rows follow.

Every server is Python 3 with the standard library only, and holds many rooms at once: a host gets a room code and
friends join with it. A host can make a room **Public**, so it shows under **Find a Game** in every launcher using the
same server, and give it a **Password**: launchers send only a hash of it (SHA-256 of `room:` and the password, 16 hex
digits), so the server never sees the password itself.

## Running one

- **Fly.io** (always on, about the price of a dedicated IPv4 a month): [docs/FLY.md](docs/FLY.md)
- **Edgegap** (started when you want it, near your players, billed by the minute; it stops itself when nobody has
  been on it for ten minutes): [docs/EDGEGAP.md](docs/EDGEGAP.md)
- **Your own computer**: `python3 servers/<server>/<its .py> --port <its port>`, with that port forwarded to it
  (TCP or UDP as above). Players then use your public address.

Each folder's own README or SERVER.md, and the tests beside each server (`python3 -m unittest`), say more.

## Licenses and sources

Each server folder is a copy of the server in its game's repository and carries that repository's license:
`recompose-online-server` is GPL-3.0 (from recompose), the others MIT. The workflow and the guides here are MIT.
