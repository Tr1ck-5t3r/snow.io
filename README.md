# snow.io

snow.io/
│
├─ client/                          # React + R3F (Vite)
│  ├─ index.html
│  ├─ package.json
│  ├─ vite.config.js
│  ├─ public/
│  │  ├─ textures/
│  │  │  ├─ ground.png
│  │  │  └─ wall.png
│  │  ├─ models/
│  │  ├─ ui/
│  │  │  └─ crosshair.svg
│  │  └─ icons/
│  │
│  └─ src/
│     ├─ main.jsx
│     ├─ App.jsx
│     │
│     ├─ config/
│     │  ├─ constants.js           # speeds, gravity, tick rates
│     │  └─ network.js             # endpoints, room names
│     │
│     ├─ game/                     # Game orchestration
│     │  ├─ Game.jsx               # Mounts scene + systems
│     │  ├─ GameLoop.js            # Fixed tick & delta handling
│     │  └─ GameContext.js         # Global refs (player, room)
│     │
│     ├─ scene/                    # World layout
│     │  ├─ Scene.jsx
│     │  ├─ Lighting.jsx
│     │  └─ Sky.jsx
│     │
│     ├─ world/                    # Static world geometry
│     │  ├─ Ground.jsx
│     │  ├─ Walls.jsx
│     │  ├─ Obstructions.jsx
│     │  └─ WorldBounds.js
│     │
│     ├─ player/
│     │  ├─ Player.jsx             # Local player entity
│     │  ├─ RemotePlayer.jsx       # Other players
│     │  ├─ FPSCamera.jsx
│     │  └─ PlayerModel.jsx
│     │
│     ├─ input/
│     │  ├─ useKeyboard.js
│     │  ├─ useMouse.js
│     │  └─ useInput.js            # Unified input state
│     │
│     ├─ movement/
│     │  ├─ useMovement.js         # Delta-based movement
│     │  ├─ useGravity.js
│     │  └─ useCollision.js        # AABB / Rapier wrapper
│     │
│     ├─ physics/                  # Optional (Phase 2)
│     │  ├─ PhysicsWorld.jsx
│     │  └─ RapierConfig.js
│     │
│     ├─ net/
│     │  ├─ colyseusClient.js
│     │  ├─ useNetwork.js
│     │  ├─ prediction.js
│     │  └─ interpolation.js
│     │
│     ├─ ui/                       # HTML overlays
│     │  ├─ Menu.jsx
│     │  ├─ HUD.jsx
│     │  ├─ Crosshair.jsx
│     │  └─ LoadingOverlay.jsx
│     │
│     ├─ utils/
│     │  ├─ math.js
│     │  ├─ aabb.js
│     │  ├─ time.js
│     │  └─ ids.js
│     │
│     └─ styles/
│        ├─ game.css
│        └─ ui.css
│
├─ server/                          # Colyseus server
│  ├─ package.json
│  ├─ tsconfig.json
│  └─ src/
│     ├─ index.ts                  # Server entry
│     │
│     ├─ rooms/
│     │  └─ GameRoom.ts            # Authoritative game loop
│     │
│     ├─ schema/
│     │  ├─ PlayerState.ts
│     │  └─ GameState.ts
│     │
│     ├─ simulation/               # Server-side movement logic
│     │  ├─ movement.ts
│     │  ├─ collision.ts
│     │  └─ world.ts
│     │
│     ├─ config/
│     │  └─ constants.ts
│     │
│     └─ utils/
│        ├─ math.ts
│        └─ validateInput.ts
│
├─ shared/                          # Client + server shared logic
│  ├─ constants.ts
│  ├─ input.ts                     # Input schema
│  ├─ movement.ts                  # Deterministic movement
│  └─ collision.ts
│
├─ .gitignore
├─ README.md
└─ pnpm-workspace.yaml             # optional monorepo


1️⃣ Static world (ground + walls)
2️⃣ FPS camera + pointer lock
3️⃣ Delta-based movement
4️⃣ AABB collisions
5️⃣ Colyseus sync
6️⃣ Prediction & smoothing
7️⃣ Physics (optional)