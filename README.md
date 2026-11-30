# Sketchroom

A real-time collaborative whiteboard built with React, the Canvas API and WebSockets. Several people can draw on the same board at once, see each other's cursors and selections live, keep working offline, and undo their own changes without wiping out anyone else's.

Everything is hand-built, with no CRDT library or hosted sync service, so the interesting parts are all in this repo and easy to read.

## Features

- Pen (smooth, pressure-style strokes via `perfect-freehand`), rectangle, ellipse, arrow, eraser, select and pan tools
- Move, restyle and delete shapes, with shift-click and marquee selection
- Infinite canvas with trackpad pan and pinch zoom
- Live cursors, name tags, in-progress strokes and selections from everyone in the room
- Per-person undo and redo that respects other people's edits
- Optimistic updates: your changes appear instantly, even on a slow connection
- Offline editing: changes queue up and sync when you reconnect
- Rooms by URL (`?room=my-team`), with boards saved to disk on the server
- Light and dark themes, plus keyboard shortcuts for every tool

## Running it

```bash
npm install
npm run dev          # web app on :5173, WebSocket server on :8787
```

Open http://localhost:5173 in two browser windows. Each window joins the room in the URL, so copy the link from the first window into the second.

To try the protocol without the server, open http://localhost:5173/?demo. It shows two clients side by side in one page with a network-delay slider and an offline switch.

```bash
npm test             # sync and undo tests (Node's built-in test runner)
npm run build        # type-check and build the web app into dist/
npm start            # one Node process serves dist/ and the WebSocket on :8787
npm run build:demo   # single-file split-screen demo in dist-demo/
```

### Deploying

The server is a long-running Node process holding WebSocket connections, so deploy it somewhere that supports that, such as Render, Fly.io, Railway or a VPS. Run `npm run build` and then `npm start`, and set `PORT` if the host needs it. Serverless platforms like Vercel can't hold WebSockets open. If you want Next.js on Vercel, keep the `shared/` and `src/sync/` code and swap `SocketTransport` for a hosted provider such as Liveblocks or PartyKit.

## How it works

```
shared/
  types.ts        Shape, Op, Presence and the wire protocol
  doc.ts          applyOps(): the one function that changes a board
  room.ts         The authority: orders transactions and broadcasts them
server/
  index.ts        HTTP + WebSocket server, one Room per board, JSON persistence
src/
  sync/
    transport.ts  SocketTransport (with reconnect) and MemoryTransport (demo/tests)
    client.ts     SyncClient: optimistic state, presence, undo/redo
  canvas/
    Board.tsx     Canvas component: tools, gestures, camera, keyboard
    render.ts     Drawing shapes, grid, selections and cursors
    geometry.ts   Bounds and hit-testing
  ui/             Toolbar, style panel, people list, toasts
  SplitDemo.tsx   Two clients and an in-page Room
tests/
  sync.test.ts    Convergence, conflicts, undo and offline sync
```

### Operations, not snapshots

A board is a map of shapes. Every change is one of three operations: `add` a shape, `update` some of its properties, or `remove` it. Clients send operations in transactions, and the server's `Room` gives each transaction a sequence number, applies it and broadcasts it to everyone, including the sender as its acknowledgement.

Updates are last-writer-wins per property, in server order. If Alice changes a shape's colour while Bob moves it, both changes survive. If both move it, the move that reaches the server last wins. Operations on shapes that no longer exist are ignored, so a late move on a deleted shape is harmless.

### Optimistic updates

`SyncClient` keeps two layers:

- **confirmed**: the board as the server has acknowledged it
- **pending**: local transactions that haven't come back from the server yet

What you see is `confirmed + pending`. Local edits show instantly. When someone else's change arrives, it's applied to `confirmed` and your pending edits are replayed on top. When your own transaction echoes back, it moves from pending to confirmed. This works because every client applies the same operations in the same server order, so all of them converge. The convergence test checks exactly that.

Set the demo's network delay to 1000 ms to watch it happen.

### Undo across users

This is the hard part. A shared undo stack would let Bob undo Alice's work, which nobody wants. A naive per-user stack is also wrong: if Alice moves a box, Bob moves it again, and Alice presses undo, replaying her old "move back" would yank the box away from where Bob put it.

Sketchroom uses **per-user selective undo with a conflict check**:

1. Each change records its forward operations and its inverse, computed against the board at that moment (`invert()` in `client.ts`).
2. A drag or erase gesture sends many intermediate updates but records a single history entry, so one undo reverses the whole gesture.
3. Before applying an inverse, `rebase()` checks each property: **is it still what you set it to?** If yes, it's reversed. If someone else has changed it since, that part is skipped and their edit stands.
4. Undoing an add removes the shape only if it still exists. Undoing a remove restores it only if nobody else has.
5. When something is skipped, a notice names who changed it (the client tracks the last editor of each shape).
6. The operations an undo actually applied become the redo entry, so redo follows the same rules.

The result is that undo never destroys someone else's work, and you always get feedback when it can't do what you asked.

### Presence

Cursors, in-progress drawings and selections travel as presence messages, throttled to about 25 per second. They're broadcast but never stored, so a half-drawn stroke can't end up in the saved board. A stroke becomes a real `add` operation when you lift the pen.

### Reconnecting

`SocketTransport` reconnects with exponential backoff and jitter. On reconnect, the server sends a fresh snapshot and the client resends everything still pending. Operations set values rather than adjusting them, so if the server applied a transaction just before the connection dropped, resending it changes nothing.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| V, H, P, R, O, A, E | Select, pan, pen, rectangle, ellipse, arrow, eraser |
| Space + drag | Pan |
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Shift + Z, Ctrl + Y | Redo |
| Ctrl/Cmd + A | Select all |
| Delete / Backspace | Delete selection |
| Shift while drawing | Square shapes, 15° arrow angles |

## Ideas for extending it

- Resize handles and rotation for selected shapes
- A text tool and sticky notes
- Fractional indexing for z-order, so "bring to front" can't collide
- Replace the JSON files with SQLite or Redis, and add authentication per room
- Swap the custom protocol for Yjs and compare the code it removes against the control it costs
- Export the board as PNG or SVG
