# PRD – TikTok Chat Reader

## Purpose
Provide a quick reference for installing and running the TikTok Chat Reader in local or self-hosted environments.

## Installation Instructions
1. **Install prerequisites**
   - Node.js 18+ and npm.
   - A modern browser for accessing the UI.
2. **Clone the repository**
   ```bash
   git clone https://github.com/<your-org>/tiktok-chat-reader.git
   cd tiktok-chat-reader
   ```
3. **Install dependencies**
   ```bash
   npm install
   ```
4. **Configure credentials (if self-hosting)**
   - Populate `serviceAccountKey.json` (or your preferred secrets store) with your Firebase credentials.
   - Never commit real keys; this is a public repository.
5. **Run the server**
   ```bash
   node server.js
   ```
6. **Verify the app**
   - Visit `http://localhost:8091` and confirm you see "Server running!" in the terminal.
   - Open the URL in your browser; the live chat feed should appear once connected to a TikTok LIVE session.

## Optional: Static Client Only
If you only need the demo client, open `public/index.html` directly in a browser. It will use the hosted backend referenced in `README.md`, which is suitable for quick testing.
