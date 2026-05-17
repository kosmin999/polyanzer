# PolyLens — Polymarket Profile Analyzer

Analizator avansat de profiluri Polymarket. Introdu orice username sau adresă wallet și obții o pagina de profil detaliată cu:

- 📊 **P&L complet** — profit/loss total și per trade
- 🎯 **Win Rate** — rata de câștig globală și pe categorii  
- 🗂️ **Breakdown pe categorii** — Politics, Crypto, Sports, Tech, Economy
- 📈 **Grafic P&L lunar** — ultimele 6 luni
- 🔍 **Tabel poziții** — filtrabil, sortabil, cu căutare
- 💼 **Statistici portfolio** — best/worst trade, avg size, poziții active

## Deploy pe Vercel (5 minute)

### Metoda 1: Via GitHub (Recomandat)

1. Creează un repo nou pe GitHub și urcă acest folder
2. Mergi pe [vercel.com](https://vercel.com) → **New Project**
3. Importă repo-ul din GitHub
4. Vercel detectează automat Next.js — click **Deploy**

### Metoda 2: Via CLI

```bash
npm install -g vercel
cd polymarket-analyzer
npm install
vercel
```

### Metoda 3: Drag & Drop

Mergi pe [vercel.com/new](https://vercel.com/new) și trage folderul direct.

## Rulare locală

```bash
npm install
npm run dev
# Deschide http://localhost:3000
```

## Structura

```
/pages
  index.tsx          — Homepage cu search
  /profile/[username].tsx  — Pagina profil
  /api/user.ts       — API route → Polymarket APIs
/styles/globals.css  — Design system complet
/lib/polymarket.ts   — Types & helpers
```

## Note API

Datele vin din API-urile publice Polymarket:
- `gamma-api.polymarket.com` — profile/username lookup
- `data-api.polymarket.com` — positions & activity
- `clob.polymarket.com` — portfolio data

Unii useri au profiluri private sau date limitate în API-urile publice. Pentru rezultate mai bune, folosiți adresa wallet directă (0x...).
