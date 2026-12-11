# DigiBoard

A drawing board that several people can use at the same time. Create a room, share its link, and everyone sees each stroke, shape and message as it happens.

## Features

- Rooms with a shareable link and a list of who is in the room
- Freehand drawing, shapes, an eraser and a select tool
- Stroke colour, fill colour, line width and canvas background settings
- Live cursors: you see where everyone else is pointing
- Undo and redo
- Paste an image straight onto the board, or pick one from your files
- A minimap of the whole board, and download the board as an image
- Room chat in a window you can drag out of the way
- Light and dark themes

## How it works

Next.js does not keep WebSocket connections open on its own, so the app runs behind a small custom Express server (`server/index.ts`). That server serves the Next.js pages and runs Socket.io for the live parts.

| Event | What it does |
| --- | --- |
| `create_room`, `join_room`, `leave_room` | Room lifecycle and the user list |
| `draw`, `undo` | Sends each finished move to everyone in the room, and takes it back |
| `mouse_move` | Live cursor positions |
| `send_msg` | Room chat |

Each room keeps its moves on the server, so someone who joins late gets the board as it is now.

## Stack

Next.js, TypeScript, React, Express, Socket.io, Recoil, Tailwind CSS, Framer Motion.

## Run it locally

You need Node.js 18 or newer and pnpm.

```bash
pnpm install
pnpm dev
```

Then open http://localhost:3000.

### With Docker

```bash
docker build -f dockerfile -t digiboard .
docker run -p 3000:3000 digiboard
```

## Project layout

```
app/        Next.js routes (home, room, settings)
modules/    Feature code for the home page and the room (board, toolbar, chat)
common/     Shared components, hooks, state and types
server/     Express + Socket.io server
```
