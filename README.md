# Planned Economy

A small Soviet city builder that runs in the browser, on phones and computers.

**Play:** https://aggiejarvis-ops.github.io/planned-economy/

To play live with friends: Multiplayer, Play live with friends, Create a room, then send them the link. Up to four players, each in their own town, on one shared clock.

Browsers connect to each other directly using [PeerJS](https://peerjs.com) (`peerjs.min.js`, MIT license). When a network blocks that, messages go through a public MQTT relay, encrypted with a key made from the room code. Towns are saved in each player's own browser.
