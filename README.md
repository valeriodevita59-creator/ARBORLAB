# VTA Studio App (starter)

Web app (PC / smartphone / tablet) per censimento alberature e schede VTA con mappa.

## 1) Requisiti
- Node.js 18+ (consigliato 20)
- Un progetto Supabase

## 2) Configura Supabase
Nel pannello Supabase:
- Settings → API: prendi **Project URL** e **anon public key**
- SQL Editor: esegui lo script in `supabase/schema.sql`

## 3) Variabili ambiente
Crea su Vercel (Project → Settings → Environment Variables) oppure in `.env.local`:

- `NEXT_PUBLIC_SUPABASE_URL=...`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY=...`

## 4) Avvio in locale
```bash
npm install
npm run dev
```

## 5) Deploy su Vercel
- Metti questo progetto su GitHub
- In Vercel: Add New → Project → Import da GitHub
- Imposta le env vars (sopra)
- Deploy

## Primo accesso
La login page supporta **Sign up**. Il primo utente che crei è l'admin “di fatto” (poi aggiungiamo ruoli).
