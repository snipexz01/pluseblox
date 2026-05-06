# PluseBlox
 
A sleek, modern Roblox launcher with account management and one-click game launch — completely free, no ads, no subscriptions.
 
![Electron](https://img.shields.io/badge/Electron-30-47848F?logo=electron)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)
![License](https://img.shields.io/badge/License-MIT-green)
 
## Features
 
- **Account Management** — Add and switch between Roblox accounts using `.ROBLOSECURITY` cookies
- **Beautiful Interface** — Dark theme with smooth animations and a modern design
- **Game Browser** — Browse popular games and search for any game
- **One-Click Launch** — Launch any game directly through your selected account
- **Ad-Free** — No ads, no subscriptions, no premium tiers
- **Open Source** — Fully transparent and community-driven
 
## Installation
 
```bash
# Clone the repository
git clone https://github.com/snipexz01/PluseBlox.git
cd PluseBlox
 
# Install dependencies
npm install
 
# Run in development mode
npm run dev
```
 
## Usage
 
1. Launch the app
2. Go to the **Accounts** tab
3. Click **Add Account** and paste your `.ROBLOSECURITY` cookie
4. Select the account as active
5. Go to the **Games** tab and click **Play** on any game
 
### How to get your .ROBLOSECURITY cookie
 
1. Go to [roblox.com](https://roblox.com) and sign in
2. Open DevTools (`F12`)
3. Go to **Application** → **Cookies** → `www.roblox.com`
4. Find `.ROBLOSECURITY` and copy the value
 
## Build
 
```bash
npm run build
```
 
## Tech Stack
 
- [Electron](https://www.electronjs.org/) — Desktop application framework
- [React](https://reactjs.org/) — UI library
- [Vite](https://vitejs.dev/) — Build tool
- [React Icons](https://react-icons.github.io/react-icons/) — Icon library
 
## Security
 
Cookies are stored locally on your computer via `electron-store` and are never sent anywhere.
 
## License
 
MIT