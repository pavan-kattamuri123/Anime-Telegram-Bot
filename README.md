## An-Bot (Telegram Anime Bot)

### Project description
An-Bot is a Telegram bot that lets users search anime by name and instantly receive the title, average rating, and synopsis. It queries the Kitsu API and stores each lookup in Firebase Firestore for simple history/analytics. Built with Node.js, it uses `node-telegram-bot-api` for Telegram updates, `axios` for HTTP requests, and `firebase-admin` for Firestore access.

### Features
- /anime <query> to fetch title, rating, and synopsis from Kitsu
- Stores results in Firestore

### Requirements
- Node.js 18+ and npm
- Telegram bot token (from BotFather)
- Firebase service account with Firestore access

### Project Structure
```
Anime-Bot/
  server.js
  db.json            # Firebase service account (keep secret, gitignored)
  package.json
```

### Install
```powershell
npm install
```
```

### Run
```powershell
npm start
# or
node server.js
```

### Usage
In Telegram, send the bot:
```
/start
/anime fullmetal alchemist
```

### Troubleshooting
- Error: Cannot find module 'db.json'
  - Ensure the code uses a relative path: `require('./db.json')`
  - Make sure `db.json` exists in the same folder as `server.js`
  - Run from the project directory: `cd C:\Users\ASUS\Desktop\An-Bot && node server.js`
  - Validate the JSON content of `db.json`

- Bot not responding
  - Verify your token is correct/rotated and the bot is not blocked
  - Check console for errors
  - Ensure your network allows outbound requests to Telegram and Kitsu

### Security
- Never commit secrets. Add a `.gitignore` entry for `db.json` and `.env`.
```gitignore
node_modules/
db.json
.env
npm-debug.log*
```
- If a token was hardcoded and shared, rotate it in BotFather.

### Deploy Notes
- Use environment variables for `BOT_TOKEN` and `GOOGLE_APPLICATION_CREDENTIALS`
- Run the process with a manager (PM2, systemd) on a server/VPS

### License
ISC


