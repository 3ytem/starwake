# Starwake

A single-file space-city game: fly, land, walk the stations and cities, build, trade, and take quests.

**Play:** https://3ytem.github.io/starwake/

## Multiplayer

Press **O** in game to open the multiplayer panel.

- **Host a room** to get a short room code.
- **Join a room** with the code a friend shares.

Co-op presence runs over WebRTC using PeerJS's free cloud broker. There is no account and no game server of ours: the host keeps the room open, and everyone sees the other explorers on foot in the same system. If the host leaves, the room closes.

## Controls

The pause menu (**Esc**) lists everything. The essentials:

- **W A S D** walk, **mouse** look, **Space** jump / jetpack
- **E** interact, **V** first / third person
- **M** map, **Tab** inventory, **O** multiplayer
- **Esc** pause and settings

## Notes

The game is one self-contained HTML file. The multiplayer library is loaded on demand the first time you open the multiplayer panel, so the rest of the game works offline.
