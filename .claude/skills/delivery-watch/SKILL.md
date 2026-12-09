---
name: delivery-watch
description: Osserva il tracker di esecuzione e rileva OGNI movimento di una card (entrata in sviluppo, in review, ogni altro cambio di colonna, consegna in produzione, bug risolto, card bloccata, regressione) sulle iniziative con jira.card_id e su una board_jql configurata; annota ogni evento in una coda in product/reference/delivery-watch.yaml che sopravvive tra le sessioni e per ciascuno prepara già la bozza di mail agli stakeholder. Confronta ogni inizio lavori e ogni consegna con lo slot previsto dallo slot plan dello snapshot (in linea, in anticipo, in ritardo) e tiene la serie degli scarti, che dice se le stime del team sono ottimistiche. Tiene il framework allineato all'agenda reale del team: ogni card attiva della board non collegata a un'idea viene prima riconciliata con le idee esistenti e, se non corrisponde a nessuna, diventa un'idea creata in automatico con una descrizione sommaria dalla card (scadenza, bug, priorità). Nessun invio automatico — le bozze le manda il PM a mano; per le consegne (delivered/bug_resolved) l'avviso di conclusione è obbligatorio e condiziona il passaggio dell'idea a done. Usala periodicamente, come parte del Backlog Refinement, o via cron (/schedule).
---

# delivery-watch

`jira-sync` Pull risponde a "dov'è adesso questo ticket": denormalizza lo
stato corrente sull'idea (`jira.status`), ma non tiene memoria del valore
precedente e non legge il `changelog` della card. Tra una sessione e
l'altra il PM perde il fatto che una card è partita, è andata in review,
si è bloccata, è andata in produzione o è regredita — proprio
l'informazione che serve per tenere gli stakeholder nel ciclo.

`delivery-watch` è la watch che rende quel monitoraggio periodico e
**persistente**: **ogni movimento di una card è un evento** (nessun
cambio di stato si perde), finisce in una coda che sopravvive tra le
sessioni, e per ciascuno la watch **prepara già la bozza di mail** agli
stakeholder. Il default è comunicare: il PM manda la bozza (a mano) o,
per eccezione, la archivia con un motivo. Non invia mai nulla da sola.
Per le **consegne** (`delivered`, `bug_resolved`) la mail non è una
scelta: è l'avviso di conclusione obbligatorio, e l'idea passa a
`status: done` solo quando è `sent` o `waived` (playbook, "Avvisare gli
stakeholder della conclusione").

Vedi playbook, sezione "Transizioni di delivery rilevanti per gli
stakeholder (`delivery-watch`)": è la fonte normativa della tassonomia e
del confine "segnala, non comunica".

## Quando usarla

- **Standalone — POLL + DETECT**: "controlla la delivery", "ci sono
  novità sui ticket collegati?". Rileva i cambi dall'ultimo giro e li
  accoda; recap al PM.
- **Standalone — TRIAGE**: "smarchiamo la coda di delivery" → cammina le
  voci aperte (`drafted` e `pending`) una per una: il PM rivede la bozza
  già pronta e la manda, la archivia con un motivo, o la lascia.
- **Durante il Backlog Refinement**: `backlog-refinement` la lancia come
  **task in background** nella sweep di apertura (come la riconciliazione
  Jira — la sweep dev'essere calcolo, non attesa di I/O; vedi playbook,
  "La sweep di apertura dev'essere calcolo, non attesa di I/O"). Non gira
  inline. Il recap confluisce nel `decisions.yaml` via `log-ceremony` —
  non scriverlo tu.
- **Via cron**: il PM può creare un cloud agent con `/schedule` che
  esegue `delivery-watch` in modalità detect. Il cron **non fa triage e
  non manda nulla**: rileva, accoda con la bozza pronta, committa. La
  cadenza decide quanto è tempestivo l'aggiornamento allo stakeholder
  (giornaliera per un "appena si muove"). Il promemoria via hook
  (`check-delivery-queue.sh`) rende la coda visibile alla sessione
  interattiva successiva. Richiede l'MCP Atlassian connesso anche
  nell'ambiente cloud e `sync.auto_push` abilitato. È anche il **sync
  notturno con l'agenda del team**: con `board_jql` configurata, ogni
  giro crea (o riconcilia) le idee delle card attive non ancora
  tracciate, così il framework la mattina dopo rispecchia su cosa il
  team sta davvero lavorando. Le idee nate così restano
  `backfill_review_needed: true` finché il PM non le rivede.

## Prerequisiti

Istanza inizializzata con `jira.configured: true` **e**
`delivery_watch.enabled: true` in `.governance/config.yaml`. Altrimenti
**no-op silenzioso**: l'istanza non ha attivato questa watch, non c'è
niente da controllare (non è un guasto).

## Perimetro

- **Default**: ogni idea con `jira.card_id` valorizzato e `status` non
  `done`/`aborted`/`declined`.
- **In più**, se `delivery_watch.board_jql` è configurata: le card
  restituite da quella JQL — **l'agenda del team** (sprint aperti, lavoro
  in corso), non l'intero backlog del progetto. Una card di `board_jql`
  **non collegata** a nessuna idea viene prima **riconciliata** con le
  idee esistenti e, se non corrisponde a nessuna, l'idea viene **creata
  in automatico** (passo 6). Quali card ci entrano lo dice
  `delivery_watch.backfill_scope`: `active` (default) = ogni card non
  collegata non ancora in categoria `done`, più quelle che arrivano a
  `done` in questo giro; `on_event` = solo le card su cui scatta un
  evento (comportamento precedente, per board_jql larghe).
- Override per-istanza (opzionali) in `.governance/config.yaml`,
  `delivery_watch:`: `blocked_status_names`, `regression_labels`,
  `default_product_line`, `review_status_names`. Se non dichiarati, la
  watch usa status category + flag Impediment + issuetype, e riconosce la
  review dal nome dello stato (contiene "review", senza distinzione di
  maiuscole).

## Tassonomia degli eventi

`getJiraIssue(cloudId, key, expand:"changelog")` restituisce
`fields.status.statusCategory.key` (`new` / `indeterminate` / `done` —
universale su ogni board), `fields.assignee`, `fields.labels`,
`fields.issuetype.name`, il custom field "Flagged"/"Impediment", e
`changelog.histories[]` con `{created, author, items:[{field, fromString,
toString}]}`.

**Ogni movimento è un evento.** Ogni riga di `changelog.histories[]`
con un item `field:"status"` successiva all'ultimo giro (`created` >
`tickets[].last_polled_at`) produce **esattamente un** evento — anche se
tra due giri la card ha fatto più passi (In Progress → In Review → Done
sono tre eventi, non solo l'ultimo stato). La riga si classifica con la
**prima** regola che la descrive, in quest'ordine: `regression` →
`delivered`/`bug_resolved` → `blocked` → `in_review` →
`entered_development` → `status_changed`. Il flag Impediment, l'assegnatario
e le label (item non di stato) producono gli eventi indicati sotto.

| `event_type` | Rilevazione | `suggested_framing` | `suggested_audience` |
|---|---|---|---|
| **`entered_development`** | Cambio di stato da categoria `new` a `indeterminate` (inizio lavori). **In più**, per le board che non spostano la colonna: item `field:"assignee"` da vuoto → valorizzato con categoria corrente `new`/`indeterminate`, solo se la card non ha già un `entered_development` dopo l'ultimo `delivered`/`regression`. `to` = stato nuovo (o nome assegnatario). | `update` | Stakeholders della `product_line` + `idea.proposer` (se esterno). |
| **`in_review`** | Stato entrato in uno di `delivery_watch.review_status_names` (confronto senza maiuscole); se la lista è vuota, un nome di stato che contiene "review". | `update` | Stakeholders della `product_line` + `idea.proposer` (se esterno). |
| **`status_changed`** | Qualunque altro cambio di stato non coperto dalle righe sopra (es. In Review → In Progress, To Do → Ready for QA). `from`/`to` = nomi degli stati. | `update` | Stakeholders della `product_line` + `idea.proposer` (se esterno). |
| **`delivered`** | `last_seen_category` ≠ `done` **e** categoria corrente = `done` **e** `issuetype` ≠ Bug. | `reassurance` | `idea.proposer` (se esterno) + stakeholders della `product_line`. Se UI visibile → suggerisci `demo-capture`. |
| **`bug_resolved`** | come `delivered` ma `issuetype` = Bug. | `reassurance` | Chi ha segnalato il bug (`idea.proposer`) + stakeholders della `product_line`. |
| **`blocked`** | custom field "Flagged" → `Impediment` (dal `changelog`), **oppure** status entrato in un nome di `delivery_watch.blocked_status_names`. | `criticality` | `idea.proposer` + stakeholders della `product_line`. |
| **`regression`** | `last_seen_category` = `done` **e** categoria corrente `indeterminate`/`new` (riapertura), **oppure** label in `delivery_watch.regression_labels` aggiunta. | `criticality` | `idea.proposer` + stakeholders della `product_line`. |

- **Prima vista di un ticket = baseline, non evento** (popola solo
  `tickets[]`).
- `suggested_audience` si deriva **sempre** da
  `product/reference/product-lines.yaml` (voce con `name ==
  idea.product_line` → `stakeholders: []`) + `idea.proposer` (se
  esterno; se vuoto — tipico di un'idea di backfill non ancora
  confermata — solo gli stakeholder della `product_line`, senza
  ricavarlo dal reporter della card). È un **default**: il PM
  conferma/edita i destinatari prima di mandare.
- Dedup: `card_id` + `event_type` + `occurred_at`. Un evento già in
  `queue[]` (anche `sent`/`dismissed`) non si ri-accoda.

## Passi

> **Dry-run.** Se la skill è stata invocata in modalità simulazione
> (argomento `dry-run`, o `dry_run: true` in `.governance/config.yaml`),
> applica il contratto della sezione "Modalità dry-run (simulazione)" del
> playbook: esegui `pull`, probe del connettore, poll dei ticket e la
> classificazione degli eventi normalmente (sono tutte letture) — ma
> **non** scrivere `product/reference/delivery-watch.yaml`, **non**
> creare idee di backfill, **non** toccare `jira.*` sulle idee, **non**
> invocare `governance-sync.sh push`. Mostra come testo il recap completo
> (eventi che avresti accodato + card che avresti collegato a un'idea esistente + idee che avresti creato, con la descrizione sommaria e gli eventuali candidati) e chiudi con
> `🔍 DRY-RUN — nessun file scritto, nessun commit, nessun push.`

### Modalità POLL + DETECT (default)

0. **Sincronizza e leggi in blocco** (uso standalone): `bash
   .claude/hooks/governance-sync.sh pull`, poi `bash
   .claude/hooks/governance-dump.sh delivery` —
   `product/reference/delivery-watch.yaml` + `product-lines.yaml` +
   tutte le `idea.yaml` + l'ultimo snapshot approvato (lo `slot_plan`)
   in un colpo. Se richiamata da
   `backlog-refinement`, il `pull` unico della sweep è già stato fatto:
   non rifarlo.

1. **Verifica il connettore `jira`** con il `probe` dichiarato. "Dichiarato
   ma irraggiungibile ≠ `manuale`" (playbook, "Connettori esterni"):
   segnala *cosa* non risponde, proponi il comando `jira.reauth`, chiedi
   al PM se riautenticare e ritentare o procedere. Se si procede senza:
   **run rimandato**, nessuna scrittura, promemoria di rilanciare
   `delivery-watch` quando il connettore torna su. Con `jira.integration:
   manuale` (o `delivery_watch.fixture` valorizzato per il test): chiedi
   al PM di incollare, per ogni card nel perimetro, lo stato corrente e
   le transizioni dall'ultimo giro (tutte, non solo l'ultimo stato).

2. **Scaffolda `product/reference/delivery-watch.yaml`** da
   `framework/schema/delivery-watch.template.yaml` se non esiste.

3. **Costruisci la lista dei ticket** nel perimetro: le `jira.card_id`
   delle idee attive + i risultati di `delivery_watch.board_jql` via
   `searchJiraIssuesUsingJql` (se configurata).

4. **Per ogni ticket**: `getJiraIssue(cloudId, key, expand:"changelog")`.
   **SOLA LETTURA** — mai `transitionJiraIssue` / `editJiraIssue` /
   `addCommentToJiraIssue`.

5. **Confronta con l'entry in `tickets[]`** (assente = baseline, non
   evento) e classifica **ogni** riga del `changelog` successiva
   all'ultimo giro secondo la tassonomia — una riga di stato, un evento.
   Prendi `occurred_at` e `actor` dalla riga di `changelog.histories[]`
   che ha prodotto la transizione.

6. **Card di `board_jql` SENZA idea collegata** (nessuna `idea.yaml` ha
   quel `jira.card_id`) che rientrano in `backfill_scope` (Perimetro):
   prima la riconciliazione, poi — solo se non riconcilia — la
   creazione. Ogni card si tratta una volta sola: dal giro successivo è
   collegata a un'idea ed entra nel perimetro di default.

   **Si automatizza solo il caso che scorre senza intoppi.** Ogni volta
   che la strada non è univoca — un riferimento che punta a più idee, a
   un'idea chiusa o a un'idea che ha già un'altra card, o un giro che
   creerebbe troppe idee insieme — la watch **non scrive nulla** su
   idee e card: mette la card in `backfill_held[]` di
   `product/reference/delivery-watch.yaml` con il motivo, e la decide il
   PM (in un run interattivo subito, altrimenti nel triage). Un run non
   presidiato (cron) non risolve mai un intoppo da solo, né con un
   default.

   a. **Riconciliazione certa → collega, non creare.** Una card è
      certamente di un'idea esistente se c'è un **riferimento esplicito**,
      non una somiglianza: la card cita lo `short_ref` (`PG-042`) o lo
      slug di un'idea; un'idea cita la chiave della card in `notes`,
      `source/` o `key-points.yaml` (un `grep` della chiave su
      `product/ideas/` basta); oppure la card è figlia (epic/parent)
      di una card già collegata a un'idea. Nel caso **figlia**, il lavoro
      è già tracciato dall'idea dell'epic: niente idea nuova, niente
      scrittura — una riga nel recap. Negli altri casi, se l'idea ha
      `jira.card_id: null` ed è attiva (non `done`/`declined`/
      `aborted`), scrivi `jira.card_id`/`url`/`status`/`last_polled_at`
      sull'idea (fatto osservato, stessa esenzione di `jira-sync`;
      **non** toccare `status` dell'idea: l'allineamento lo conferma il
      PM, come nella Riconciliazione di `jira-sync`, passo 4). La chiave
      si cerca a parola intera (`ABC-12` non è `ABC-123`). Intoppi →
      `backfill_held[]`, nessuna scrittura e nessuna idea creata:
      - più idee rivendicano la stessa card → `reason:
        ambiguous_reference`;
      - l'idea citata ha già un'altra card → `reason:
        idea_has_other_card` (card aggiuntiva della stessa iniziativa o
        lavoro distinto? lo dice il PM);
      - l'idea citata è `done`/`declined`/`aborted` → `reason:
        idea_closed` (lavoro ripartito su un'idea chiusa: riaprirla,
        farne una nuova o è un seguito? lo dice il PM).
   b. **Riconciliazione plausibile → candidati.** Cerca tra le idee non
      `declined`/`aborted`/`done` e senza `jira.card_id` quelle che
      potrebbero essere la stessa iniziativa (parole chiave di summary e
      description della card contro `title`/`summary`/`notes`, stessa
      product line). Sono **ipotesi**: non si collega nulla, si
      passano a `idea-intake` come `backfill_candidates` (`idea_id` +
      motivo del match in una riga). Le risolve il PM nel triage.
   c. **Tetto per giro.** Se le card da creare in questo giro sono più
      di `delivery_watch.backfill_max_per_run` (default 10), non crearne
      nessuna: è il segno di una `board_jql` più larga dell'agenda (o del
      primo giro su una board già piena). Vanno tutte in
      `backfill_held[]` con `reason: too_many`. In un run interattivo
      chiedi subito al PM: creare tutte, solo alcune, o correggere la
      `board_jql` / passare a `backfill_scope: on_event`. Sotto il
      tetto, procedi.
   d. **Crea l'idea**: invoca `idea-intake` in **modalità backfill** (non
      interattiva) passando la card e gli eventuali candidati.
      `idea-intake` crea `product/ideas/{data}-{slug}/` con
      `source.type: jira_backfill`, `source.ref` = chiave card,
      `jira.*` popolati, una descrizione sommaria dalla card, la
      classificazione inferita (`issuetype: Bug` → `bug`), la scadenza
      dalla `duedate`, priorità/sprint/fixVersion/epic in `notes`,
      `backfill_review_needed: true`, `rice_history` vuoto. Gli eventi
      di questo giro sulla card si associano all'idea nuova
      (`backfilled_idea: true`); senza eventi la card entra comunque in
      `tickets[]` come baseline.

   **Ogni giro rivaluta `backfill_held[]`**: una voce `held` la cui card
   nel frattempo è stata collegata a un'idea (dal PM o da `jira-sync`), o
   è uscita da `board_jql`, passa a `hold_status: resolved` con
   `resolution: superseded`; le altre restano, senza duplicarle (chiave =
   `card_id`). Le voci `resolved` non si cancellano (audit).

   Con `backfill_scope: on_event`, una card non collegata senza eventi
   in questo giro **non** si tratta (né riconciliazione né creazione).
   Una card non collegata già in categoria `done` alla prima vista non
   si crea in nessuno scope: è lavoro concluso prima che la watch la
   vedesse, non agenda.

7. **Per ogni evento nuovo** (dedup su `card_id`+`event_type`+`occurred_at`,
   non già in `queue[]`): calcola `suggested_framing`,
   `suggested_audience`, `draft_headline` (una riga PM-facing). Append a
   `queue[]` con `id` = `{YYYY-MM-DD}-{card_id}-{event_type}` (se lo
   stesso `id` esiste già per un'altra transizione, suffisso `-2`, `-3`…).
   **Confronto con lo slot** (`slot_check`) per `entered_development`,
   `delivered` e `bug_resolved`: cerca l'idea nello `slot_plan`
   dell'ultimo snapshot approvato (playbook, "Capacità del team e slot
   della roadmap") e confronta la settimana di `occurred_at` con
   `start_week` (inizio lavori) o `end_week` (consegna). `delta_weeks`
   positivo = in ritardo, negativo = in anticipo; `on_plan` se lo scarto
   è sotto le 2 settimane. Un'idea senza slot → `outcome: no_slot` (è
   partita o è stata consegnata senza stima: segnalalo, è lavoro che la
   capacità non vedeva). Per `blocked`/`regression` niente `slot_check`,
   ma nel recap indica la fine stimata dello slot: un blocco su una voce
   che deve finire tra due settimane pesa più di uno su una che finisce
   tra due mesi. Nessuno snapshot o `slot_plan` vuoto → `slot_check:
   null`, una riga nel recap. È un fatto osservato confrontato con una
   stima: non tocca né lo slot né la stima.

7b. **Prepara la bozza di mail — per ogni evento, senza aspettare il
   triage.** Per gli eventi diversi da `delivered`/`bug_resolved`:
   componi `draft_subject` e `draft_body` dal `suggested_framing`
   (aggiornamento: dov'è adesso, cosa succede dopo, chi ci lavora;
   criticità: cosa è successo, impatto atteso, quando ci sarà un
   aggiornamento — mai un'ipotesi sui tempi non presente nella card;
   **unica fonte di tempi ammessa oltre alla card:** per un
   aggiornamento (`entered_development`, `in_review`, `status_changed`)
   la bozza può dire la fine prevista dello slot, **al mese e come stima
   del team** ("il rilascio è previsto per novembre, secondo la stima
   del team"), solo se lo slot ha `estimate_basis: committed` — mai per
   `blocked`/`regression`, dopo cui la stima non vale finché il team non
   la rivede, e mai da una stima `rough`),
   `draft_recipients` = `suggested_audience`, `triage_status: drafted`.
   Il corpo si regge da solo per chi lo riceve: nome leggibile
   dell'iniziativa (`summary`, non lo slug), stato in parole semplici
   (non il gergo della board), link alla card solo se il destinatario è
   interno. **Testo semplice pronto per il client di posta** (playbook,
   "Testi che il PM manda a mano: visibili e pronti da copiare"):
   niente Markdown, un paragrafo per riga, nessun simbolo grafico,
   nessuna firma, `[DA COMPLETARE: …]` per un dato mancante. Nel YAML
   `draft_body` è un blocco letterale `|` con la stessa struttura.
   **Calibrata sui destinatari** (playbook, "L'identikit degli
   stakeholder e il rapporto individuale"): identikit in
   `product/reference/stakeholders.yaml` × rapporto del PM in
   `.governance/stakeholder-relationships.local.yaml` (senza voce vale
   `new`; in un run non presidiato il file locale c'è solo se il cron
   gira sul clone del PM — altrimenti calibra sul solo identikit e
   dillo). Forma e distanza, mai la sostanza; la riga `Calibrazione: …`
   si mostra solo quando il PM apre la coda, non si salva nella voce. **Una mail per card per giro:** se lo stesso giro rileva più
   eventi sulla stessa card, la bozza sta sulla voce più recente e
   racconta il percorso ("è passata in review e poi in produzione");
   le altre voci hanno `merged_into` = `id` di quella voce e niente
   `draft_*`. Se tra quegli eventi c'è un `delivered`/`bug_resolved`,
   il percorso confluisce nell'avviso di conclusione (triage, ramo d) e
   tutte le voci della card restano `pending`. Per
   `delivered`/`bug_resolved` nessuna bozza qui: serve prima il giudizio
   del PM sulla Definition of Done (triage, ramo d) → `triage_status:
   pending`.

8. **Aggiorna `tickets[]`** con lo snapshot corrente di ogni ticket
   letto (compresa la `duedate` in `last_seen_duedate` — tieni da parte
   il valore precedente: serve al passo 9b), e `last_watch` (`run_at`, `tickets_polled`, `connector_status`,
   `board_jql_status`).

9. **Se il connettore è raggiungibile**, rinfresca `jira.status` e
   `jira.last_polled_at` sulle `idea.yaml` toccate — fatto osservato,
   scrittura diretta, **non passa da `product/approvals/pending/`**
   (stessa esenzione di `jira-sync`). Non toccare altro sull'idea. Non
   giudicare la Definition of Done: "in produzione per Jira" si riporta,
   la valutazione è del PM. Non toccare lo slot né la stima di delivery:
   il prossimo `roadmap-snapshot` usa la data reale di
   `entered_development` come inizio dello slot.

9b. **Scadenze: confronta, non scrivere.** Per ogni idea collegata
   (esclusa quella appena creata per backfill, la cui scadenza è già
   un'ipotesi da confermare al triage) confronta la `duedate` della card
   con la scadenza dell'idea — `mandate.due_date` per un `mandate`,
   altrimenti `deadline.due_date`. La scadenza dell'idea l'ha dichiarata
   o confermata il PM: la watch **non la sovrascrive e non la riempie
   mai** (playbook, "La provenienza dei campi: ciò che ha detto una
   persona vince"). Segnala nel recap solo ciò che è nuovo:
   - la card è stata **appena collegata** (passo 6a) e la sua `duedate`
     è diversa da quella dell'idea, o l'idea non ne ha;
   - la `duedate` della card è **cambiata** rispetto al
     `last_seen_duedate` di inizio giro (messa, spostata o tolta) e non
     coincide con la scadenza dell'idea. Un ticket la cui voce in
     `tickets[]` non ha ancora il campo (prima vista, o coda scritta
     prima che esistesse) è baseline, non cambiamento.
   Le divergenze già segnalate e invariate non si ripetono una per una:
   una riga con il conteggio. Cosa ne fa il PM non è della watch: per
   `deadline` la aggiorna in conversazione (con `deadline.note`), per un
   `mandate` serve una proposta `mandate_update` in `pending/`, oppure
   tiene la sua data e la card resta com'è (la watch non modifica mai la
   card).

10. **Recap al PM — SEMPRE**, anche se non c'è nulla:
    - **Eventi nuovi**: raggruppati per card nell'ordine in cui sono
      avvenuti (il percorso della card), con l'`id` in
      **prima colonna** (playbook, "Ogni elenco prodotto dal sistema è
      indirizzabile"), `card_id`, `idea_ref` con `summary` e R · I · C ·
      E + RICE dell'idea ("—" e il motivo se senza RICE — playbook, "Ogni riga che parla di un'idea si capisce da sola"),
      `from → to`, `suggested_framing`, e se la bozza è pronta
      (`drafted`) o aspetta il triage (`pending`, consegne).
    - **Le bozze, per intero** — subito sotto, una per voce `drafted`
      di questo run: intestazione con `id` e `draft_headline`, poi tre
      blocchi di codice `text` separati — **A** (`draft_recipients`
      separati da `; `), **Oggetto**, **Testo** — senza altro dentro, così
      il PM le legge senza aprire file e le incolla nel client di posta.
      Non copiarle negli appunti qui (sono più d'una): lo si fa nel
      triage, una alla volta.
    - **Rispetto al piano**: per gli eventi con `slot_check`, una riga
      per voce — *in linea*, *in anticipo di N settimane*, *in ritardo di
      N settimane*, *senza slot* — e per i blocchi la fine stimata che
      mettono a rischio. Poi la **serie**: delle ultime consegne in
      `queue[]` con `slot_check` (fino a 10), quante in linea, in
      anticipo, in ritardo, e lo scarto medio. Se almeno metà sono in
      ritardo di 2 settimane o più, dillo esplicitamente: le stime o
      l'overhead del team (`capacity.overhead_pct` in `team.yaml`) sono
      probabilmente ottimistici — proponi di parlarne in Iteration
      Planning e, se il team concorda, `team-roster` per l'overhead. Non
      cambiare nulla tu.
    - **Agenda del team riallineata**: card collegate a un'idea
      esistente per riferimento esplicito (passo 6a, con l'idea e il
      riferimento trovato), card figlie di un'epic già tracciata, e
      **idee create per backfill** — slug, card, `summary`,
      classificazione e scadenza abbozzate, ed eventuali possibili
      duplicati. Ricorda al PM di rivederle al triage.
    - **Scadenze divergenti** (passo 9b): `idea_ref` con `summary`,
      scadenza dell'idea, `duedate` della card (e quella precedente se è
      cambiata), e cosa può fare il PM. Nessuna scrittura.
    - **Card in sospeso** (`backfill_held[]` `held`): chiave, summary
      della card, motivo in parole semplici, da quando. In un run
      interattivo risolvile adesso con il PM (stesse scelte del triage,
      passo 3b); in un run non presidiato elencale e basta.
    - **Coda**: bozze pronte da mandare (`drafted`) e voci da smarcare
      (`pending`), comprese quelle dei run precedenti — con l'invito a
      mandarle: ogni movimento ha il suo aggiornamento.
    - **Invariato**: quanti ticket saltati perché non cambiati (una
      riga, non l'elenco).
    - **Rimandato**: connettore/`board_jql` irraggiungibile non
      controllato.

11. Per un evento `delivered` su un'iniziativa con **UI visibile** →
    **suggerisci `demo-capture`** (non invocarla) per allegare "cosa si
    vede adesso" alla futura mail. Se il registro degli utenti di prova
    ha un utente sull'ambiente di produzione, suggerisci anche `app-test`
    (`verify`, sola lettura) per confermare che la consegna si veda
    davvero prima del giudizio DoD — un suggerimento, non un gate. Per
    un `bug_resolved`, lo stesso con `app-test` (`repro`): se il bug non
    si riproduce più, la chiusura è più solida.

12. **Sincronizza il repo**: se hai scritto qualcosa, esegui
    `bash .claude/hooks/governance-sync.sh push "delivery-watch: <n> eventi, coda <m>, <k> backfill" product/reference/delivery-watch.yaml product/ideas/`
    (vedi playbook, "Sincronizzazione dell'istanza (`origin`)"). Se
    richiamata da `backlog-refinement`, questo commit è **distinto** da
    quello della sweep (tocca `product/reference/` e le eventuali idee di
    backfill, non le `idea.yaml` della sweep) — non lo si accorpa.
    L'auto-apply di `idea-intake` (backfill) potrebbe aver già fatto il
    suo commit; questo passo cattura il resto.

13. Se chiamata da `backlog-refinement`, **restituisci il recap** perché
    venga incluso nel log della cerimonia — non scrivere tu in
    `decisions.yaml`, è compito di `log-ceremony`.

### Modalità TRIAGE ("smarchiamo la coda di delivery")

0. `bash .claude/hooks/governance-sync.sh pull`; leggi
   `product/reference/delivery-watch.yaml`.

1. **Elenca le voci `queue[]` con `triage_status` `drafted` o `pending`**
   (escluse quelle con `merged_into`, che viaggiano con la voce in cui
   sono confluite), ordinate `criticality` > `reassurance` > `update`,
   poi per `occurred_at`.
   Tabella con l'`id` in prima colonna, poi `idea_ref`, `summary` e
   R · I · C · E + RICE dell'idea collegata (playbook, "Ogni riga che parla di un'idea si capisce da sola"). Segnala **a parte** le idee con
   `backfill_review_needed: true`.

   **Accorpa per card**: più voci aperte della stessa card (anche di giri
   diversi, non ancora mandate) diventano **una sola mail** che racconta
   il percorso — la bozza si riscrive sulla voce più recente, le altre
   prendono `merged_into` e perdono i `draft_*`. Lo stakeholder riceve
   un aggiornamento con lo stato vero di oggi, non tre mail in fila.

2. **Cammina OGNI voce** con il PM. Per una voce `delivered` o
   `bug_resolved` vale il ramo **(d)** al posto di (a)/(b); per le altre
   la bozza è già pronta (passo 7b; se manca — voce di un run vecchio —
   componila ora con le stesse regole):
   - **(a) MANDA** → **mostra la bozza al PM pronta da copiare — NON
     inviarla**: tre blocchi `text` (A, Oggetto, Testo), e copia il Testo
     negli appunti con `bash .claude/hooks/copy-to-clipboard.sh` (dillo
     al PM; Oggetto e A su richiesta, stesso helper). Il PM conferma/edita
     destinatari e testo (se dà la versione finale, aggiorna i `draft_*`
     e ricopiala). Quando il PM dice di averla
     mandata → `triage_status: sent`, `sent_at` (data dichiarata dal
     PM); stesso esito su tutte le voci con `merged_into` = questa. Il
     testo resta nella voce come trail.
   - **(b) DISMISS** — l'eccezione, non la regola: ogni movimento merita
     un aggiornamento. → `triage_status: dismissed`, `dismiss_reason`
     (chiedi il motivo, non lasciarlo vuoto — audit; es. "card spostata
     per errore e tornata indietro"). Stesso esito sulle voci con
     `merged_into` = questa.
   - **(c) SALTA** → lascia la voce com'è (resta in coda; l'hook
     continua a ricordarla).
   - **(d) AVVISO DI CONCLUSIONE** (solo `delivered`/`bug_resolved`) —
     **niente dismiss**: la consegna va comunicata (playbook, "Avvisare
     gli stakeholder della conclusione").
     1. Chiedi al PM se il "Done per Jira" è Done per la Definition of
        Done dell'istanza (mai presunto). Se no → (c), resta `pending`.
     2. Apri sull'idea una voce `conclusion_notices` (`kind: delivered`,
        `detected_by: delivery-watch`, `source_ref` = `id` della voce di
        coda) se non c'è già; componi `subject`/`body` (framing
        *rassicurazione*: cosa è cambiato, da quando, come si vede —
        screenshot da `demo-capture` se c'è UI — e quando se ne guarderà
        l'impatto) e `recipients` da `suggested_audience` (il PM
        conferma/edita), in testo semplice pronto da copiare, mostrata
        e copiata negli appunti come al ramo (a). `notice_status: drafted`, e la voce di coda
        `triage_status: drafted`. Se la card ha altre voci aperte
        (es. un `in_review` non ancora mandato), il percorso entra
        nell'avviso e quelle voci prendono `merged_into` = questa (ne
        seguono l'esito). **Mostra la bozza — NON inviarla.**
        La bozza vive sull'idea, non nei `draft_*` della coda: non
        duplicarla.
     3. Quando il PM dice di averla mandata → `notice_status: sent`,
        `sent_at` (data dichiarata dal PM); **nello stesso passo**
        `status: done` e `done_at` = data della transizione Jira
        (`occurred_at`; se vuota, chiedila — mai "oggi" per default);
        voce di coda `triage_status: sent`, `sent_at`.
     4. Se il PM dichiara che non c'è nessuno da avvisare →
        `notice_status: waived` + `waived_reason` (dato dal PM, mai
        presunto); nello stesso passo `status: done`/`done_at`; voce di
        coda `triage_status: dismissed`, `dismiss_reason` = lo stesso
        motivo.
     Se il PM rimanda, la voce resta `drafted`/`pending` e l'idea **non**
     passa a `done`: l'hook `check-conclusion-notices.sh` la ricorda.

3. **Per ogni idea con `backfill_review_needed: true`**, una alla volta:
   - **Se ha `backfill_candidates`**, chiedi prima: "è la stessa
     iniziativa di <candidato>?" (mostra entrambe con `summary` e
     R · I · C · E). Se il PM conferma un candidato → **riconcilia**:
     scrivi `jira.*` della card sull'idea candidata (se ha già un'altra
     card, chiedi quale tenere come principale e annota l'altra in
     `notes`), riporta sull'idea candidata ciò che il backfill aveva
     raccolto e lei non ha (scadenza dalla card come proposta al PM,
     righe `Jira: …` in `notes`), ripunta a lei `idea_ref`/`idea_slug`
     delle voci di coda e di `tickets[]` della card, e **rimuovi la
     cartella dell'idea di backfill** (`git rm`, nello stesso commit:
     è un abbozzo automatico mai deciso — la storia git lo conserva).
     Se ha già uno `short_ref` o è citata da una cerimonia, non
     rimuoverla: `status: declined`, `decline_reason: "duplicato —
     riconciliata con <short_ref/slug>"`. Allinea `status` della
     candidata come nella Riconciliazione di `jira-sync`, passo 4
     (conferma del PM). Se nessun candidato è quello giusto, svuota
     `backfill_candidates` e prosegui.
   - Il PM conferma/corregge `classification`, `product_line`,
     `proposer` (vuoto nel backfill: proponi come candidato il reporter
     della card, dalla riga `Jira: reporter` in `notes` — il PM lo tiene,
     indica chi ha davvero proposto l'iniziativa, o lo lascia vuoto),
     `summary` e la scadenza abbozzata dalla `duedate` (tenerla,
     correggerla o toglierla — `deadline.note` riscritta col motivo del
     PM); se è lavoro spurio → `status: declined`/`aborted` +
     `decline_reason`. In ogni caso azzera `backfill_review_needed`.

3b. **Per ogni voce `backfill_held[]` con `hold_status: held`** — il PM
   sceglie, la skill applica, la voce passa a `resolved` con
   `resolution` (una riga, le parole del PM) e `resolved_at`:
   - `ambiguous_reference` → quale delle idee citate è quella giusta
     (collega come al passo 6a) o nessuna (crea il backfill, passo 6d);
   - `idea_has_other_card` → stessa iniziativa (la card si annota in
     `notes` dell'idea come card aggiuntiva; resta fuori da
     `jira.card_id`, che è una sola) o lavoro distinto (crea il
     backfill);
   - `idea_closed` → riaprire l'idea (collega la card; lo `status`
     torna a uno attivo solo su conferma del PM, e per un'idea `done`
     la misurazione già chiusa resta com'è), farne una nuova (crea il
     backfill, con l'idea chiusa in `notes`), o lavoro spurio;
   - `too_many` → creare tutte (passo 6d, senza tetto per questo giro),
     solo quelle indicate dal PM (le altre `resolved` con `resolution:
     escluse dal PM`), o correggere `board_jql`/`backfill_scope` (lo fa
     il PM, la config non la scrive questa skill — le voci restano
     `held` e il giro successivo le rivaluta).

4. **Sincronizza il repo**:
   `bash .claude/hooks/governance-sync.sh push "delivery-watch: triage — <k> bozze, <s> inviate, <j> dismiss, <d> idee done" product/reference/delivery-watch.yaml product/ideas/`.

5. Ricorda al PM: le bozze **non partono da sole**. Le manda lui; il
   testo inviato resta nella voce di coda. Le bozze `drafted` non ancora
   mandate restano contate dall'hook finché non sono `sent`/`dismissed`.

## Relazione con jira-sync

- `jira-sync` **Pull** denormalizza lo **stato corrente** del ticket
  sull'idea (`jira.status`), a beneficio di
  `backlog-list`/`roadmap-snapshot`.
- `jira-sync` **Riconciliazione** collega idee *già esistenti* (senza
  RICE, `jira.card_id: null`) a card Jira attive trovate per parole
  chiave.
- `delivery-watch` fa un **proprio read del `changelog`** (che Pull non
  legge) per rilevare i **cambi**, e parte dal verso opposto: dalle card
  dell'agenda del team (`board_jql`) verso le idee. Collega da sola solo
  per riferimento esplicito, propone i candidati plausibili, e **crea
  idee nuove** per le card che non corrispondono a nessuna (cosa che la
  Riconciliazione non fa).

Se `delivery-watch` e `jira-sync` Pull scrivono entrambe
`jira.status`/`jira.last_polled_at`, è lo **stesso fatto osservato**:
last-writer-wins è innocuo. Nessun sync realtime; Jira resta la fonte di
verità per l'esecuzione.

## Cosa NON fare

- **Mai inviare una comunicazione.** `delivery-watch` prepara la bozza
  per ogni evento, ma l'invio è sempre manuale. Nessun percorso
  batch/cron che spedisce a persone.
- **Mai saltare un movimento.** Ogni riga di stato del `changelog` dopo
  l'ultimo giro è un evento, anche se la card è già oltre: il percorso si
  accorpa nella mail, non si perde.
- **Mai decidere che un evento è "chiuso" o irrilevante** — accoda, il
  PM smarca (stesso principio di `nsm-watch`/`mandate-watch`: segnala,
  non decide).
- **Mai silenziare una voce `pending`** solo perché è vecchia — resta in
  coda finché il PM non le dà un esito.
- **Mai scrivere in `product/ideas/`** oltre a
  `jira.status`/`jira.last_polled_at`, al collegamento `jira.*` per
  riferimento esplicito (passo 6a), alla creazione di backfill (via
  `idea-intake`), e — **solo nel triage** — alla riconciliazione di un
  backfill confermata dal PM (passo 3) e, ramo (d), a
  `conclusion_notices`, `status: done`/`done_at`.
- **Mai collegare una card a un'idea per somiglianza.** Solo un
  riferimento esplicito collega da solo (passo 6a); una somiglianza è un
  candidato che decide il PM.
- **Mai risolvere un intoppo del backfill in un run non presidiato.**
  Riferimento ambiguo, idea chiusa o con un'altra card, troppe idee in
  un giro → `backfill_held[]`, nessuna scrittura, nessun default.
- **Mai archiviare (dismiss) un `delivered`/`bug_resolved`** e mai
  scrivere `status: done` senza una voce `conclusion_notices` `sent` o
  `waived` — e mai un `waived` senza motivo dato dal PM.
- **Mai dedurre la Definition of Done** — "in produzione per Jira" si
  segnala; la valutazione DoD è del PM.
- **Mai bloccare la sweep del Backlog Refinement** — connettore giù =
  run rimandato, la cerimonia prosegue.
- **Mai pollare in loop / realtime** dentro la skill — è una watch
  "pull".
- **Mai modificare la card su Jira** (nessun `transition`/`edit`/`comment`).
