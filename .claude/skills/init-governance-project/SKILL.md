---
name: init-governance-project
description: Inizializza questo fork come istanza operativa del framework di Product Governance — intervista il PM, collega i repository applicativi come submodule, scaffolda apps/ e product/, scrive .governance/config.yaml. Da lanciare una sola volta, subito dopo bootstrap.sh.
---

# init-governance-project

Inizializza un fork del framework come istanza operativa per un progetto
reale. Va eseguita **una sola volta** per istanza, dopo che l'utente ha
già lanciato `./bootstrap.sh` (verifica che `origin` non sia il repo
canonico, attiva gli hook, aggiunge il remote `upstream`).

## Prerequisiti da verificare prima di iniziare

1. Controlla che `.governance/config.yaml` **non** esista già. Se esiste,
   ferma tutto e informa l'utente che questa istanza è già inizializzata —
   non sovrascrivere silenziosamente. Se l'utente vuole comunque
   rieseguire alcuni passaggi (es. aggiungere un submodule), fallo in modo
   mirato, non ripartendo da zero.
2. Controlla che `framework/canonical-remote.txt` non contenga più il
   placeholder `PLACEHOLDER-ORG`. Se lo contiene ancora, avvisa l'utente
   che il legame con l'upstream non è verificabile finché non viene
   aggiornato, ma procedi comunque con l'intervista se lo chiede
   esplicitamente.

## L'intervista

Conduci una conversazione naturale (non un questionario rigido a caselle)
per raccogliere:

1. **Nome del progetto/istanza** — usato in `.governance/config.yaml` e
   nel titolo del README locale.
2. **PM assegnati** — nome ed email di ciascuno. Se più PM, chiedi se
   presidiano Product Line diverse.
3. **Product Line** — nome, descrizione, North Star Metric + eventuali
   altri KPI, stakeholder di riferimento. Se l'utente ha già una tabella
   pronta (es. incollata da un documento), usala direttamente invece di
   richiederla campo per campo. Popola `product/reference/product-lines.yaml`
   a partire da `framework/schema/product-lines.template.yaml`. Per ogni
   Product Line, chiedi esplicitamente il denominatore Reach (valore,
   fonte, owner) — se l'utente non lo sa ancora, lascialo `null` con nota,
   **non inventarlo**: il playbook è esplicito che un Reach non
   formalizzato resta un'approssimazione.
4. **Target annuale di riferimento per l'Impact** — serve per convertire
   un valore economico assoluto in punti Impact 1-10 (playbook, "Ideas
   prioritization"). Chiedi **esplicitamente l'incremento atteso**, non
   il totale a budget: "Qual è il **delta** di [EBITDA, o altra metrica
   economica che userete] atteso quest'anno rispetto all'anno
   precedente?" Un PM risponde naturalmente col totale a budget (es.
   "300k"): incalza per isolare l'incremento (es. "di cui 30k di crescita
   sull'anno precedente") — **il numero che serve è l'incremento**. Se ti
   dà solo il totale + una crescita %, calcola il delta e **fallo
   confermare**, non usarlo di iniziativa. Popola
   `product/reference/annual-target.yaml` da
   `framework/schema/annual-target.template.yaml`. Se il PM non lo sa
   ancora (BP/Budget dell'anno non ancora approvato), lascia `value:
   null` con nota — **non bloccare l'inizializzazione**, ma segnala che
   ogni Impact calcolato prima resta un'approssimazione qualitativa, non
   calibrata (stesso principio del denominatore Reach).
5. **Repository applicativi da collegare** — per ciascuno: URL git,
   nome/slug con cui va montato sotto `apps/`. Per ognuno esegui:
   `git submodule add <url> apps/<slug>`. Se l'utente non ha ancora repo
   da collegare, salta questo passo e nota in `.governance/config.yaml`
   che va fatto in seguito (non bloccare l'inizializzazione per questo).

   **Organizza `apps/` per dominio funzionale, non per org/repo
   sorgente.** Se i repository provengono da più organizzazioni o sorgenti
   (comune dopo un'acquisizione o un rebrand — un'org legacy + una nuova),
   non ricalcare quell'alberatura: raggruppa per dominio di prodotto
   (`apps/<dominio>/<repo>/`, es. `apps/employer/`, `apps/merchant/`)
   a prescindere da dove vive il codice. Un'alberatura per org di
   provenienza non riflette il dominio e rende più difficile a
   `idea-intake`/`prd-draft` orientarsi. Chiedi al PM quali domini usare
   se non è ovvio dai nomi dei repository.

   **Repository non ancora distribuito via git.** Se un sistema
   applicativo esiste ma il suo codice non è distribuito via git — es.
   recuperabile solo via CLI proprietaria o export locale (ERP, CRM
   legacy, un'org Salesforce), personale di chi lo esegue, non pinnato a
   un commit, non riproducibile con `git submodule update` — non forzare
   un submodule inesistente. Crea invece `apps/<slug>/` con:
   - un `.gitignore` annidato (`*` + `!.gitignore` + `!README.md`) che
     esclude da git lo snapshot locale ma tiene la cartella e la sua nota
     — vedi `CLAUDE.md`, "Esclusioni git locali a un'istanza";
   - un `README.md` che spiega come popolare la cartella (comando/CLI,
     credenziali necessarie) e i limiti: nessuna versione pinnata, ogni
     collega rigenera lo snapshot in locale;
   - una nota sotto `apps` in `.governance/config.yaml` che documenta
     l'eccezione.
   Sostituire con un vero submodule non appena il codice sarà distribuito
   via git.
5b. **Ambienti e utenti di prova** — serve perché il framework possa
   navigare le applicazioni con un utente di prova, via Chrome, per
   testare, riprodurre un bug, fare debug, verificare una consegna e fare
   screenshot (`app-test`, `demo-capture`; playbook, "Ambienti e utenti di
   prova"). Per ogni app collegata al passo 5:
   - **Ambienti**: quali livelli esistono (dev, stg, prod, preview
     per-PR…) e per ciascuno `base_url`, `allowed_hosts` (incluso il
     dominio del login federato), `tier`, che dati contiene, come ci si
     arriva (VPN, IP allowlist). Non inventare URL: se il PM non li sa,
     l'ambiente resta con `base_url: ""` e una nota.
   - **Utenti di prova già esistenti**: per ciascuno ambiente, persona
     (chi è, cosa vede), ruoli, metodo di login, MFA, owner, e **dove sta
     la password**. Proponi in quest'ordine: il password manager del team
     (`op://…`) o il Portachiavi (`keychain:…`) — l'unico modo in cui i
     colleghi che clonano le ritrovano; altrimenti il file locale
     `.governance/test-credentials.local.env` (non tracciato, permessi
     600), che il PM riempie **lui** con un editor dopo che l'hai creato.
     Chiedi di non incollare password in conversazione; se lo fa
     comunque, scrivile solo nel file locale. Segui i passi 2-4 di
     `test-accounts`.
   - **Utenti che servirebbero ma non esistono ancora** (un admin su stg,
     un utente in sola lettura in produzione…): registrali come `status:
     wanted` con il motivo. È normale partire senza utenti: **non
     bloccare l'inizializzazione**. Quando qualcuno li crea e le
     credenziali compaiono nell'archivio, l'hook di sessione lo segnala e
     `test-accounts` li attiva — da lì `app-test` sa usarli.
   - **Driver browser** (blocco `browser:` in
     `framework/schema/governance-config.template.yaml`): di default
     `claude-in-chrome` (estensione Claude in Chrome, guida il Chrome
     reale — consiglia un **profilo Chrome dedicato ai test**, così i
     login di prova non toccano le sessioni personali del PM), oppure
     `playwright-mcp` (headless), o `manuale`. Chiedi il nome del profilo
     e annotalo in `note`.
   - **Produzione**: spiega che in produzione `app-test` resta in sola
     lettura e chiede conferma per ogni singola azione di scrittura;
     chiedi se esistono utenti creati apposta per agire in produzione
     (`production_writes: true`).
   Se l'istanza non ha ancora app né ambienti, crea il registro con
   `environments: []` e `accounts: []` — `test-accounts` lo popola dopo.
6. **Jira** (o altro tracker di esecuzione) — project key, URL board, e
   **come l'istanza si connette** (blocco `jira` in
   `framework/schema/governance-config.template.yaml`). Nessun
   collegamento realtime va creato qui, ma vale la pena impostare subito
   l'accesso programmatico, perché serve a `jira-sync` per il dedup e la
   riconciliazione:
   - **Path consigliato — Atlassian Remote MCP Server ufficiale** (OAuth
     2.1, nessun token da gestire):
     `claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp`
     poi `/mcp` in sessione per il login in browser. Registra
     `integration: atlassian-mcp` e il `cloud_id` (lo restituisce il
     tool `getAccessibleAtlassianResources`).
   - **Fallback** — una CLI Jira già presente nell'ambiente:
     `integration: "cli:<nome>"`.
   - **Nessun accesso programmatico** — `integration: manuale`:
     `jira-sync` preparerà i testi e il PM agirà a mano. Va bene per
     partire, si può aggiungere l'MCP in seguito.
   - **`delivery-watch`** (blocco `delivery_watch:` nello stesso file) —
     chiedi se il PM vuole attivare il monitoraggio dei movimenti delle
     card da comunicare agli stakeholder (ogni cambio di stato: in
     sviluppo, in review, bloccata, in produzione, bug risolto,
     regressione — ciascuno con la bozza di mail già pronta). Se sì
     (`enabled: true`):
     - `board_jql` — una JQL dell'**agenda del team** (sprint aperti,
       lavoro in corso — non l'intero backlog del progetto) per
       intercettare anche le card **non** collegate a un'idea (lavoro
       andato dritto su Jira → riconciliata con un'idea esistente se la
       cita, altrimenti l'idea viene creata in automatico con una
       descrizione sommaria dalla card). Proponi un esempio sul progetto
       dichiarato, es. `project = ABC AND (sprint in openSprints() OR
       statusCategory = "In Progress")`, e falla provare con
       `searchJiraIssuesUsingJql` per vedere quante card restituisce.
       `""` = solo idee con `jira.card_id`;
     - `backfill_scope` — `active` (default: ogni card non collegata
       dell'agenda diventa un'idea, il framework resta allineato a ciò
       su cui il team lavora davvero) o `on_event` (solo le card che si
       muovono — per una `board_jql` larga);
     - `backfill_max_per_run` — oltre quante idee nuove in un giro il
       backfill si ferma e lascia decidere il PM (default 10);
     - `default_product_line` — a quale product line assegnare le idee
       create per backfill quando non è inferibile dalla card;
     - `blocked_status_names` / `regression_labels` — se la board usa
       stati/label specifici per "bloccata"/"regressione" oltre al flag
       Impediment;
     - `review_status_names` — come si chiamano sulla board gli stati di
       review (es. "Code Review", "QA"); vuoto = ogni stato il cui nome
       contiene "review";
     - `channel` — come il PM comunica di solito (informativo, non usato
       per inviare);
     - chiedi se vuole un **cron cloud agent** (`/schedule`) che esegua
       `delivery-watch` in modalità detect senza sessione aperta
       (giornaliero/notturno se vuole avvisare gli stakeholder appena una
       card si muove e trovare ogni mattina il framework allineato
       all'agenda del team) — in tal caso l'MCP Atlassian va connesso
       anche nell'ambiente cloud.
     Nessun tool MCP nuovo da allowlistare: `delivery-watch` usa
     `getJiraIssue` (con `expand:"changelog"`) e `searchJiraIssuesUsingJql`,
     gli stessi già previsti per `jira-sync` (passo 7).
7. **Fonte delle metriche** (blocco `metrics` in
   `framework/schema/governance-config.template.yaml`) — c'è un modo
   programmatico per leggere NSM e KPI dai dati di produzione (un MCP
   server, una CLI, un'API — dipende dallo stack dell'istanza)? Se sì:
   `metrics.configured: true`, `integration` (`mcp:<server>` /
   `cli:<nome>` / `api:<nome>`), `probe` (come verificarlo — per un MCP il
   prefisso dei suoi tool; per una CLI/API un comando o una chiamata
   read-only rapida), `reauth` (il comando esatto per rimetterlo su quando
   scade). **Chiedi esplicitamente se il connettore scade a ogni
   sessione** (tipico dei login OAuth interattivi): se sì, annotalo in
   `note` — `check-connectors.sh` mostrerà il `reauth` a ogni avvio.
   Chiedi anche se l'istanza ha **altri connettori** (design, SQL
   ad-hoc…): vanno nella lista `connectors` con gli stessi campi. Se non
   c'è nulla: `metrics.configured: false`, non scrivere il resto del
   blocco — `nsm-watch`/`measurement-watch` chiederanno i valori
   al PM. Se c'è una fonte collegata, spiega che **`path-watch` si
   attiva di default** (sottoblocco `metrics.paths`): a ogni intake, PRD
   e Backlog Refinement suggerirà **e applicherà** alle idee i path utente
   da monitorare, trovati nel catalogo dell'analytics, leggendone una
   baseline aggregata, e li applicherà anche **nello strumento**
   (funnel/report salvato creato o riusato e allineato, eventi mancanti
   come pianificati), con modifiche solo reversibili sugli oggetti
   creati dal framework e una conferma esplicita prima di modificare un
   oggetto creato da altri o di fare un'azione irreversibile
   (`metrics.paths.write`, skill `path-watch` passo 6). Chiedi se tenerlo attivo (`enabled: false` per
   spegnerlo), se lo strumento va lasciato in sola lettura
   (`write.enabled: false`) e se c'è una **cartella/spazio dedicato** dove
   mettere gli oggetti creati (`write.folder` — consigliato: tiene il
   lavoro del framework separato da quello degli analisti). Chiedi anche,
   per ogni Product Line, se la **dashboard dei path** va creata nuova
   (default) o se c'è già una dashboard del team da usare — in quel caso
   scrivi il suo riferimento in `product-lines.yaml` →
   `analytics_dashboard.ref` con `created_by_framework: false` (il
   framework ci gestirà solo i grafici che aggiunge lui); per
   spegnerla, `write.dashboards.enabled: false`. Lascia i
   default degli altri campi salvo indicazioni. **Nessuna credenziale nel config** (né altrove nel repo
   tracciato) — solo il *nome* e i *comandi*.
8. **Eventuali altre configurazioni rilevanti** — canale Slack/Teams per
   comunicazioni, altro che l'utente ritenga utile avere a portata di
   mano nel config.
9. **Materiale di contesto aziendale già disponibile** — chiedi se il PM
   ha materiale (bilanci pubblici, slide, export Confluence, documenti
   strategici) utile a capire il business/l'azienda, non solo il
   prodotto. Se sì, non serve trascriverlo a mano ora: crea `context/`
   (vedi sotto) e invita il PM a droppare i file lì; a fine intervista
   richiama la skill `context-intake` per processarli. Se non ha ancora
   materiale pronto, va bene: `context/` resta popolabile in qualunque
   momento successivo, non è un blocco per l'inizializzazione.

   **Sorgenti documentali collegate.** Molto contesto vive in cartelle
   condivise che il team già mantiene aggiornate. **Proponi esplicitamente
   il menu** di sistemi che il framework sa gestire e chiedi quali usa
   questo team:

   | Opzione | Integrazione tipica | Note |
   |---|---|---|
   | **Google Drive / Google Docs** | un server MCP per Google Drive; `ecosystem: google` | `reauth: /mcp` |
   | **OneDrive / SharePoint (Microsoft 365)** | un server MCP per Microsoft 365 / Graph; `ecosystem: microsoft` | `reauth: /mcp` |
   | **Confluence** | il Remote MCP Atlassian (lo stesso di `jira`, se già collegato) o un connettore dedicato; `ecosystem: confluence` | |
   | **Altro store via MCP** | qualunque server MCP che elenchi cartelle e legga file | — |

   Il menu **non è esclusivo**: il team può collegarne più d'uno (Drive
   **e** SharePoint), o nessuno. Per ogni sistema che il team usa:
   - aiutalo a collegare il server MCP (`claude mcp add …`, poi `/mcp` per
     il login) se non è già presente;
   - registra **una voce `connectors:`** con `name`, `ecosystem`,
     `integration: "mcp:<server>"`, `probe` (prefisso dei suoi tool),
     `reauth`, `note` (chiedi se il login scade a ogni sessione →
     annotalo, `check-connectors.sh` mostrerà il `reauth` a ogni avvio);
   - dentro, la lista `folders:` — per ciascuna cartella: `link` (URL),
     `label` parlante, `topic` (argomento `context/`, es. "finanza",
     "mercato-competitor").

   Vedi `framework/schema/governance-config.template.yaml`. Per i sistemi
   che il team **non** usa: non scrivere nulla — `context-watch` non li
   interrogherà. Da qui in poi sarà **`context-watch`** a controllare
   periodicamente queste cartelle (e come parte del Backlog Refinement):
   applica gli aggiornamenti di routine, manda in approvazione i
   cambiamenti materiali, e in ogni caso manda un recap al PM (vedi
   playbook, "Contesto aziendale", sottosezione "Aggiornamento di routine
   vs. cambiamento materiale").

10. **Team di sviluppo** — chi lo compone e cosa sa fare. Serve a
    `team-fit`, che propone chi potrebbe prendere in carico un PRD
    incrociando l'How con le competenze del team. Per ogni persona
    raccogli, senza presumere: nome (o handle), email **solo se il team
    la vuole tracciare** (default `""`, come per `pm_roster`), seniority,
    gli slug delle voci `apps/` che presidia (quelle collegate al passo
    5), tag di competenza liberi (linguaggi, framework, aree),
    disponibilità in prosa, note di contesto. In più, la **capacità** su
    cui si pianificano gli slot della roadmap (playbook, "Capacità del
    team e slot della roadmap"): il catalogo di competenze con cui il
    team tech stima (poche famiglie larghe — es. backend, frontend,
    mobile, ux, qa, data, devops), se il team lavora in squad separate,
    l'overhead (default 0.2), e per persona `fte` dedicato al prodotto,
    ripartizione sulle competenze e assenze già note (solo date). Segui
    i passi 3 e 3b di `team-roster`. Se l'utente ha già una
    tabella/export pronto, usalo direttamente; se la capacità non è
    nota ora, lascia `fte: null` — le cerimonie lo segnaleranno. Popola
    `product/reference/team.yaml` da `framework/schema/team.template.yaml`.
    Se il PM non ha il dato pronto ora, va bene: crea lo scaffold vuoto
    (solo header, `members: []`) e nota che `team-roster` lo popola in
    seguito — **non bloccare l'inizializzazione**. Il roster è
    **descrittivo, non valutativo**: competenze e presidio, non giudizi
    di performance. Vedi playbook, "Team di sviluppo e staffing di un PRD
    (`team-fit`)".

11. **Modelli di reporting** — in che forma i dati del framework
    arrivano a chi decide (roadmap, metriche, aggiornamenti). **Non
    saltare questo passo**: senza viste dichiarate il framework produce
    dati che nessuno vede, e il PM finisce a compilare a mano le slide di
    prima in parallelo (playbook, "Modelli di reporting"). Chiedi prima:
    *"L'azienda ha già formati che dovete rispettare — una roadmap per la
    leadership, un deck di MBR, una pagina Confluence, un foglio di
    KPI?"*
    - **La roadmap aggiornata a ogni cerimonia.** Qualunque sia il caso
      sotto, una vista di roadmap va dichiarata con `cadence:
      per_ceremony`: è quella che `log-ceremony` rigenera da sola alla
      chiusura di ogni cerimonia (e `pending-approval` a ogni
      approvazione che tocca piano o RICE), con scadenze, RICE e commenti
      di cerimonia — playbook, "Modelli di reporting", "La roadmap si
      aggiorna da sola". Default `framework:roadmap-di-lavoro`; se
      l'azienda ha il suo formato di roadmap, è quello.
    - **Progetto nascente, nessun formato**: proponi il set minimo
      standard — `roadmap-di-lavoro` (`per_ceremony`) +
      `metriche-scorecard` — e mostra il resto del catalogo
      (`framework/models/README.md`: `roadmap-now-next-later`,
      `roadmap-trimestrale`, `aggiornamento-settimanale`). Per ogni
      vista scelta chiedi pubblico, destinatari, cadenza, destinazione
      (dove la pubblicherà il PM) e Product Line.
    - **Azienda strutturata, formati esistenti**: per ciascun formato
      fatti dare il file (droppato in conversazione) o il link, poi
      trascrivilo come modello aziendale in
      `product/reference/models/<id>.md` seguendo la modalità setup di
      `report-render` ("Trascrivi un modello aziendale"): sezioni e
      ordine del formato, mappatura di ogni campo sui dati del framework,
      campi senza fonte in `gaps` con la gestione scelta dal PM. Il
      formato di roadmap aziendale prende `cadence: per_ceremony` al
      posto di `roadmap-di-lavoro`, se il PM lo conferma. Se il
      formato è lungo o il PM non lo ha a portata di mano, dichiara la
      vista su un modello standard come ponte e annota in `note` che va
      sostituita dal modello aziendale — **non bloccare
      l'inizializzazione**.
    - I due casi convivono (formato aziendale per la leadership, modello
      standard per la mail settimanale).
    Obiettivo minimo: almeno una vista di roadmap `per_ceremony` e una
    di metriche. Se
    il PM non ne vuole nessuna, scrivi il file con `views: []` e il
    motivo in un commento: è una scelta, non una dimenticanza.

Non forzare un ordine rigido se l'utente fornisce più informazioni insieme
(es. incolla una trascrizione di un meeting di kickoff): estrai tutto ciò
che serve da lì e chiedi solo quello che manca.

## Cosa scrivere

1. `.governance/config.yaml` (crea la cartella `.governance/` se non
   esiste) da `framework/schema/governance-config.template.yaml` —
   compila i campi noti dall'intervista: `project`, `initialized_at`,
   `pm_roster`, `framework.upstream_ref` (`git rev-parse upstream/main`
   se disponibile, altrimenti `HEAD`), il blocco `jira` e — se il PM lo
   attiva — il blocco `delivery_watch` (passo 6), il
   blocco `browser` (passo 5b — `configured: false` se il PM non ha ancora
   un driver), il blocco `metrics` e la lista `connectors` (passo 7 — solo ciò che
   esiste; se non c'è una fonte metriche, `metrics.configured: false` e
   stop; se il PM ha dichiarato cartelle di contesto al passo 9, una o più
   voci `connectors:` con `ecosystem` e la lista `folders:`), `apps`.
   Il blocco `sync` (`auto_pull`/`auto_push`, default `true` entrambi) è
   ciò che attiva la sincronizzazione automatica con `origin` per tutte
   le skill successive (vedi playbook, "Sincronizzazione dell'istanza
   (`origin`)") — menziona all'utente che può spegnerle qui (per
   un'istanza mono-PM, o un setup git particolare) se non le vuole.
   Se questa istanza serve solo per training/demo (nessun dato reale da
   persistere), puoi aggiungere `dry_run: true`: ogni skill girerà in
   simulazione finché non la togli (vedi playbook, "Modalità dry-run
   (simulazione)"). Per un'istanza operativa normale **non** aggiungerla.
   `short_ref_prefix` (default `PG`): il prefisso degli handle corti
   delle idee di **governance** (`PG-042`), assegnati da
   `backlog-refinement`. **Non suggerire la sigla del prodotto o del
   progetto.** Il prefisso deve restare un namespace *distinto* da
   `jira.project_key` e dagli slug in `apps/`: `PG-042` (idea) e
   `EPITA-121` (card Jira) non devono potersi confondere in riunione.
   - Se il PM non ha preferenze: lascia `PG`, non scrivere la chiave.
   - Se ne vuole uno più parlante: accetta solo un token che dica
     "governance" (es. `GOV`, `PGOV`), **mai** uguale (case-insensitive)
     a `jira.project_key`. Se propone la project key o una sigla di
     prodotto, **rifiuta e spiega perché** (la confusione idea/ticket
     emersa proprio così su un'istanza reale).
2. `product/reference/product-lines.yaml` (da template).
3. `product/reference/annual-target.yaml` (da
   `framework/schema/annual-target.template.yaml`) — con l'incremento
   raccolto al passo 4 dell'intervista, o `value: null` con nota se non
   ancora noto.
4. `product/reference/friction-log.yaml` (da template, vuoto).
   `product/reference/stakeholders.yaml` (da
   `framework/schema/stakeholders.template.yaml`, con `stakeholders: []`)
   — l'identikit condiviso degli stakeholder. Non si compila all'init:
   cresce col lavoro tramite `stakeholder-profile` (playbook,
   "L'identikit degli stakeholder e il rapporto individuale"). Il
   rapporto individuale di ogni PM
   (`.governance/stakeholder-relationships.local.yaml`) non si crea qui:
   è locale al clone, lo crea `stakeholder-profile` al primo uso.
   `product/reference/team.yaml` (da `framework/schema/team.template.yaml`)
   — con i membri raccolti al passo 10 dell'intervista, o solo l'header
   con `members: []` se il PM non aveva il dato pronto (lo popola
   `team-roster` in seguito).
   `product/reference/glossary.yaml` (da
   `framework/schema/glossary.template.yaml`, con `terms: []`) — il
   vocabolario di dominio dell'istanza (keyword con le facce di prodotto,
   business e tech, e dizionario); lo popola la skill `glossary`, richiamata
   da `prd-draft`, `idea-intake`, `inbox-triage`, `discovery-questions`,
   `log-ceremony` e `context-intake` ogni volta che una parola chiave viene
   decisa (alla conferma del PM).
   `product/reference/reporting-models.yaml` (da
   `framework/schema/reporting-models.template.yaml`) — le viste
   dichiarate al passo 11, e i modelli aziendali trascritti in
   `product/reference/models/<id>.md` (da
   `framework/schema/report-model.template.md`). Nessun report si genera
   all'init: i dati ancora non ci sono; la prima roadmap aggiornata esce
   da sola alla chiusura del primo Backlog Refinement, le altre viste le
   produce `report-render`.
   `product/reference/test-environments.yaml` (da
   `framework/schema/test-environments.template.yaml`) — ambienti e
   utenti di prova del passo 5b, anche solo `environments: []` /
   `accounts: []`. **Nessun valore di credenziale**: solo riferimenti.
   Se il PM userà riferimenti `local:`, crea l'archivio locale con
   `bash .claude/hooks/test-credentials.sh init-local` (permessi 600,
   escluso dal `.gitignore` di root — l'helper si rifiuta se non lo è) e
   digli di aprirlo con un editor per inserire i valori; poi
   `bash .claude/hooks/test-credentials.sh status` per verificare che si
   risolvano.
   Non creare qui `product/reference/nsm-tracking.yaml`: baseline e
   target delle NSM spesso richiedono un giro su DataBricks/analytics
   che non è pratico fare a metà di questa intervista — lo scaffolda la
   skill `nsm-watch` al suo primo run, quando il PM ha il tempo di
   recuperare i valori con calma.
5. Scaffold vuoto: `product/ideas/`, `product/prds/`,
   `product/roadmap/snapshots/`, `product/roadmap/iterations/`,
   `product/reports/`,
   `product/ceremonies/`,
   `product/approvals/pending/`, `product/approvals/decided/`,
   `product/demos/recipes/`, `product/demos/captures/`,
   `product/tests/runs/`,
   `product/inbox/` (con `.gitkeep` dove servono, git non traccia
   cartelle vuote). `product/inbox/` è già coperta dal `.gitignore` di
   root (contenuto non tracciato — vedi skill `inbox-triage`): non
   toglierla dal `.gitignore` per questa istanza. `product/demos/` è
   tracciata (recipe e manifest); solo
   `product/demos/captures/*/screenshots/` è escluso dal `.gitignore` di
   root (artefatti binari — vedi skill `demo-capture`).
6. `context/` alla **radice del repository** (non sotto `product/`, vedi
   playbook sezione "Contesto aziendale") — con `.gitkeep` se resta
   vuota. A differenza di `product/inbox/`, **non va aggiunta al
   `.gitignore`**: il contenuto che ci finisce (via `context-intake`) è
   già la trascrizione tracciabile, non il materiale grezzo. Se il PM ha
   fornito materiale al passo 9 dell'intervista, droppalo qui e richiama
   `context-intake` prima di chiudere l'inizializzazione.
   Se il PM ha dichiarato **cartelle di contesto** al passo 9 (una o più
   voci `connectors:` con `folders:`), crea anche `context/.sources-seen.yaml`
   da `framework/schema/sources-seen.template.yaml` (registro di cosa
   `context-watch`/`context-intake` hanno già pescato, tracciato da git).
   Se non ne ha dichiarate, non crearlo: lo scaffolda la prima skill che
   fa un pull (stesso principio di `nsm-tracking.yaml`).
7. `.claude/settings.local.json` — le **allow entries dei tool del
   connettore dichiarato** (passo 6/7 dell'intervista), così le skill non
   si fermano a chiedere permesso per azioni che il metodo impone già
   (probe del connettore, dedup, e — per un bug confermato — la creazione
   del ticket, che è un passo obbligato non interattivo: vedi playbook,
   "Alimentazione del bucket delle idee", punto a, e "Connettori esterni").
   La parte stack-agnostica (helper `governance-*.sh`, git read-only) è già
   in `.claude/settings.json` (proprietà framework) — qui va **solo** ciò
   che dipende dal connettore di questa istanza:
   - connettore `mcp:<server>` / `atlassian-mcp` → allowlista i suoi tool
     di **lettura e ricerca** e quello di **creazione ticket**. Per
     Atlassian: `mcp__atlassian__searchJiraIssuesUsingJql`,
     `mcp__atlassian__getJiraIssue`, `mcp__atlassian__getVisibleJiraProjects`,
     `mcp__atlassian__getAccessibleAtlassianResources`,
     `mcp__atlassian__createJiraIssue`. Per un altro server MCP, gli
     equivalenti con il suo prefisso.
   - connettore `cli:<nome>` → `Bash(<nome> <sottocomando>:*)` per i
     sottocomandi di ricerca/lettura e creazione ticket.
   - connettore `manuale` o assente → non scrivere nulla qui.
   - **driver browser** (`browser.integration`, passo 5b) → per
     `claude-in-chrome` i tool `mcp__claude-in-chrome__*` di navigazione e
     lettura (aprire/cambiare tab, navigare, leggere la pagina, trovare
     elementi, compilare form, cliccare, screenshot, console e rete); per
     `playwright-mcp` gli equivalenti col suo prefisso. **E**, solo se il
     PM lo vuole, `Bash(bash .claude/hooks/test-credentials.sh resolve:*)`:
     senza, ogni login di `app-test` chiederà il permesso di leggere la
     credenziale (una rete di sicurezza in più, utile se l'istanza ha
     utenti di produzione). `status`/`check`/`init-local` sono già in
     `.claude/settings.json` (non espongono valori).
   - **fonte metriche** (`metrics.integration` `mcp:*`/`cli:*`) → i tool
     di **lettura** (elenco del catalogo: eventi, pagine/schermate, funnel
     o report salvati; metadati di un oggetto; query di aggregati) e, se
     `metrics.paths.write.enabled` non è `false`, quelli delle scritture
     **reversibili** di `path-watch`: creare e aggiornare la definizione
     di funnel/report/dashboard, spostare in una cartella, aggiungere
     eventi pianificati o descrizioni al tracking plan. **Non**
     allowlistare i tool delle azioni irreversibili (eliminazione,
     merge/blocco/rinomina di eventi e proprietà, invio o cancellazione di
     dati, impostazioni di progetto, permessi): la skill chiede già
     conferma esplicita prima di usarli, e il prompt di permesso di Claude
     Code è una seconda rete di sicurezza voluta.
   - **connettori sorgente di contesto** (ogni voce `connectors:` con
     `folders:`, passo 9 — possono essere più d'uno: Drive **e**
     SharePoint) → per **ciascuno** allowlista **solo** i suoi tool di
     lettura/elenco (per un `mcp:<server>`: quelli col suo prefisso che
     elencano una cartella e leggono un file — tipicamente ricerca/elenco
     file e lettura contenuto/metadati). **Mai** i tool di
     creazione/modifica/spostamento/condivisione: `context-watch` e
     `context-intake` leggono queste cartelle in sola lettura.
   **Mostra al PM l'elenco esatto che stai per allowlistare e chiedi
   conferma** — è l'unico punto in cui l'inizializzazione tocca dei
   permessi. `.claude/settings.local.json` non è tracciato da git (è
   proprietà istanza, vedi `CLAUDE.md`): ogni collega che clona lo rigenera
   o lo copia a parte.

## Dopo l'inizializzazione

- Fai un commit dedicato, es. `Initialize governance instance: <nome
  progetto>`.
- **Sincronizza il repo**: esegui
  `bash .claude/hooks/governance-sync.sh push "init-governance-project: inizializzazione <nome progetto>" .governance/ product/ context/`
  (vedi playbook, "Sincronizzazione dell'istanza (`origin`)"). Da questo
  momento in poi è quest'helper — richiamato da tutte le altre skill — a
  tenere allineati `origin` e i cloni del team.
- Riepiloga all'utente cosa è stato creato e cosa resta da fare (es.
  submodule non ancora collegati, denominatori Reach non ancora
  formalizzati, **target annuale di Impact non ancora dichiarato**
  (`product/reference/annual-target.yaml`, `value: null`), materiale di
  contesto aziendale non ancora fornito se `context/` è rimasta vuota,
  **anagrafica del team non ancora popolata** se `team.yaml` ha
  `members: []`, **utenti di prova** ancora `wanted` o senza credenziali
  su questo clone (`test-credentials.sh status` — `test-accounts` li
  completa; i colleghi che clonano non ricevono il file locale), o **capacità non dichiarata** se mancano il catalogo
  `competencies` o gli `fte` — `team-roster` la riempie (senza, il
  capacity check e lo slot plan non si calcolano); **modelli di reporting**
  dichiarati come ponte su un modello standard in attesa del formato
  aziendale, o `views: []` — `report-render` in modalità setup li
  completa). Indica quali viste sono state dichiarate, quale è la roadmap
  che si rigenera a ogni cerimonia, e quando uscirà il primo report (alla
  chiusura del primo Backlog Refinement). Se `product-lines.yaml` ha
  `stakeholders` dichiarati, suggerisci `stakeholder-profile` (modalità
  semina) per iniziare l'identikit dei principali — le bozze per loro
  escono comunque, con tono neutro, finché non c'è.
- Ricorda che da questo momento in poi nessuna scrittura in `product/`
  deve avvenire senza passare da `product/approvals/pending/` — vedi
  `CLAUDE.md` e `framework/playbook.md`.
