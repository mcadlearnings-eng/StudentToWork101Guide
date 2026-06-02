# Study to Work 101 Assistant
ENGGEN731 demo AI assistant.
## Files
- `server.js` - Node HTTP server, auth, settings, uploads, and assistant responses.
- `public/index.html` - Frontend UI.
- `api/[...path].js` - API deployment entrypoint.
- `data/settings.json` - Demo bot/settings data.
- `.env.example` - Environment variable template.
## Run
```sh
cp .env.example .env
npm start
```
Open `http://localhost:3000`.
## Required Env
Set at least:
```txt
API_KEY=your-api-key
SESSION_SECRET=replace-with-a-long-random-string
ADMIN_EMAIL=admin@aucklanduni.ac.nz
ADMIN_PASSWORD=replace-with-a-strong-admin-password
```
