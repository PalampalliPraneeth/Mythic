# Mythic Frontiers — Online Multiplayer

A runnable Node.js + Socket.IO multiplayer starter for up to six human players. Includes responsive UI, individual themes, room codes, ready checks, shared server state, turn validation, dice, resource balances, building, bank trading, development-card action, and table chat.

## Requirements
- Node.js 18 or newer
- npm

## Run locally
```bash
npm install
npm start
```
Open http://localhost:3000. For a multiplayer smoke test, open the URL in two or more browser windows/devices. To play over the internet, deploy to a Node.js host that supports persistent WebSocket connections and share the public URL.

## How to play
1. Enter a name and choose a capacity from 2 to 6.
2. Choose your personal theme and match settings.
3. Host clicks **Create room** and shares the generated code.
4. Friends enter their names and code, then click **Join room**.
5. Everyone clicks **Ready up**; the host clicks **Start game**.
6. On your turn, roll once, then use build/trade/card actions, then end your turn.

## Controls
- Create room / Join room: creates or joins an in-memory lobby.
- Copy invite: copies the room code where clipboard permission is available.
- Capacity: configures 2–6 player slots.
- Themes: each player can select a different theme locally; their choice is also stored on the server.
- Visual style: presentation preference selector (not yet separate 3D render pipelines).
- Victory target: determines the score threshold.
- Turn timer: stored in room settings; countdown enforcement is not implemented yet.
- Map generation / Randomize map: selects terrain preset used when the game starts.
- Ready up / Start game: readiness toggle and host-only start requiring 2+ players and all ready.
- Roll dice / End turn: server validates current turn and one roll per turn.
- Build road / Settlement / City: server checks costs; settlement and city add victory points.
- Draw card: checks resource cost and awards one point as a simplified starter rule.
- Bank trade: exchanges four of one resource for one of another.
- Hex click: shows selected tile details in the activity log.
- Table chat: broadcasts messages to all room members.
- Sound: UI toggle only; no audio assets are bundled.

## Scope and limitations
This is a real networked multiplayer starter, not a finished commercial board-game rules implementation. Rooms live in server memory and disappear on server restart. No accounts, database, matchmaking, reconnect/resume, persistent match history, production moderation, rate limiting, or anti-cheat hardening. The game uses simplified original starter mechanics rather than a faithful Colonist ruleset. The board is a CSS hex presentation with depth styling, not a full Three.js scene. Resource gains are currently simplified random gains after non-seven rolls; production based on settlements adjacent to numbered hexes is a future gameplay milestone.

## Deployment
Use a Node.js service that supports Socket.IO/WebSockets; static-only hosting is insufficient. Configure HTTPS/WSS through the host. Before public launch, add durable storage, authentication, reconnect tokens, room expiration, server-side rate limits, moderation, and automated tests.
