# Blood on the Clocktower — Multiplayer

Host a game from one laptop and let players join from their phones. This unofficial extension of [Town Square](https://github.com/bra1n/townsquare) adds multiplayer rooms, private roles, chat, and voting to the original Grimoire. Open a panel, make a choice, and close it to return to the same board.

**[Download the ZIP](https://github.com/20120217Aryan/Blood-on-the-clocktower-game-Multiplayerversion/archive/refs/heads/main.zip)** · [Player guide](HOW-TO-PLAY.txt) · [Server documentation](multiplayer/README.md) · [Single-device offline edition](https://github.com/20120217Aryan/Blood-on-the-clocktower-game-)

## Host your first game

Only the host needs [Node.js 22 or later](https://nodejs.org/). Players use a browser. The server runs without an npm install.

1. Extract the ZIP. On Windows, double-click **`START-MULTIPLAYER.cmd`**. On any platform, you can instead run `node multiplayer/server.cjs` from the project root.
2. Open [localhost:8080](http://localhost:8080) on the host computer. Keep the terminal open and the computer awake.
3. Press **J** or select **Online room**. Create a room as the Storyteller, labeled **God** in the interface.
4. Set the role bag **before anyone joins**. The default is a seven-player Trouble Brewing game. Choose a balanced setup for 5–15 players or a custom bag of 5–20 distinct characters with exactly one Demon.
5. Connect everyone to the same Wi-Fi and share the **player invite**. Each player draws a role when they join and can check it under **My role**.

**If a phone cannot connect**, check that the invite uses the host’s network address. On a phone, `localhost` points to the phone itself. Some campus and guest Wi-Fi networks also block connections between devices.

## At the table

| During play | Storyteller | Players |
| --- | --- | --- |
| Setup | Review actual roles, adjust shown roles, and move seats | See their own shown character and ability |
| Night | Read choices and resolve abilities | Submit up to three targets |
| Day | Manage nominations, close ballots, and mark deaths | Nominate while alive, vote, and use a ghost vote after death |
| Game end | Set the phase to **Finished** and select **Reveal all roles** | Review the revealed characters and teams |

Votes become visible when the Storyteller closes the ballot. A dead player spends their ghost vote only if they vote **yes**. The Storyteller handles ties, executions, special voting rules, and night information. Original Grimoire reminders stay local to the Storyteller.

## How synchronization works

- [`overlay.js`](multiplayer/overlay.js) connects the multiplayer panels to the original Vue board. Seat moves, character edits, and life-status changes synchronize without loading another page.
- [`client.js`](multiplayer/client.js) polls the room API and updates the board, private role view, chat, and ballot.
- [`server.cjs`](multiplayer/server.cjs) shuffles the role bag, processes actions, and returns a view tailored to each participant. Town chat is shared. Direct messages appear only for their participants in the app.

## Saved rooms and privacy

Use **Resume saved room** in the same browser at the same site address. Clearing browser storage can remove access. There is no account-based recovery.

Keep `multiplayer/data/` private and back it up with the server stopped. It contains room credentials, roles, and chat. The server operator can read stored messages, including DMs. Messages are not end-to-end encrypted.

## Run with Docker

From the repository root, build the image and attach a named volume so room data survives container replacement.

```sh
docker build -t clocktower-rooms .
docker run --rm -p 8080:8080 -v clocktower-data:/app/multiplayer/data clocktower-rooms
```

For players on different networks, use a persistent Node.js host with HTTPS. Set `PUBLIC_URL` to the public HTTPS address, configure `PORT` for your host, and mount private storage at `/app/multiplayer/data` in the container. A GitHub Pages site alone cannot run the room server.

## Run the tests

The server suite also checks the standalone offline build. For this test only, place [`Clocktower-Offline.html`](https://github.com/20120217Aryan/Blood-on-the-clocktower-game-/blob/main/Clocktower-Offline.html) from the offline edition in the repository root.

```sh
node multiplayer/test.cjs
```

The browser interface tests use jsdom. Run these from the repository root.

```sh
npm install --prefix multiplayer
node multiplayer/client.test.cjs
node multiplayer/original.test.cjs
node multiplayer/overlay.test.cjs
```

See the [verification notes](multiplayer/VERIFICATION.txt) for test coverage. Browser appearance, play across physical devices, and public HTTPS hosting remain unverified.

## Credits and license

Multiplayer overlays and room server by [Aryan Dahiya](https://github.com/20120217Aryan), built on [Steffen Baumgart’s Town Square](https://github.com/bra1n/townsquare). See the [upstream acknowledgements](UPSTREAM-README.md) for artwork and font credits and the [GNU GPL v3 license](LICENSE) for software terms.

*Blood on the Clocktower* belongs to Steven Medway and The Pandemonium Institute. This is an unofficial fan project.
