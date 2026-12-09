# Master Value · Self Value Scan

Gratis online selfscan op basis van *The Sellable Company*: 4 profielvragen, 24 domeinvragen (twee per domein, 0/1/2 punten), 8 knock-outs (KO5 en KO6 alleen bij productie en handel) en 3 vragen uit de eigenaarscheck. Het rapport toont score per pijler en domein, de vloer, knock-outs, drie prioriteiten, signalen uit de eigenaarscheck en de werkpunten per domein. Geen waarde in euro.

## Lokaal draaien
```
npm install
npm run dev
```

## Op Vercel
1. Importeer deze repository in Vercel (framework: Next.js, geen extra instellingen).
2. Zet de omgevingsvariabelen uit `.env.example` onder Settings → Environment Variables.
   Zonder `BREVO_API_KEY` werkt de scan volledig, maar worden inzendingen alleen gelogd.
3. Koppel een domein, bijvoorbeeld `scan.mastervalue.be`.

## Brevo
- `BREVO_LIST_ID`: lijst waarin elke deelnemer komt.
- `BREVO_NEWSLETTER_LIST_ID`: lijst voor wie het vinkje voor inzichten aanzet.
- `NOTIFY_EMAIL`: ontvangt per inzending een mail met score, knock-outs en alle antwoorden.
- `SENDER_EMAIL`: een afzender die in Brevo geverifieerd is.
- Maak in Brevo de contactattributen `SELFSCAN_SCORE` (getal), `SELFSCAN_NIVEAU` (tekst) en `SELFSCAN_DATUM` (datum) aan.

## Inhoud aanpassen
- Domeinvragen: `src/data/domeinen.json` (gegenereerd uit de werkpuntendatabase).
- Profiel, knock-outs, eigenaarscheck en niveaus: `src/data/vragen.js`.
- Scoring en prioriteiten: `src/lib/scoring.js`.
- Rapportteksten: `app/Rapport.js`.
