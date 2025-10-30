# Copilot Instructions for DoodleSpace

## Project Overview
- **DoodleSpace** is a collaborative whiteboard app built with the MERN stack (MongoDB, Express.js, React.js, Node.js) and Socket.IO for real-time features.
- The backend (`backend/`) exposes REST APIs and manages Socket.IO events for live collaboration and chat.
- The frontend (`frontend/`) is a React app using context for state management and connects to the backend via HTTP and Socket.IO.

## Architecture & Data Flow
- **User Auth:** JWT-based authentication. See `backend/middleware.js` and `/api/v1/user` routes.
- **Whiteboard:** Each board has a unique ID, stored in MongoDB. Creation and retrieval via `/api/v1/drawing` routes.
- **Real-time:** Socket.IO events (see `backend/index.js`) manage room join/leave, drawing sync, and chat. Room state is tracked in-memory (`rooms` object).
- **Frontend State:** Uses React context (`src/context/whiteBoardProvider.jsx`) to share user/board/chat state across components.

## Developer Workflows
- **Backend:**
  - Start: `npm run dev` (uses nodemon, entry: `server.js`)
  - Main port: 3000
  - Key files: `index.js`, `routes/`, `middleware.js`, `db.js`
- **Frontend:**
  - Start: `npm run dev` (uses Vite, port 5173)
  - Build: `npm run build`
  - Lint: `npm run lint`
  - Key files: `src/pages/`, `src/components/`, `src/context/whiteBoardProvider.jsx`

## Patterns & Conventions
- **API Prefix:** All backend APIs are under `/api/v1/`.
- **Socket.IO:** Frontend connects to backend at `http://localhost:3000`.
- **Room Ownership:** Only board owners can start live sessions; guests have limited permissions.
- **Component Structure:** UI split into logical folders (`components/`, `pages/`, `context/`).
- **Styling:** Uses Tailwind CSS (`tailwind.config.js`, `postcss.config.js`).

## Integration Points
- **MongoDB:** Connection logic in `backend/db.js`.
- **Socket.IO:** Backend setup in `backend/index.js`, frontend uses `socket.io-client`.
- **Auth:** JWT tokens required for protected routes and actions.

## Examples
- To add a new API route, extend `backend/routes/` and register in `routes/index.js`.
- To add a new frontend feature, create a component in `src/components/` and wire up state via context.

## Tips for AI Agents
- Always use `/api/v1/` for backend requests.
- For real-time features, ensure Socket.IO events are handled on both client and server.
- Respect user/guest roles when updating board or chat state.
- Reference `README.md` for feature summary and tech stack.

---
*Update this file as project conventions evolve. Ask for feedback if any section is unclear or missing.*
