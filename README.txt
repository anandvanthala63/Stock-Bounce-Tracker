# Stock Bounce Tracker - PWA - Anand Vanthala

## Universal PWA - Runs Easily Everywhere

### Features Locked Intact:
- Trading Engine: SL = EMA200*0.99, Buy Zone EMA50 → EMA50*1.008, Target1 Entry+2*Risk, Target2 Entry+3*Risk, Qty floor((Capital*1%)/Risk)
- Candlestick Infographic: L = min(O,C)-Low, U = High-max(O,C), Body%, Hammer detection
- Capital panel keeps digits, Edit sub-form live preview, Universal 7 Signals, CSV export
- Logo: STOCK bounce tracker - Trading with Anand Vanthala
- No Demo Credentials
- Clean Login with © 2024-2026 Anand Vanthala bottom line only

### Auth & Admin:
- Admin: anandvanthala63@gmail.com / Anand@2026 (must change on first login)
- Change Password: Working for all users (current + new + confirm validation)
- Forced Change: For default password, blocks app until changed
- Admin Panel: Responsive (mobile + desktop), Stats, Search, Filter, Table/Cards, Approve/Block/Unblock/Delete/Make Admin/Reset Password, Approve All, Export CSV
- User Signup: pending → admin approval → approved → can trade, blocked cannot login

### Installation:

#### 1. Local (Easiest - Double Click):
- Extract zip
- Double-click index.html → Opens in browser, works offline after first load
- Login with anandvanthala63@gmail.com / Anand@2026 → Change password → Use

#### 2. Android - Install as App:
- Copy folder to phone or host on any static hosting (Netlify, Vercel, GitHub Pages)
- Open index.html in Chrome
- Menu (3 dots) → Add to Home Screen or Install App
- App icon appears with STOCK bounce tracker logo
- Works offline, standalone, full screen

#### 3. Windows - Install as App:
- Open index.html in Chrome/Edge
- Address bar → Install icon (or Menu → Install App)
- Installs as desktop PWA with logo icon
- Works offline from Start Menu

#### 4. iOS - Install:
- Open in Safari
- Share → Add to Home Screen
- Icon appears, runs standalone

#### 5. Hosting (Recommended for team):
- Upload entire folder to Netlify (drag & drop), Vercel, or GitHub Pages
- Share URL to clients
- Clients install via Add to Home Screen
- All data stored in localStorage (per device), no backend needed

### Files:
- index.html - Main app (React, everything in one file)
- manifest.json - PWA manifest
- sw.js - Service worker for offline
- icons/ - App icons 72-512px from your logo

### Offline:
- After first load, service worker caches all files
- Works without internet (trading calculations are local)
- Data (users, stocks) stored in localStorage

### Security:
- localStorage only (no backend) - for demo/production replace with /api/auth/*
- Passwords stored as base64 (btoa) - replace with real hashing in production
- Admin controls all access

© 2024-2026 Anand Vanthala • Stock Bounce Tracker • Trading with Anand Vanthala • All Rights Reserved
