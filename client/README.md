# CodeFusion client

React (Create React App) frontend for CodeFusion — Monaco editor, Socket.IO
real-time sync, and WebRTC voice/text chat. See the
[root README](../README.md) for architecture, setup and demo links.

```bash
npm ci
npm start        # dev server on http://localhost:3000
npm run build    # production build into build/
```

The client expects the CodeFusion server to be running; copy
`.env.example` to `.env` and adjust the server URL if needed.
