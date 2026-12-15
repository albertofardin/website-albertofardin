# Alberto Fardin | Senior Software Engineer & Creative Director

> URL: https://www.albertofardin.it

Sito portfolio di Alberto Fardin: una sola pagina HTML statica, senza dipendenze né build. Contiene i casi studio Arcana Nexus e SeeCommerce PXM, le esperienze, le competenze e i contatti.

## Struttura

Tutto il repo va online così com'è (tranne `.git*` e `.github/`, esclusi dal deploy).

```
├── index.html           ← il sito (testi, stile, script)
├── img/                 ← immagini WebP
├── *.pdf                ← CV italiano e inglese, lettera di presentazione
├── og-image.jpg         ← anteprima per LinkedIn, WhatsApp, ecc. (1200×630)
├── favicon.ico, icon-192.png, apple-touch-icon.png
└── robots.txt, sitemap.xml
```

## Aggiornare il sito

Modifica `index.html` (o aggiungi file nella cartella) e apri il file nel browser per vederlo: le immagini si caricano dalla cartella `img/`, nessun passaggio intermedio.

Per convertire nuove immagini in WebP usa `cwebp`, per esempio `cwebp -q 72 -resize 1100 0 originale.png -o img/nome.webp`, e nel tag `<img>` indica `width` e `height` reali.

## Pubblicazione

Automatica: ogni push su `main` avvia `.github/workflows/deploy.yml`, che carica via FTPS sul server Seeweb il contenuto del repo. Carica solo i file cambiati e non cancella file che non ha caricato lui. Si può rilanciare a mano da GitHub → Actions → Deploy → Run workflow.

Credenziali nei secret del repo (Settings → Secrets and variables → Actions): `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`. La cartella remota (`/htdocs/` su Tophost) è scritta direttamente nel workflow.

I font arrivano da Google Fonts.

## Provenienza delle immagini

- **Arcana Nexus**: screenshot estratti dalle guide PDF per giocatori e master (`arcanadomine/public/guide/`). Loghi delle campagne e foto dell'evento dalla cartella `public/` dello stesso repo.
- **SeeCommerce**: immagini e loghi dei brand presi da seecommerce.it, © WARDA Srl. Prima di pubblicare conviene chiedere l'autorizzazione a WARDA.
- **Ritratto**: ritagliato dal CV in PDF.
- **Numeri di Arcana Nexus** (commit, modelli, endpoint, test): ricavati dal repository a ottobre 2026. Vanno aggiornati a mano in `index.html`.
