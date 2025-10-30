# TypeScript CRUD Starter (API + Minimal TODO UI)

A very simple TypeScript CRUD project using Express. It provides:
- An in-memory CRUD API for generic `items`
- A dedicated TODO List API under `/todos`
- A tiny static web UI at `/` for managing TODOs

This is ideal for learning the CRUD flow end-to-end without database setup.

## Tech Stack
- Node.js + Express (CommonJS runtime)
- TypeScript (strict mode)
- In-memory storage (resets on server restart)

## Project Structure
```
.
├─ src/
│  └─ index.ts       # Express app with /items and /todos endpoints
├─ public/
│  └─ index.html     # Minimal TODO UI (served statically)
├─ package.json      # Scripts: dev, build, start
├─ tsconfig.json     # TypeScript configuration
├─ .gitignore
└─ README.md
```

## Prerequisites
- Node.js 18+
- npm (or pnpm/yarn)

## Setup
```bash
npm install
```

## Scripts
- `npm run dev`: Start dev server with ts-node-dev (auto-reload)
- `npm run build`: Compile TypeScript to `dist/`
- `npm start`: Run compiled JS from `dist/`

## Running in Development
```bash
npm run dev
# Server starts at http://localhost:3000
```

### Configure Port (optional)
Set `PORT` to change the default port (3000):
```bash
# Windows PowerShell
$env:PORT=4000; npm run dev
```

## Using the Minimal TODO UI
1. Start the server (`npm run dev`).
2. Open `http://localhost:3000` in your browser.
3. Add, toggle complete, and delete TODOs. The UI calls the `/todos` API.

---

## API Reference
Base URL: `http://localhost:3000`

### Health
- GET `/` → `{ status: "ok", message: "TypeScript CRUD API" }`

### Items API
Simple generic CRUD for learning/testing.

- POST `/items`
  - Body: `{ "name": string, "description?": string }`
  - Response: `201 Created` with new item
- GET `/items`
  - Response: `200 OK` with `Item[]`
- GET `/items/:id`
  - Response: `200 OK` with `Item` or `404`
- PUT `/items/:id`
  - Body: `{ "name": string, "description?": string }`
  - Response: `200 OK` with updated `Item` or `404`
- PATCH `/items/:id`
  - Body: `{ "name?": string, "description?": string }`
  - Response: `200 OK` with updated `Item` or `404`
- DELETE `/items/:id`
  - Response: `200 OK` with deleted `Item` or `404`

Item type:
```ts
interface Item {
  id: number;
  name: string;
  description?: string;
}
```

#### Items: cURL examples
```bash
# Create
curl -X POST http://localhost:3000/items \
  -H "Content-Type: application/json" \
  -d '{"name":"First","description":"demo"}'

# List
curl http://localhost:3000/items

# Read one
curl http://localhost:3000/items/1

# Replace (PUT)
curl -X PUT http://localhost:3000/items/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Updated","description":"text"}'

# Partial update (PATCH)
curl -X PATCH http://localhost:3000/items/1 \
  -H "Content-Type: application/json" \
  -d '{"description":"only description"}'

# Delete
curl -X DELETE http://localhost:3000/items/1
```

### TODOs API
Backs the minimal UI and demonstrates a classic TODO domain.

- POST `/todos`
  - Body: `{ "title": string }`
  - Response: `201 Created` with new `Todo`
- GET `/todos`
  - Response: `200 OK` with `Todo[]`
- GET `/todos/:id`
  - Response: `200 OK` with `Todo` or `404`
- PUT `/todos/:id`
  - Body: `{ "title": string, "completed": boolean }`
  - Response: `200 OK` with updated `Todo` or `404`
- PATCH `/todos/:id`
  - Body: `{ "title?": string, "completed?": boolean }`
  - Response: `200 OK` with updated `Todo` or `404`
- DELETE `/todos/:id`
  - Response: `200 OK` with deleted `Todo` or `404`

Todo type:
```ts
interface Todo {
  id: number;
  title: string;
  completed: boolean;
}
```

#### TODOs: cURL examples
```bash
# Create
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy milk"}'

# List
curl http://localhost:3000/todos

# Toggle (PATCH) example
curl -X PATCH http://localhost:3000/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'

# Replace (PUT)
curl -X PUT http://localhost:3000/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy milk and eggs","completed":false}'

# Delete
curl -X DELETE http://localhost:3000/todos/1
```

---

## Development Notes
- Data is stored in memory. Restarting the server clears all `items` and `todos`.
- CORS is enabled for convenience during local development.
- We use CommonJS at runtime (removed `"type":"module"` and set `"module":"CommonJS"`) so `npm run dev` works without ESM loader issues.

## Troubleshooting
- Error: "Must use import to load ES Module"
  - Ensure `package.json` does NOT have `"type": "module"`.
  - Ensure `tsconfig.json` has `"module": "CommonJS"`.
- Port in use
  - Change the port: `PORT=4000 npm run dev` (see OS-specific env var syntax).
- Changes not reloading
  - Make sure you run with `npm run dev` (ts-node-dev watches files).

## Next Steps (Ideas)
- Add persistence (SQLite/Postgres/Mongo) using an ORM or query builder.
- Add input validation with a schema library (e.g., Zod). 
- Add unit/integration tests.
- Add simple authentication.
- Containerize with Docker.
