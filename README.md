# Rodalies

App web per veure, des del mòbil, els trens de Rodalies entre **Vila-seca** o **Cambrils** i **Barcelona-Passeig de Gràcia** o **Barcelona-Sants** (en els dos sentits). Les estacions es trien a dalt de tot de l'app i es recorden en aquell navegador (també amb l'enllaç `?A=65422&B=71801`):

- **Tauler (pàgina principal):** resum, trens movent-se en temps real pel diagrama de la línia, propers trens en els dos sentits, estat general de tota la xarxa de Rodalies i avisos.
- Retards en hores i minuts, trens cancel·lats o que no paren a l'estació.
- Enllaços als comptes de X de cada línia (@rod14cat, @rod15cat, @rod16cat).
- **Mapa del tren** (`mapa.html`): vista mòbil amb el mapa i la posició del tren seleccionat.

Funciona sense servidor: una tasca de GitHub Actions baixa les dades obertes de Renfe cada 5 minuts i publica el web a GitHub Pages.

## Posada en marxa (uns 5 minuts)

1. Crea un repositori nou a GitHub (pot ser públic, així els minuts d'Actions són gratuïts). Per exemple `rodalies`.
2. Puja-hi tot el contingut d'aquesta carpeta (incloent la carpeta oculta `.github`). Des del web de GitHub: *Add file → Upload files* i arrossega-hi els fitxers i carpetes.
3. Ves a **Settings → Pages** i a *Source* tria **GitHub Actions**.
4. Ves a la pestanya **Actions**, obre *Actualitza i publica* i prem **Run workflow**. La primera execució triga 1-2 minuts perquè baixa els horaris complets de Renfe.
5. Quan acabi, l'adreça de l'app surt a Settings → Pages (del tipus `https://<el-teu-usuari>.github.io/rodalies/`).
6. Al mòbil, obre l'adreça i fes *Afegeix a la pantalla d'inici* perquè quedi com una app.

## Dades cada 30 segons (opcional, recomanat)

GitHub només actualitza les dades cada ~5 minuts (sovint més). Per tenir-les al moment, publica l'intermediari gratuït de Cloudflare:

1. Crea un compte gratuït a [dash.cloudflare.com](https://dash.cloudflare.com).
2. Ves a **Workers & Pages → Create → Create Worker**, posa-li de nom `rodalies` i prem **Deploy**.
3. Prem **Edit code**, esborra el que hi ha, enganxa-hi el contingut de `worker/worker.js` i prem **Deploy**.
4. Copia l'adreça del Worker (del tipus `https://rodalies.el-teu-usuari.workers.dev`) i posa-la a `site/live-config.js`.

A partir d'aquí l'app demana dades noves cada 30 segons. Si el Worker falla, torna sola a les dades de GitHub. El pla gratuït de Cloudflare admet 100.000 peticions al dia, molt més del que fa servir l'app.

## Com funciona

| Fitxer | Què fa |
| --- | --- |
| `config.json` | Estacions del trajecte i adreces de les dades de Renfe. |
| `scripts/build_schedule.py` | Un cop al dia baixa els horaris de Renfe (Rodalies i Regional Exprés), els combina per hora de sortida i guarda els trens que paren a les dues estacions (avui i demà). |
| `scripts/fetch_live.py` | Cada execució baixa retards, posicions i avisos en temps real (canal de Rodalies i, per als Regional Exprés que hi falten, el de mitja distància) i es queda només amb els dels teus trens. |
| `site/index.html`, `tauler.js`, `tauler.css` | El tauler principal. |
| `site/mapa.html`, `app.js`, `style.css` | La vista de mapa. |
| `site/core.js` | Lògica compartida: càrrega de dades (Worker o GitHub), estat de cada tren, retards, format d'hores. |
| `site/diagram.js` | El diagrama de la línia amb els trens en moviment i els comptes enrere. |
| `site/live-config.js` | Adreça del Worker de Cloudflare (buida = només dades de GitHub). |
| `worker/worker.js` | Intermediari de Cloudflare que serveix les dades de Renfe al moment. |
| `.github/workflows/update.yml` | Executa els scripts cada 5 minuts i publica a GitHub Pages. |

Les estacions que es poden triar són a `options` de `config.json` (A: costat de casa, B: costat de Barcelona; `stations` és la tria per defecte). Per afegir-ne una, posa-hi el seu codi de Renfe (per exemple Reus és `71400`, Tarragona `71500`). Del fitxer de mitja distància només s'agafen els Regional Exprés i regionals, que van amb bitllet de Rodalies (no Alvia, Intercity ni Avant).

## Limitacions

- Sense el Worker, GitHub no garanteix l'hora exacta de les tasques programades: l'actualització pot arribar amb 10-15 minuts de retard. L'app sempre mostra l'hora de les dades.
- Els retards són els que publica Renfe: s'apliquen a la teva estació suposant que el tren manté el retard.
- Al diagrama, cada tren avança segons el seu horari desplaçat pel retard conegut; amb cada actualització de dades es recol·loca. Els trens sense dades en directe surten translúcids.
- En repositoris públics, GitHub atura les tasques programades després de 60 dies sense cap canvi al repositori. Per evitar-ho, `keepalive.yml` fa un commit buit si passen 45 dies sense canvis. Si tot i així s'aturen, ves a *Actions → Actualitza i publica* i prem *Enable workflow*.
- Si Renfe deixa de servir dades a GitHub, la tasca ho indica als registres i l'app mostra només els horaris programats.
