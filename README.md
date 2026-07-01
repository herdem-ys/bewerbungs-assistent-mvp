# Bewerbungs-Assistent MVP

Ein einfaches deutsches Bewerbungs-MVP mit Next.js, Supabase, Tailwind, Stripe und Claude API.

## Features

- Login und Registrierung mit Supabase Auth
- Lebenslauf als Text einfügen
- Stellenanzeige einfügen
- Anschreiben mit Claude generieren
- Lebenslauf-Optimierung mit Claude generieren
- Bewerbungen in Supabase speichern
- Status-Pipeline: `geplant`, `beworben`, `gespräch`, `absage`, `zusage`
- Dashboard mit Status-Zählung und Bewerbungsliste
- Stripe Checkout Route für späteres Pro-Abo

## Tech-Stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- Supabase Auth + Postgres + Row Level Security
- Anthropic Claude Messages API
- Stripe Checkout

## Lokale Einrichtung

```bash
npm install
cp .env.local.example .env.local
npm run dev
```

Dann `.env.local` ausfüllen:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://dein-projekt.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=dein-anon-key
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-4-5
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PRICE_ID=price_...
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Ohne `ANTHROPIC_API_KEY` liefert die App bewusst eine Demo-Ausgabe, damit das MVP lokal klickbar bleibt.

## Supabase einrichten

1. Neues Supabase-Projekt erstellen.
2. SQL aus `supabase/migrations/001_init.sql` im Supabase SQL Editor ausführen.
3. Unter Authentication die gewünschte E-Mail/Passwort-Konfiguration aktivieren.
4. URL und Anon Key in `.env.local` kopieren.

Die Tabelle `applications` nutzt Row Level Security. Nutzer können nur eigene Bewerbungen lesen, erstellen, ändern und löschen.

## Wichtige Routen

- `/` Landingpage
- `/login` Login/Registrierung
- `/dashboard` geschütztes Dashboard
- `/applications/new` neue Bewerbung erstellen und KI-Texte generieren
- `/applications/[id]` Detailansicht und Status ändern
- `/billing` Stripe Upgrade-Seite
- `/api/generate/cover-letter` Claude Route für Anschreiben
- `/api/generate/resume-optimization` Claude Route für Lebenslauf-Optimierung
- `/api/applications` Bewerbungen speichern
- `/api/applications/[id]` Status aktualisieren
- `/api/stripe/checkout` Stripe Checkout Session erstellen

## Tests / Checks

```bash
npm run typecheck
npm run lint
npm run build
npm test
```

Beim Erstellen dieses MVPs wurden `typecheck`, `lint` und `build` erfolgreich ausgeführt.

## Nächste sinnvolle MVP-Erweiterungen

- Stripe Webhook und `profiles`/`subscriptions`-Tabelle für echte Limits
- Export als PDF/DOCX
- Vorlagen für verschiedene Branchen
- Reminder für geplante Bewerbungen
- Bewerbungsnotizen und Kontakte
- Magic Link Login zusätzlich zu Passwort

## Netlify Deployment - einfache Kurzfassung

1. Projekt bei GitHub hochladen.
2. In Netlify: Add new site -> Import an existing project -> GitHub Repo auswählen.
3. Build command: `npm run build`
4. Publish directory: `.next`
5. Environment Variables in Netlify eintragen:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `ANTHROPIC_API_KEY`
   - `ANTHROPIC_MODEL`
   - `NEXT_PUBLIC_APP_URL`
   - optional: `STRIPE_SECRET_KEY`, `STRIPE_PRICE_ID`
6. In Supabase die Netlify-URL als Site URL und Redirect URL eintragen.
