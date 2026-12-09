# Claude Product Governance Framework

Un framework per fare **Product Governance dentro Claude Code**, invece che
in un tool separato dal lavoro reale (Aha!, Jira-come-backlog-idee, ecc.).

L'idea di fondo: il Product Manager scrive comunque il PRD ogni giorno,
partendo da email e trascrizioni. Se quell'attività avviene già in Claude
Code, la governance (RICE, roadmap, tracciamento) può diventare un
**sottoprodotto automatico** di quel lavoro, invece che un compito separato
che nessuno mantiene. Il contesto completo del perché è nato questo
progetto è in [`examples/epassi-ita/docs/vision-brief.md`](examples/epassi-ita/docs/vision-brief.md).

## Due repository, non uno

Questo repository è il **framework astratto**: metodo (playbook) + motore
(skill Claude Code) + template di schema. **Non contiene mai dati reali di
un progetto** — nessuna idea, nessun PRD, nessun submodule applicativo.

Per usarlo su un progetto reale, si crea un'**istanza**: un fork di questo
repo, inizializzato con i dati specifici di quel progetto (chi sono i PM,
gli stakeholder, quali repository applicativi collegare, il progetto Jira).
Progetti scollegati tra loro (es. due prodotti diversi, due aziende diverse)
sono fork indipendenti dello stesso framework.

```
repo canonico (questo)  ──fork──▶  istanza progetto A  (dati reali A + submodule A)
                          ──fork──▶  istanza progetto B  (dati reali B + submodule B)
```

Ogni istanza può in seguito tirare giù aggiornamenti del metodo
dall'upstream (nuove skill, playbook raffinato) senza perdere i propri dati,
perché le due cose vivono in cartelle separate (vedi sotto).

## Come creare una nuova istanza

```bash
# 1. Fork del repo canonico su GitHub (bottone "Fork", non "clone" del canonico)
# 2. Clona il TUO fork
git clone <url-del-tuo-fork>
cd <cartella>

# 3. Bootstrap: attiva gli hook di protezione e il remote upstream
./bootstrap.sh

# 4. Apri Claude Code in questa cartella e lancia la skill di inizializzazione
#    (intervista: PM assegnati, stakeholder, repo applicativi, Jira, ecc.)
```

Usa la skill **`init-governance-project`** (vedi `.claude/skills/`).
Scrive `.governance/config.yaml` (il marker che segna l'istanza come
inizializzata) e scaffolda `apps/` e `product/`.

## Struttura di un'istanza (dopo l'inizializzazione)

```
/
├── bootstrap.sh, .githooks/, framework/     ← di proprietà upstream (framework)
├── .claude/skills/                          ← di proprietà upstream (framework)
├── .governance/config.yaml                  ← config/marker di QUESTA istanza
├── framework/CHANGELOG.md                   ← cosa cambia per un'istanza a ogni evoluzione del metodo e cosa fare (lo legge sync-framework-updates)
├── apps/                                    ← repository applicativi, raggruppati per dominio funzionale
│   └── <dominio>/<nome-repo>/                (submodule git; o snapshot locale non-git per sistemi
│                                             legacy non ancora distribuiti via git — vedi init-governance-project)
├── context/                                 ← comprensione del business di QUESTA istanza, tracciata da git
│   ├── *.md                                 (modello di business, finanza, org, mercato — vedi sotto)
│   └── .sources-seen.yaml                   (stato del pull da cartelle collegate — scritto da context-watch)
└── product/                                 ← artefatti di Product Management di QUESTA istanza
    ├── inbox/                   ← raccoglitore universale, NON tracciato da git (.gitignore)
    │                              qualsiasi cosa arrivi a casaccio (email, thread, trascrizioni,
    │                              allegati, immagini) si butta qui; la skill inbox-triage la
    │                              analizza, classifica e smista, poi la svuota
    ├── ideas/{YYYY-MM-DD}-{slug}/
    │   ├── idea.yaml           (con analytics collegato: blocco monitoring — i path utente da monitorare, suggeriti e applicati da path-watch)
    │   ├── source/            (email, trascrizioni, allegati — arrivati via inbox-triage o diretti)
    │   └── discovery/         (domande per gli stakeholder in ogni fase di analisi e guide degli incontri, metodo socratico — skill discovery-questions;
    │                            dopo l'incontro le risposte si recepiscono e si propagano a punti chiave, brief, PRD, RICE in pending/)
    ├── prds/{slug}/
    │   ├── prd.md              (o prd-1-*.md, prd-2-*.md se spaccato)
    │   ├── .reviews/           (letture a freddo e panel di revisione: revisore IT, business scettico e altri personaggi — skill prd-review-panel)
    │   └── source/
    ├── ceremonies/{tipo}/{settimana-o-data}/
    │   ├── source/             (trascrizione grezza della riunione)
    │   └── decisions.yaml      (esito strutturato, link a cosa ha impattato)
    ├── roadmap/iterations/{YYYY-Www}.yaml   ← Piano di Iterazione: board a 4 bucket, output primario del Backlog Refinement (skill iteration-board per la vista)
    ├── roadmap/snapshots/{YYYY-Www}.yaml     ← rollup strategico per MBR/MTR, referenzia il Piano di Iterazione
    ├── reports/{vista}/{periodo}.md          ← viste per gli stakeholder (roadmap, scorecard metriche, aggiornamenti) generate da report-render
    │                                           secondo i modelli dichiarati in reference/reporting-models.yaml — derivate, mai editate a mano.
    │                                           La roadmap (vista per_ceremony, formato standard o aziendale) si rigenera da sola a fine di ogni cerimonia
    ├── approvals/{pending,decided}/
    ├── tests/runs/{data}-{slug}/  ← giri di app-test con un utente di prova (repro bug, verifica consegna, debug)
    │   ├── run.yaml                       (ambiente, utente per id, passi, esito — tracciato, NIENTE credenziali)
    │   └── screenshots/                   (NON tracciati, .gitignore)
    ├── demos/                    ← evidenza visiva di delivery (skill demo-capture)
    │   ├── recipes/{app-slug}.yaml        (come portare su ogni app in modalità demo — tracciato, NIENTE segreti)
    │   └── captures/{idea-slug}/
    │       ├── manifest.yaml              (record di audit: cosa/quale commit/quando — tracciato)
    │       └── screenshots/               (PNG dimostrativi — NON tracciati, .gitignore)
    └── reference/
        ├── product-lines.yaml
        ├── friction-log.yaml
        ├── glossary.yaml         ← il vocabolario condiviso: ogni parola chiave decisa, con il suo significato (dizionario) e come si dice per prodotto, business e codice — allineato alla Domain language dell'audit framework nelle app (skill glossary)
        ├── stakeholders.yaml     ← identikit condiviso degli stakeholder: cosa gli importa, come vogliono ricevere le informazioni, punti di attenzione come comportamenti osservati (skill stakeholder-profile). Il rapporto di ogni PM con loro sta in .governance/stakeholder-relationships.local.yaml (non tracciato); insieme calibrano le bozze che il PM manda
        ├── review-personas.yaml ← facoltativo: personaggi del panel di revisione dei PRD propri dell'istanza (es. un revisore di compliance di settore), oltre al catalogo del framework (skill prd-review-panel, modalità setup)
        ├── reporting-models.yaml ← quali viste produce l'istanza, per chi, ogni quanto: modelli standard (framework/models/) o aziendali
        ├── models/               ← formati aziendali trascritti (MBR, roadmap, KPI) con la mappatura campo → dato del framework
        ├── team.yaml             ← anagrafica del team di sviluppo: presidio apps/, competenze, disponibilità e capacità per competenza (FTE, assenze, squad — skill team-roster per popolarla), su cui si pianificano gli slot della roadmap. team-fit la incrocia con un PRD e ne fissa il `tech_reference` — il referente tecnico, mostrato poi in backlog-list / iteration-board / cerimonie
        ├── test-environments.yaml ← ambienti (dev/stg/prod/preview) e utenti di prova con cui il framework naviga le app via Chrome (skill test-accounts / app-test). Solo RIFERIMENTI alle credenziali: i valori stanno nel password manager o in .governance/test-credentials.local.env (non tracciato)
        └── delivery-watch.yaml   ← coda di triage delle transizioni di delivery da comunicare (skill delivery-watch; lazy, richiede jira + delivery_watch.enabled)
```

**Il punto d'ingresso per il materiale grezzo non ordinato è
`product/inbox/`**: il PM ci butta dentro qualsiasi cosa arrivi (una
mail, un thread, la trascrizione di un workshop, immagini) senza doverla
pre-classificare. La skill **`inbox-triage`** la analizza e decide, per
ciascun elemento: nuova idea, aggiornamento di un'idea/PRD già
esistente, bug, Strategic Exception, scarto al triage (`status: declined`
— non è roba da fare), o — se è troppo ambiguo — un'idea con
`status: needs_clarification`. In ogni caso — anche per bug, iniziative
mandatarie, debito tecnico e materiale che aggiorna un'idea o un PRD
esistente — prepara una **bozza di risposta** per chi l'ha mandato
(presa in carico, bug in agenda, eccezione in attesa di conferma, scarto
motivato, domande di chiarimento, aggiornamento ricevuto), una sola per
mittente, da rivedere e inviare a mano: nessuno stakeholder resta appeso.
Le bozze non ancora inviate le ricordano un hook di sessione e il Backlog
Refinement. Alla fine del run, `product/inbox/` resta vuota: tutto
quello che deve sopravvivere è già stato spostato in una cartella
tracciata.

`product/inbox/` è una comodità, **non un passaggio obbligato**: un PM
può sempre creare/modificare file sotto `product/ideas/` o
`product/prds/` direttamente (a mano, o chiedendo a `idea-intake`/
`prd-draft` di processare del materiale senza mai passare da lì).

`inbox-triage` è deliberatamente **garantista**: nel dubbio chiede,
invece di scrivere un record con dati inferiti o indovinati — un'idea
piena di errori fa lavorare il team su basi sbagliate, il che costa più
di una domanda in più (vedi il principio guida nella skill stessa).

Perché non si chiama tutto "governance": quella parola qui indica solo la
*configurazione* di come questa istanza è impostata, non il contenitore dei
dati. Il codice va in `apps/`, gli artefatti di prodotto in `product/` —
nomi che dicono cosa contengono.

**Regola non negoziabile:** nessuna skill scrive mai direttamente in
`product/ideas`, `product/prds` o `product/roadmap` — né manda in `context/`
un cambiamento *materiale* rilevato automaticamente — senza passare prima da
`product/approvals/pending/`. L'automazione propone, un umano approva.
Vedi `CLAUDE.md` e il playbook per il dettaglio.

## Contesto aziendale: `context/`

A differenza di `product/inbox/`, `context/` sta **alla radice del
repository** (non è materiale di prodotto — bilanci pubblici, org chart,
documenti societari ci stanno) ed è **tracciata da git**: contiene la
comprensione del business/azienda che `idea-intake` e `prd-draft` leggono
insieme al codice in `apps/`.

Il PM droppa lì qualunque materiale grezzo (Confluence, PDF, slide,
docx), poi la skill **`context-intake`** lo trascrive in file Markdown
per argomento, **citando sempre la fonte** (link se esiste, altrimenti
documento + chi l'ha fornito + data), e cancella l'originale — nessuna
copia raw persiste nel repo, né tracciata né gitignorata: un file locale
esisterebbe solo nel clone di chi l'ha processato, e farebbe divergere
silenziosamente il contesto tra le macchine del team.

**Cartelle documentali collegate.** All'avvio del progetto,
`init-governance-project` propone un menu di sistemi documentali —
**Google Drive**, **OneDrive/SharePoint**, **Confluence**, o qualunque
altro store via MCP — e per quelli che il team usa raccoglie gli accessi
e i link alle cartelle. Da lì la skill **`context-watch`** le controlla
periodicamente (standalone e come parte del Backlog Refinement) e porta in
`context/` i documenti nuovi o cambiati, **in sola lettura**:

- un **aggiornamento di routine** (il nuovo report trimestrale, cifre
  rinfrescate) viene **applicato direttamente**, con un recap al PM;
- un **cambiamento materiale** (un pivot di strategia, una NSM ridefinita
  — qualcosa che cambierebbe come si scrivono i PRD) va in coda di
  approvazione (`type: context_update`) e lo conferma il PM.

I connettori si dichiarano nella lista `connectors:`, una voce per
ecosistema, ciascuna con un campo `folders:`:

```yaml
connectors:
  - name: context-drive
    ecosystem: google
    integration: "mcp:<server>"     # un MCP server per Google Drive
    probe: "<prefisso tool MCP>"
    reauth: "/mcp"
    folders:
      - link: "<url cartella condivisa>"
        label: "Strategia & Board deck"
        topic: "strategia"          # argomento context/ suggerito
  - name: context-sharepoint
    ecosystem: microsoft
    integration: "mcp:<server>"     # un MCP server per Microsoft 365 / SharePoint
    probe: "<prefisso tool MCP>"
    reauth: "/mcp"
    folders:
      - link: "<url cartella condivisa>"
        label: "Bilanci e reporting"
        topic: "finanza"
```

Il file di stato `context/.sources-seen.yaml` (tracciato) registra cosa è
già stato trascritto, a quale revisione e con che materialità, così i run
successivi propongono solo ciò che è nuovo o cambiato. `context/` è un
documento vivo: quando materiale in lavorazione altrove (un PRD, un
elemento smistato da `inbox-triage`) rivela informazioni rilevanti,
quella skill propone l'aggiornamento a `context-intake`, che lo scrive
solo dopo conferma esplicita del PM.

## Il metodo

Il playbook genericizzato è in
[`framework/playbook.md`](framework/playbook.md) — RICE, A3 Thinking sui
PRD, specifiche scritte per il loro lettore (brief d'iniziativa, registro
dei punti chiave della fonte, lettura a freddo con lettori simulati prima
di condividere un PRD con persone o agenti che non erano nella
conversazione, poi un panel di revisione con agenti dalle personalità
diverse — revisore IT sul codice reale, business scettico sulle ipotesi
del RICE, voce dell'utente, sicurezza, finanza, pre-mortem — che
consiglia senza decidere), Discovery socratica (in ogni fase di analisi le domande
per gli stakeholder, la guida del prossimo incontro e il recepimento
delle risposte in tutti i materiali), cerimonie, meccanismo di approvazione, modalità dry-run per simulare
una cerimonia senza scrivere nulla (e `rollback-ceremony` per annullarne
una lanciata per errore), gestione delle frizioni con gli stakeholder.
È la fonte normativa che ogni skill deve rispettare.

Per un esempio completo e realistico di come tutto questo si applica in un
caso vero (con tanto di narrativa passo-passo), vedi
[`examples/epassi-ita/`](examples/epassi-ita/) — la prima istanza per cui
questo framework è stato disegnato.

## Aggiornare un'istanza col metodo più recente

```bash
# dentro un'istanza già inizializzata
git fetch upstream
```

poi usa la skill **`sync-framework-updates`**, che fa il merge e spiega in
linguaggio PM cosa è cambiato nel metodo (non solo il diff grezzo).

## Protezione del repo canonico

Gli hook in `.githooks/` (attivati da `bootstrap.sh`) sono un livello di
allerta precoce: bloccano localmente i push verso il repo canonico e
avvisano se un'istanza non è ancora inizializzata. **Non sono la vera
protezione** — sono aggirabili (`--no-verify`, o non installandoli affatto).

La protezione reale va configurata lato server, sul repo canonico:

- Branch protection su `main`: nessun push diretto, solo Pull Request
- Review obbligatoria prima del merge
- (Opzionale) restrizione di chi può fare merge

Chi amministra il repo canonico su GitHub deve configurare questo
separatamente — non è qualcosa che un file in questo repository può
garantire da solo.

## Cosa NON fare in questo repo (canonico)

- Non creare cartelle `apps/`, `product/` o `context/` qui: sono solo il
  risultato dell'inizializzazione di un'istanza (un fork), non
  appartengono al framework.
- Non aggiungere dati specifici di un progetto reale (idee, PRD, roadmap,
  stakeholder, contesto aziendale) — quelli vivono solo nei fork.
- Le uniche eccezioni sono i contenuti sotto `examples/`, che sono
  dichiaratamente un caso di studio, non dati operativi.

## Note per lavoro futuro

Spunti su cose esplicitamente fuori scope adesso (es. il livello
web/DB derivato per la fruizione delle roadmap), catturati mano a mano
per non perderli, in
[`framework/docs/future-work.md`](framework/docs/future-work.md). Non
sono un roadmap impegnativo — solo il posto dove non si perdono nel
frattempo.
