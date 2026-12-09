---
name: prd-review-panel
description: Raccoglie consigli sui PRD di un'iniziativa da un panel di agenti dalle personalità diverse — il revisore IT che controlla l'How contro il codice reale di apps/, il business scettico che chiede l'evidenza e confronta il PRD con le ipotesi del RICE, e secondo i segnali la voce dell'utente, sicurezza/privacy, lo scettico della misura, esercizio e supporto, finanza, l'avvocato del diavolo (pre-mortem), la lente di uno stakeholder che deve dire sì. Ogni personaggio dà un verdetto e rilievi con gravità; la skill li verifica, fa emergere le tensioni tra personaggi, li presenta al PM che sceglie quali raccogliere, e registra l'esito in .reviews/. Solo consigli: non approva, non boccia, non blocca lo stato del PRD. prd-draft la esegue già dentro la stesura, dopo la lettura a freddo; usala a mano per rivalidare un PRD cambiato, prima di un'approvazione, per configurare i personaggi dell'istanza (setup), o per aggiungere la colonna sezione ai panel registrati prima che esistesse (registri).
---

# prd-review-panel

Risponde a "**cosa direbbe di questo PRD chi dovrà approvarlo, costruirlo,
esercirlo?**" facendolo rivedere, prima della revisione umana, da agenti
con personalità e mestieri diversi. Il risultato sono **consigli**: il PM
sceglie quali raccogliere. Procedura, catalogo dei personaggi e
prompt sono in `framework/prompts/review-panel.md` — **leggilo prima di
iniziare**, insieme al playbook, "Scrivere per il lettore: dalla fonte
all'artefatto" (sottosezioni "La lettura a freddo", "Il panel di
revisione").

`prd-draft` esegue già questa logica dentro la stesura (passo 11b),
**dopo** la lettura a freddo — non serve rilanciarla subito dopo. Usala
quando: il PRD è cambiato in modo sostanziale, prima di un'approvazione
(`in_review → approved`), su un PRD scritto fuori dal framework
(insieme a `prd-draft retrofit`), o per gestire i personaggi dell'istanza.

## Cosa scrive (e cosa no)

Il panel **consiglia e basta**: il PM decide quali consigli raccogliere.
Non approva né boccia un PRD, non ne blocca né cambia lo `status`, non crea voci in `product/approvals/pending/`, non compie azioni in
uscita. Scrive, con scrittura diretta:

- `product/prds/{slug}/.reviews/panel-{YYYY-MM-DD}-iterazione-{N}.md` —
  l'esito (fatto osservato, come le letture a freddo);
- le **correzioni** ai PRD/brief e i **rischi** nella sezione *Rischi* —
  solo per i consigli che il PM ha scelto di raccogliere;
- le **domande per gli stakeholder** che il PM vuole porre, nel registro
  `product/ideas/{slug}/discovery/questions.yaml` (fase `prd_review`);
- in modalità `setup`, `product/reference/review-personas.yaml`, su
  richiesta esplicita del PM;
- la colonna **sezione** nei registri dei panel precedenti che non
  l'hanno (vedi "Registri dei panel senza la colonna sezione"), su
  conferma del PM.

Un rilievo che tocca il RICE **non** si risolve qui: si propone
`rice-update`, che passa da `pending/`.

## Prerequisiti

- Un PRD in `product/prds/{slug}/` (`draft` o `in_review`; su un
  `approved`/`superseded` solo su richiesta esplicita, e senza toccarne il
  testo: il panel produce solo il file in `.reviews/`).
- Meglio se è già passato da una lettura a freddo: se in `.reviews/` non
  ce n'è nessuna, dillo e proponi di farla prima (un testo che non si
  capisce produce rilievi duplicati). Il PM può chiedere di procedere
  comunque.

## Passi

> **Dry-run.** Se invocata con `dry-run` (o `dry_run: true` in
> `.governance/config.yaml`): esegui il panel normalmente (è lettura e
> analisi), mostra la sintesi e le correzioni che *proporresti*, **non**
> scrivere `.reviews/`, PRD, brief, registro delle domande o
> `review-personas.yaml`, **non** fare commit/push, chiudi con
> `🔍 DRY-RUN — nessun file scritto, nessun commit, nessun push.`

1. **Sincronizza e leggi.** `bash .claude/hooks/governance-sync.sh pull`,
   poi `bash .claude/hooks/governance-sync.sh apps` (il revisore IT legge
   il codice: su submodule vecchi giudica un sistema che non esiste più —
   le app non aggiornate vanno nel riepilogo). Leggi:
   - tutti i `prd*.md` della cartella, il brief (`README.md`), gli
     allegati, `measurement*.yaml`;
   - `idea.yaml` dell'`idea_id` (classification, ultima voce di
     `rice_history`, `delivery`, `monitoring`, `tech_reference`);
   - `.reviews/` esistenti (letture a freddo e panel precedenti: servono
     al confronto del passo 4 — un rilievo già deciso o già lasciato dal
     PM non torna come nuovo). Se un `panel-*.md` precedente non ha la
     colonna *sezione* nella tabella dei rilievi, completala prima del
     confronto (sezione "Registri dei panel senza la colonna sezione");
   - `product/reference/review-personas.yaml` se esiste;
   - `product/reference/stakeholders.yaml` (solo per scegliere ed
     eventualmente costruire una lente di stakeholder);
   - `.governance/config.yaml` `apps[]`.
   **Mai** `.governance/stakeholder-relationships.local.yaml`: il rapporto
   individuale non entra nel panel.

2. **Componi il panel** secondo la regola di selezione del prompt:
   sempre `it-reviewer` e `business-skeptic`, gli altri per segnale, più i
   personaggi d'istanza, meno i `disabled`, entro `max_personas`. Mostra
   al PM il panel con **una riga di perché** per ciascuno e cosa riceve,
   e lascialo aggiungere o togliere. Se il PM ha già indicato i
   personaggi nell'argomento (`personas=it-reviewer,finance`), usa quelli.
   Senza `apps/` pertinenti, dillo: il revisore IT lavora solo sui
   documenti e i suoi rilievi sull'How valgono meno.

3. **Prepara i pacchetti e lancia in parallelo** i personaggi (prompt,
   pacchetti isolati e tipo di agente come da
   `framework/prompts/review-panel.md`). Se i subagent non sono
   disponibili, dillo e proponi il panel umano del fallback: **mai
   saltato in silenzio**.

4. **Sintetizza**: deduplica, verifica i rilievi di fatto (nel codice, nei
   documenti), fai emergere le tensioni tra personaggi, e per ogni rilievo
   indica che forma prenderebbe se raccolto (correzione / decisione del PM
   / domanda per uno stakeholder / da validare con il `tech_reference` /
   segnale sul RICE / rischio dichiarato).
   **Confronta poi ogni rilievo con i panel precedenti** in `.reviews/`
   (tabella rilievo → sezione → raccolto sì/no). Un rilievo già
   presentato e **non raccolto** dal PM è un consiglio **lasciato**: è
   una sua scelta, non una lacuna da riproporre (playbook, "Chi propone,
   chi decide, chi scrive", "La provenienza dei campi: ciò che ha detto
   una persona vince"). Marcalo "già lasciato in iterazione N" e mostralo
   solo in forma compatta, in fondo. Torna a pieno titolo **solo se è
   cambiata la sezione** a cui si riferisce — non basta che il PRD sia
   cambiato altrove: la seconda passata arriva sempre dopo correzioni.
   Un rilievo già raccolto e risolto non si ripresenta. Presenta al PM:
   - una riga per personaggio: verdetto e motivo principale;
   - i **blocker** e le **tensioni** per primi, ciascuno con le opzioni e
     una raccomandazione;
   - poi i `major`, poi i `minor` in forma compatta;
   - in fondo, i rilievi **già lasciati** in un'iterazione precedente,
     una riga ciascuno con l'iterazione;
   - ogni riga indirizzabile (`P-01`, `P-02`…) così il PM può rispondere
     "P-03 lo mettiamo nei rischi, P-05 correggi, il resto lascia".
   Il PM non deve rispondere a tutto né motivare ciò che lascia: un
   consiglio non raccolto resta nel file del panel, per chi rivedrà il
   PRD.

5. **Applica i consigli raccolti** (solo quelli).
   - correzioni ai documenti — mostrale prima, applicale alla conferma;
     in un PRD, ciò che il panel ha fatto aggiungere va nella sezione
     *Provenienza* ("aggiunto dall'analisi: … emerso dal panel di
     revisione");
   - rischi nella sezione *Rischi e dipendenze aperte*, con il segnale
     che li farebbe riaprire;
   - domande per gli stakeholder nel registro (fase `prd_review`,
     `gap_ref: "panel {data}-iterazione-{N} · {persona}"`, `ask_to` dal
     rilievo), con la logica di `discovery-questions`;
   - segnali sul RICE: proponi di lanciare `rice-update` con l'evidenza
     del rilievo;
   - obiezioni da validare con il `tech_reference`: elencale in testa al
     file del panel come scaletta per la revisione dell'How.

6. **Seconda passata**, solo se il PM la chiede (tipicamente dopo
   correzioni importanti), con i personaggi che indica.

7. **Registra** ogni iterazione in
   `product/prds/{slug}/.reviews/panel-{YYYY-MM-DD}-iterazione-{N}.md`
   (contenuto come da prompt). Il file entra nel repository tracciato:
   le obiezioni di una lente di stakeholder si scrivono come "obiezioni
   prevedibili dalla lente di {ruolo}", sulla sostanza.

8. **Riepilogo**: panel e verdetti; consigli raccolti (e cosa è
   cambiato) e consigli lasciati; tensioni tra personaggi; domande create
   e a chi; proposte di `rice-update`; scaletta per il `tech_reference`.

9. **Sincronizza il repo**:
   `bash .claude/hooks/governance-sync.sh push "prd-review-panel: <slug> iterazione <N>" product/prds/ product/ideas/`
   (aggiungi `product/reference/review-personas.yaml` in setup).

## Registri dei panel senza la colonna sezione

I panel registrati prima che la tabella avesse la colonna *sezione*
(rilievo → sezione → gravità → raccolto → forma) non permettono il
confronto per sezione del passo 4. Si completano così, in conversazione:

1. per ogni rilievo della tabella, **deduci** la sezione del PRD a cui si
   riferisce dal testo del rilievo, dalla forma con cui è stato raccolto
   (correzione fatta, rischio dichiarato) e dal PRD com'era alla data del
   panel (`git show <commit del panel>:<prd>`). Usa i titoli delle
   sezioni del PRD (`## Why`, `## How`, …); se il rilievo riguarda tutto
   il documento, `(intero PRD)`;
2. se dal testo non si capisce, **non indovinare**: `—`. Per quel
   rilievo il confronto del passo 4 resta prudente — torna come nuovo se
   il PRD è cambiato da allora (la regola di prima);
3. **mostra al PM** la tabella con le sezioni dedotte, panel per panel,
   e scrivi solo dopo la sua conferma o correzione (sono un'inferenza:
   playbook, "La provenienza dei campi: ciò che ha detto una persona
   vince");
4. aggiungi la colonna nel file del panel, **senza cambiare nient'altro**
   (né il testo dei rilievi né il loro esito: è un registro). Nella stessa
   tabella, i rilievi lasciati restano "no": il valore "già lasciato in
   iterazione N" vale solo per i panel nuovi;
5. sincronizza:
   `bash .claude/hooks/governance-sync.sh push "prd-review-panel: colonna sezione nei panel di <slug>" product/prds/`.

Succede da solo alla prossima passata del panel su quel PRD (passo 1).
Per farlo su tutti i PRD dell'istanza in una volta: `prd-review-panel
registri` — scorre `product/prds/*/.reviews/panel-*.md`, completa quelli
senza colonna PRD per PRD con le conferme del PM, e chiude con un solo
push (`"prd-review-panel: colonna sezione nei panel registrati"`). Non
lancia nessun panel.

## Modalità `setup`: i personaggi dell'istanza

Con l'argomento `setup` (o una richiesta come "aggiungi un revisore di
compliance bancaria", "qui il personaggio esercizio non serve"):

- **aggiungere** un personaggio: chiedi personalità, focus, materiali che
  riceve e quando entra nel panel (schema
  `framework/schema/review-personas.template.yaml`); se specializza uno
  del framework, usa `extends: framework:<id>`. Un personaggio è un punto
  di vista professionale, **mai** una persona reale: per uno stakeholder
  specifico c'è la lente `stakeholder-lens:{id}`, dall'identikit;
- **disattivare** un personaggio del framework: serve un motivo del PM;
  `it-reviewer` e `business-skeptic` non si disattivano (si possono
  specializzare con `extends`);
- **cambiare** `max_personas`.
Crea il file al primo uso, mostra il diff, scrivi alla conferma, poi
push.

## Cosa NON fare

- Non cambiare lo `status` del PRD, non trattare un `go` come
  approvazione o un `no_go` come veto, non presentare un `blocker` come
  qualcosa da chiudere per forza.
- Non correggere i documenti per consigli che il PM non ha scelto; non "far tornare" il PRD con il RICE: si propone
  `rice-update`.
- Non passare ai personaggi il rapporto individuale del PM, il registro
  delle domande, i `.reviews/` o file `.local.*`; non usare tratti
  `hypothesis` per costruire una lente.
- Non registrare obiezioni attribuite a una persona reale ("Mario dirà"),
  né imitazioni del suo modo di fare.
- Non presentare come fatto un rilievo del revisore IT sul codice senza
  averlo verificato: o lo verifichi, o è "da validare con il
  `tech_reference`".
