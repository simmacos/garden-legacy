# Garden Legacy — obiettivo e requisiti concordati

Questo file conserva la visione del prodotto e le decisioni emerse nel brainstorming. Usarlo come riferimento quando si progetta o si implementa il gestionale. I punti che richiedono ancora una scelta sono raccolti in **Questioni aperte**; non inventare requisiti per colmarli.

## Prodotto

Applicazione web per la gestione personale di piante e orto, utilizzabile comodamente da desktop e smartphone. L'app può essere usata da più account: i dati di ciascun account devono appartenere al relativo utente.

**Lingua:** l'interfaccia e i messaggi di errore delle API sono in **inglese**. Documentazione e commenti nel codice restano in italiano.

**Stile:** direzione "Field Notebook" (quaderno da campo): bordi netti da 2px, nessun raggio, ombra rigida, Archivo condensato + IBM Plex Mono, accento giallo, rosso per lo scaduto, tema chiaro/scuro. Token e componenti in `public/css/style.css`. I font sono self-hosted (`public/fonts/*.woff2`, `@font-face` in cima a `style.css`; stessi file di Google Fonts, sottoinsiemi latin e latin-ext): nessuna richiesta a terzi, e il service worker li tiene in una cache a parte (`garden-fonts-v1`) che non si svuota ai rilasci. Il design di riferimento è in `Garden Legacy design system/` (ignorata da git, solo consultazione).

## Flusso principale

1. L'utente accede con un'autenticazione semplice ma efficace, adatta al progetto; la sicurezza potrà essere migliorata in seguito.
2. La dashboard mostra le piante raggruppate per categoria e gli avvisi delle attività in scadenza.
3. Dalla dashboard si può aggiungere una pianta e registrare rapidamente un'annaffiatura.
4. Si può aprire la scheda di una pianta per visualizzarla o modificarla.
5. Il flusso di visualizzazione e modifica deve essere comodo anche da smartphone, compresa l'acquisizione di una foto con la fotocamera.

## Piante

Ogni pianta appartiene a un solo account e può avere una sola categoria, oppure nessuna. Il **nome è obbligatorio**. Gli altri dati sono facoltativi:

- foto singola, sostituibile con una nuova;
- descrizione;
- campo libero per informazioni e note varie;
- data dell'ultima annaffiatura;
- frequenza di annaffiatura in giorni, facoltativa;
- data dell'ultima concimazione;
- frequenza di concimazione in giorni, facoltativa, **oppure** una scadenza singola ("On a date", vedi Attività e promemoria);
- più attività/lavori associati alla pianta.

L'annaffiatura rapida dalla dashboard registra/aggiorna la data dell'ultima annaffiatura. Per annaffiatura e concimazione si conserva solo la data più recente, senza uno storico degli eventi.

La foto può essere caricata da file o acquisita con la fotocamera del telefono. Viene elaborata **lato server** con `sharp` e salvata nel database SQL (tabella `plant_photos`, una per pianta; la foto originale non viene conservata).

**Stile foto (deciso): "Ultra" con vivacità "Extra"** — implementato in `src/lib/photo.ts`:

- griglia di pixel con lato lungo 192; ogni pixel è la mediana per canale di un blocco 4×4 (bordi netti, niente medie sporche);
- vivacità: vibrance 1.2, saturazione ×1.2, curva a S 0.32;
- contorni scuri sui bordi netti (Sobel sulla luminanza);
- palette a 96 colori (libimagequant) con dithering ordinato Bayer 4×4;
- risultato: PNG indicizzato di ~12–26 KB. Il browser lo ingrandisce con `image-rendering: pixelated`.

Tutti i parametri sono costanti in cima a `photo.ts`. Limiti: upload max 12 MB, immagini oltre 100 megapixel rifiutate; si accettano i formati letti da `sharp` (JPEG, PNG, WebP, GIF, TIFF, ...); EXIF applicato; trasparenze appiattite su bianco.

## Categorie

- Servono a raggruppare le piante nella dashboard.
- In creazione o modifica della pianta si può scegliere una categoria esistente o aggiungerne una nuova senza uscire dal flusso.
- Le categorie si possono eliminare.
- Eliminando una categoria, le piante associate rimangono e diventano senza categoria.
- Anche le categorie appartengono all'account che le ha create.

## Attività e promemoria

- Le attività ricorrenti considerate finora sono annaffiatura, concimazione e lavori vari.
- Per annaffiatura, concimazione e ciascun lavoro si può impostare facoltativamente una frequenza in giorni.
- I promemoria sono avvisi visibili nella dashboard; non sono richieste notifiche esterne.
- Una pianta può avere più lavori vari distinti. Ogni lavoro ha un **nome**, può essere modificato e può avere un intervallo in giorni facoltativo. Non è previsto un campo descrizione per il singolo lavoro.
- **Scadenza singola ("On a date", issue #2, design 4c):** la concimazione e ogni lavoro (non l'annaffiatura) possono avere, al posto della ricorrenza, **una sola data**. Nella scheda pianta un selettore **Repeat | On a date** sceglie la modalità: Repeat = "ultima volta" + "ogni N giorni"; On a date = un solo campo data, con la nota "One-off: once marked done it won't come back". Le due modalità sono alternative: se c'è una data, il promemoria è quella data (vince su ultima + frequenza). La modalità non è salvata a parte: è "On a date" se la data è presente (`plants.fertilizingDueDate`, `plant_tasks.dueDate`, `DATEONLY` nullable), altrimenti Repeat.
- Quando una scadenza singola viene segnata come fatta (pulsante "Done today" / "Done", ✓ in dashboard, `POST /plants/:id/fertilize`, `POST /tasks/:id/done`): la data si azzera, l'ultima esecuzione diventa oggi e si torna a Repeat. **Differenza voluta (come nel design):** per i lavori si azzera anche la frequenza, quindi non torna nulla; per la concimazione la frequenza resta, quindi se ne era stata impostata una la pianta riprende a ripetersi da oggi (senza frequenza non torna nulla).
- Ogni lavoro conserva la data dell'ultima esecuzione, come annaffiatura e concimazione. La data resta vuota finché l'attività non viene registrata per la prima volta; in seguito può essere aggiornata dall'utente.
- Segnare un lavoro come eseguito aggiorna la sua data dell'ultima esecuzione; il promemoria corrente scompare e il prossimo si calcola da quella data usando la frequenza configurata.

## Stato attuale del codice

La base è Node.js/TypeScript con Moleculer, Sequelize e MariaDB. Sono implementati:

- autenticazione con login e sessioni tramite cookie (`auth`, `users`, `sessions`);
- servizi dati `categories`, `plants`, `plantTasks` (in `src/services/data/`) e `reminders`, tutti filtrati per `ctx.meta.user.id`: una risorsa di un altro utente risponde 404;
- API REST in `/api` (alias nel gateway): `/categories`, `/plants` (+ `/water`, `/fertilize`), `/plants/:plantId/tasks`, `/tasks/:id` (+ `/done`), `/reminders`, `/dashboard` (piante + promemoria + foto in una risposta sola: servizio `dashboard`, usato da dashboard e scheda pianta per fare una richiesta invece di tre);
- servizio `plantPhotos` (backend foto), con API: `GET/PUT/DELETE /plants/:id/photo` e `GET /photos` (elenco `{plantId, updatedAt}` delle piante con foto). `PUT` riceve il file grezzo nel body (stream, es. `fetch(url, { method: "PUT", body: file })`), non JSON; `GET` accetta `?v=<updatedAt>` per una cache di un anno (senza `v` va rivalidata);
- sicurezza del login:
  - **rate limiting** in memoria (`src/lib/rate-limit.ts`, si azzera al riavvio), finestra scorrevole di 15 minuti: 5 login falliti per coppia IP+utente e 20 per IP; oltre, `429` con `Retry-After`, anche se la password è giusta (non si controlla finché è bloccato). Un login riuscito azzera il contatore IP+utente. Il messaggio compare nella pagina di login;
  - **cookie** `auth_token`: `HttpOnly; SameSite=Lax; Path=/; Max-Age=30 giorni` (**sessione scorrevole**, `src/lib/session.ts`: a ogni uso autenticato la scadenza torna a 30 giorni da adesso e il gateway rinnova anche il cookie nel browser, al massimo una volta al giorno; dopo 30 giorni senza usare l'app scade; **limite assoluto di 180 giorni dal login**, oltre serve un nuovo login; `auth.resolveToken` ritorna `{ user, renewal? }`, `sessions.renew` sposta la scadenza), più `Secure` quando la richiesta è HTTPS (`COOKIE_SECURE=auto`, default; `true`/`false` per forzarlo). Su HTTP semplice (non localhost) `Secure` farebbe scartare il cookie al browser, quindi non va forzato lì. La risposta di login ha `Cache-Control: no-store`;
  - **dietro reverse proxy** impostare `TRUST_PROXY` = numero di proxy fidati davanti all'app (`true` = 1; con Cloudflare + Nginx Proxy Manager = `2`): l'IP del client è l'N-esimo valore di `X-Forwarded-For` **contando da destra** (i valori a sinistra li scrive il client) e `X-Forwarded-Proto` dà l'HTTPS; con meno valori dei proxy dichiarati si usa l'indirizzo della connessione. Senza `TRUST_PROXY` quegli header sono ignorati. `.env` viene caricato all'avvio (`src/index.ts`). Limite noto: con la porta dell'app raggiungibile direttamente (soluzione A del deploy) un dispositivo della LAN che falsifica `X-Forwarded-For` aggira il rate limiting;
  - password in chiaro per scelta (uso interno), nessun logout per ora.
- logica condivisa in `src/lib/` (date, validazione, calcolo promemoria, elaborazione foto, rate limiting, info client, `schema.ts`);
- **schema del database:** le tabelle mancanti le crea `sync` di Sequelize all'avvio, ma `sync` non modifica quelle esistenti. Per i campi aggiunti dopo (`plants.fertilizingDueDate`, `plant_tasks.dueDate`) `ensureColumns()` (`src/lib/schema.ts`), chiamata nel `started` di `plants` e `plantTasks`, aggiunge le colonne mancanti: solo colonne nullable, solo aggiunte (mai modifiche o cancellazioni), idempotente, con una riga di log `Database: added column(s) to ...`. Così un aggiornamento che aggiunge un campo non richiede un `ALTER TABLE` a mano. Per un nuovo campo facoltativo: aggiungerlo al modello e al `ensureColumns` del servizio. **Prima del primo riavvio dopo un aggiornamento che aggiunge colonne fare un backup** (vedi `deploy/README.md`); servono i permessi `ALTER` sul database (l'utente MariaDB del compose è proprietario del DB, li ha);

Build e avvio:

- `npm run dev`: sviluppo con ts-node (`src/`). `npm run typecheck`: solo controllo dei tipi.
- `npm run build`: compila `src/` in `dist/` (stessa struttura, niente `.d.ts`); `npm start`: `node dist/index.js`. `dist/` è ignorata da git. `public/` resta fuori da `dist/` e viene servita da `../../public` (relativo a `services/`, sia in `src/` sia in `dist/`).
- `src/index.ts` carica i servizi con l'estensione del proprio file (`.ts` in sviluppo, `.js` in `dist/`); il REPL di Moleculer parte solo con un terminale interattivo.
- `Dockerfile` multi-stage (fase `build` con TypeScript, fase `runtime` con solo dipendenze di produzione, `dist/` e `public/`), utente non-root `node`, `TZ=Europe/Rome` (il server calcola "oggi" per i promemoria), `HEALTHCHECK` su `/`, porta 4005; la configurazione arriva da variabili d'ambiente (nessun `.env` nell'immagine, vedi `.dockerignore`). Prova locale: `docker build -t garden-legacy:local .`.
- Variabili d'ambiente lette dall'app (nient'altro): `DB_DIALECT`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD` (obbligatorie, nessun default; utente e password sono codificati nell'URL di connessione, quindi anche caratteri come `@ : / #` vanno bene); `WEB_UI_PORT` (default 4005); `TRUST_PROXY` (default `false`; numero di proxy fidati, vedi sopra); `COOKIE_SECURE` (default `auto`). Nell'immagine Docker sono impostate `NODE_ENV=production`, `TZ=Europe/Rome`, `WEB_UI_PORT=4005`. In un container `DB_HOST` è il nome del servizio del DB (es. `db`), non `localhost`.
- CI/CD: `.github/workflows/docker.yml` costruisce l'immagine (solo `linux/amd64`: il server di casa è un Intel 4005U) a ogni push su `main` (ignorando modifiche a `*.md`, `dev-compose/`, `.vscode/`) e la pubblica su GHCR come `ghcr.io/simmacos/garden-legacy:latest` e `:sha-<commit>`, con il token temporaneo di GitHub (nessun segreto da configurare). Dopo il primo push il pacchetto è privato: renderlo pubblico dalle impostazioni del pacchetto, oppure fare `docker login ghcr.io` sul server.
- Deploy: `deploy/` contiene `compose.yaml` (app + MariaDB per Dockge; l'app pubblica la porta 4005, NPM la raggiunge dall'IP del server; DB solo su rete `internal`; `TRUST_PROXY=2`; rotazione dei log), `.env.example` (password da scegliere prima del primo avvio: MariaDB le legge solo al primo avvio) e `README.md` con installazione (Cloudflare, Dockge, NPM, primo utente), aggiornamento, rollback con il tag `sha-...`, backup/ripristino e note di sicurezza. Sito: `https://garden.cocchy.casa`. Provato in locale con uno stack identico (isolamento del DB, catena Cloudflare+NPM, persistenza, backup e ripristino).

Le azioni dei servizi dati sostituiscono quelle di moleculer-db con `cache: false` (la cache di moleculer-db non è per utente). Le route del gateway hanno gli alias, quindi espongono solo quelli (policy `restrict`).

Frontend (HTML/CSS/JS semplici in `public/`, moduli ES, nessun build):

- `auth/auth.html` login; `dashboard.html` promemoria + piante per categoria + annaffiatura rapida; `plant.html` scheda pianta (senza `?id=` crea una pianta; con `?id=N` visualizza/modifica, cura, attività, categorie, eliminazione);
- PWA installabile (Android: Chrome → *Installa app*): `public/manifest.webmanifest` (nome "Garden Legacy", `start_url` dashboard, beige `#ece7dc`), icone in `public/img/` generate da `favicon.svg` con `npm run icons` (`scripts/make-icons.mjs`), `public/sw.js` (service worker: **copia salvata prima**, rete solo se il file non c'è; solo file statici, **mai `/api`**), registrato da `js/pwa.js`; `<meta name="theme-color">` aggiornato da `theme.js` e dal pulsante del tema. Motivo: Cloudflare nei picchi impiega secondi, così l'interfaccia si apre senza aspettare la rete. I file di `CORE` si scaricano tutti insieme in una cache con nome versionato (se uno manca l'installazione fallisce e resta la versione precedente). **Ad ogni rilascio che cambia file statici aumentare `VERSION` in `sw.js`**, altrimenti i dispositivi restano sulla copia vecchia (la nuova versione si vede alla visita successiva). Se si aggiungono file statici importanti, aggiungerli a `CORE`/`OPTIONAL` in `sw.js`;
- `js/lib.js` (API, DOM senza `innerHTML`, date, chip di stato, tema), `js/dashboard.js`, `js/plant.js`, `js/theme.js` (tema prima del paint).

Foto nella scheda pianta (`plant.html`, come la sezione 4c del design): box 4:5 con la foto (o segnaposto con iniziale), pulsanti "Take photo" (`capture="environment"`, solo mobile/touch) e "Upload photo" (sempre; su desktop è l'unico, a tutta larghezza). In modifica la foto si carica subito (la scheda ridimensiona prima le foto grandi a 2048px con `prepareImage` in `lib.js`); in creazione si vede un'anteprima locale e l'upload parte dopo il primo salvataggio (se fallisce, l'errore compare nella scheda della pianta appena creata).

Scheda pianta, scadenza singola (design 4c): la sezione Cura ha il selettore **Repeat | On a date** solo per la concimazione (l'annaffiatura resta solo ricorrente); lo stesso selettore c'è nei form dei lavori ("+ Add task" e modifica, pannello tratteggiato con nome, selettore, campi, **Add task / Save** + Cancel). Chip: `No date`, `Overdue Nd`, `Today`, `In N days` (`chipForDue` in `lib.js`; senza ricorrenza né data `No reminder`). Riga del lavoro: `every 30d · last 20d ago`, `once · Oct 24`, `no reminder · last today`. Il selettore concimazione rientra nel tracciamento dei campi modificati (`dirty`, id virtuale `fertilizing-mode`). La frequenza resta salvata anche in "On a date" (il campo si nasconde soltanto). **Nota:** nel prototipo del design un lavoro ricorrente nuovo parte con "ultima volta = oggi"; nel progetto vale la regola concordata (data vuota fino alla prima registrazione).

Foto nelle card della dashboard (come 4a/4b del design): area foto 150px su desktop; su mobile 120px con foto e 72px senza; senza foto iniziale grande e "+ ADD PHOTO". La dashboard legge le foto da `GET /dashboard` (stesso elenco di `GET /photos`) per costruire gli URL con versione.

**Cache dati (lato browser):** `cachedApi` in `lib.js` tiene in `localStorage` (chiavi `gl-cache:<path>`) l'ultima risposta dei GET; la dashboard (una sola chiamata, `/dashboard`) si disegna subito con la copia e si ridisegna se la rete porta dati diversi, senza indicatori. La copia si svuota su 401 e al login (una sola per browser, mai tra utenti diversi). Dopo una modifica che cambia questi dati (es. annaffiatura) va aggiornata con `writeCache`. Motivo: Cloudflare nei picchi impiega secondi (issue #3). La scheda pianta usa le stesse copie: si disegna subito da categorie, pianta (la più recente tra `/plants/<id>` e l'elenco in `/dashboard`) e foto (da `/dashboard`), le attività compaiono quando arrivano; i dati freschi non sovrascrivono i campi che l'utente ha già modificato (`dirty` in `plant.js`). Dopo ogni modifica (salva/crea/elimina pianta, attività, categorie, foto) `plant.js` aggiorna la copia di `/dashboard`, con `reminders: null` (li ricalcola il server): finché non arrivano la dashboard aspetta la rete. Non esiste un endpoint unico per la scheda pianta: con le copie locali le sue chiamate (categorie, `/dashboard`, `/plants/<id>`, attività) sono quasi sempre già in cache.

**Regola di lavoro per la UI:** misure, testi e comportamento si prendono dal file di design (`Garden Legacy design system/`, sezioni 4a/4b/4c). I due file coincidono su 4a/4b; su 4c vale `Garden Legacy.dc.html` (il più recente: "Take photo" solo mobile, secondo pulsante "Upload photo").

**Server MCP** (`mcp/`, pacchetto separato, JS senza build, fuori dall'immagine Docker): server stdio per Claude Code / Claude Desktop che usa le API REST facendo login come il browser (cookie in memoria, nuovo login su 401); nessuna modifica al backend. Tool di lettura, cura (annaffia/concima/lavoro fatto), creazione e modifica di piante, lavori e categorie; **nessuna eliminazione**, di proposito. Configurazione in `mcp/README.md` (`GARDEN_URL`, `GARDEN_USER`, `GARDEN_PASS`). Per Claude Desktop c'è anche l'estensione `.mcpb` (`mcp/manifest.json`, `npm run pack` in `mcp/`; il file generato è ignorato da git): all'installazione chiede indirizzo, utente e password. Dopo una modifica a `server.mjs` aumentare `version` in `manifest.json`.

Mancano: un'azione "rimuovi foto" nella UI (l'API `DELETE` esiste, il design non la prevede), logout. Il `README.md` (in inglese) descrive l'app, l'avvio in sviluppo, la configurazione e l'API; la guida di deploy è in `deploy/README.md`.

Questa sezione fotografa lo stato visto durante il brainstorming e va aggiornata quando il codice cambia.

## Sequenza suggerita per la prima versione

1. Definire i modelli e le relazioni, includendo la proprietà dei dati per account.
2. Implementare categorie e schede pianta: creazione, visualizzazione, modifica, eliminazione definitiva e categoria facoltativa.
3. Costruire una dashboard responsive raggruppata per categoria, con l'azione rapida per l'annaffiatura.
4. Aggiungere attività nominate per pianta, con modifica e frequenza facoltativa.
5. Calcolare e mostrare in dashboard le scadenze di annaffiatura, concimazione e attività.
6. Aggiungere il caricamento, la visualizzazione e la sostituzione della foto, verificando l'esperienza da smartphone.
7. ~~Hash delle password~~: decisione presa, non serve. Il progetto è interno, le password restano in chiaro e la registrazione pubblica è disattivata. Rivalutare solo se l'app esce dall'uso interno.
8. Aggiornare il README con istruzioni e funzionalità reali.

## Regole concordate per i promemoria

- Le frequenze sono numeri interi di giorni e sono facoltative, separatamente per annaffiatura, concimazione e ciascun lavoro.
- Il promemoria si mostra il giorno della scadenza. In dashboard l'ordine è: promemoria scaduti (più vecchi prima), promemoria in scadenza oggi, poi quelli futuri più vicini.
- Se non è stata ancora inserita una data dell'ultima esecuzione, non si mostra alcun promemoria per quell'attività (vale per le ricorrenze; una scadenza singola ha il promemoria anche senza ultima esecuzione).
- La data dell'ultima esecuzione resta vuota fino alla prima registrazione dell'attività; in quel momento viene impostata alla data corrente, modificabile dall'utente.
- Quando si registra l'esecuzione (per esempio annaffiatura rapida o completamento di un lavoro), il promemoria attuale scompare; se esiste una frequenza, il successivo viene calcolato dalla nuova data.
- Per annaffiatura e concimazione si conserva solo l'ultima data, senza storico. Per i lavori si conserva l'ultima data per ciascuna attività.
- Non sono previste notifiche esterne: gli avvisi appaiono nella dashboard.
- Ogni promemoria in dashboard ha un pulsante ✓ (come nel design 4a/4b): segna fatto subito, senza aprire la scheda. Annaffiatura → `POST /plants/:id/water`, concimazione → `/fertilize`, lavoro → `POST /tasks/:id/done`. Il pulsante mostra ✓✓ per 450 ms e la riga sparisce senza aspettare il server (Cloudflare lento); poi la dashboard si riallinea con `GET /dashboard`. Se il server risponde con un errore la riga ricompare con il messaggio. Sotto il nome della pianta: codice e data (`WAT · Oct 14`); per i lavori anche il nome (`TSK · Repot · Oct 24`, tagliato con `…` se lungo). Il pulsante non è una notifica push: quelle non sono previste.
- In dashboard (solo frontend, `dashboard.js`) scaduti e di oggi si mostrano sempre tutti; dei futuri solo i primi 5, gli altri dietro il pulsante "Show N more" / "Show less". Il contatore nell'intestazione è il totale. L'API `/reminders` restituisce sempre tutto.
- Colori dei tipi (issue #6, design 10): nella riga del promemoria il codice ha il colore del tipo, token `--wat` (blu inchiostro), `--fer` (verde muschio), `--tsk` (giallo; in chiaro scurito a `#805c00` perché l'accento sul beige non si legge), definiti per tema chiaro e scuro in `style.css`. Il rosso resta solo per lo scaduto.
- Piante da curare nelle categorie aperte (issue #7, design 10): ◆ rosso a sinistra del nome nella card se la pianta ha promemoria scaduti **o di oggi** (un solo segno, `aria-label` "Overdue" / "Due today"). Nel design il ◆ è solo sugli scaduti; l'utente ha scelto di metterlo anche per oggi. Sparisce subito dopo l'annaffiatura o il ✓.
- Sezioni richiudibili in dashboard (issue #5, design 7b, solo frontend): l'intestazione di Reminders e di ogni categoria è un pulsante (`Fold −` / `Open +`, per i promemoria `All [N] +`). Promemoria chiusi: resta il più urgente, con il suo ✓, più `+ N more reminders`. Categoria chiusa: riquadro tratteggiato con i nomi delle piante e badge `◆/● N due` (scaduti e di oggi). Di default è tutto aperto; lo stato è per dispositivo, in `localStorage` (`gl-folded`). Da aperti i promemoria mantengono il limite di "Show N more".

## Account

Sono previsti più account e i dati devono essere isolati per utente. La registrazione pubblica non è aperta e, essendo un progetto interno, gli account si creano a mano nel database (password in chiaro, vedi punto 7).

## Questioni ancora aperte

- Nessuna al momento.
