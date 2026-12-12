# Clocktower rooms

Run `START-MULTIPLAYER.cmd` on Windows with Node.js 22+ installed. No npm install is needed.
Open http://localhost:8080, create a room as God and share the player invite.
The original grimoire is available at /grimoire, with a link back to rooms.
Room controls now mount in overlays on the original grimoire. The original board is synchronized to the room.

Phones on the same Wi-Fi can use the LAN address printed in the terminal.
The laptop must remain awake and the server must keep running. Windows firewall
and campus Wi-Fi isolation may prevent other devices connecting. This has not
been tested from a second physical device.

For friends on different networks, deploy the folder to a persistent Node host
with HTTPS and a private persistent volume for multiplayer/data. Set PORT to the
host's assigned port. Do not expose a laptop HTTP port to the public internet.
Public deployment is not configured or verified in this package.

God assigns actual and shown roles, changes phases, marks deaths, restores ghost
votes, reads night choices, takes notes and closes ballots. Players see their
shown role, submit up to three night targets, nominate while alive, vote, and
message the town, God or another player. Votes are revealed when God closes them;
a dead player's yes vote then consumes their ghost vote. God handles vote timing,
ties, execution, ability effects, special voting rules and night information.
There is no automated rules engine, voice, video or AI doubt answering. Doubts go
to the human God. Notes and actual roles are private to God. Direct messages are
private to their participants, including against the God client; the server
operator can read persisted room data. Storage is not encrypted end to end.

Room credentials live in sessionStorage and a saved-room list in localStorage.
Refresh preserves the current view; Resume saved room restores a closed tab on
the same browser and website address. Clearing browser storage removes access.
There is no account-based recovery, kick,
room deletion UI, script import or automatic seating assignment yet. Keep
multiplayer/data private: it contains credentials, roles and chat. Back up this
folder with the server stopped. God's download is a review backup; no restore UI.

Run server tests: `node multiplayer/test.cjs`. Tests use isolated in-memory persistence.
For client DOM tests, install jsdom in multiplayer (`npm install --prefix multiplayer`)
and run `node multiplayer/client.test.cjs` and `node multiplayer/original.test.cjs`.
These are DOM tests, not visual or physical-device browser verification.
The original offline HTML remains usable without this server.

New rooms start with a balanced 7-player Trouble Brewing role bag. Before anyone
joins, God can set 5–15 players or choose a custom bag of 5–20 distinct characters
with exactly one Demon. Joins draw cryptographically shuffled roles without
replacement. Drunk receives an unused Townsfolk disguise. Balanced bags apply
the Baron's +2 Outsider setup adjustment. Other custom setup modifiers are manual.
God may still override assignments. Finished games have a Reveal all roles button;
players then see actual characters and teams. Notes and private choices stay private.
