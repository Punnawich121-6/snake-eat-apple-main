# 🐍 Snake

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

The classic Snake game in two versions: a simple single-player canvas game, and an online multiplayer version with lobbies and rooms.

## Versions

| Version | Entry point | Description |
|---|---|---|
| Single player | `snake.html` | Canvas-based Snake — eat apples, grow, avoid walls |
| Multiplayer | `object/` | Real-time rooms over Socket.IO, keyboard and swipe controls, CRT-style UI |

## Run

**Single player:** open `snake.html` in a browser.

**Multiplayer:**
```bash
npm install
node object/backend/server.mjs
```

Then open [http://localhost:3000/frontend/snake.html](http://localhost:3000/frontend/snake.html).
