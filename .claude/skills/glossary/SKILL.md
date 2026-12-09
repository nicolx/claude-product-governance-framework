---
name: glossary
description: Tiene sotto controllo il glossario di dominio dell'istanza (product/reference/glossary.yaml) — keyword e dizionario insieme. In modalità annota registra ogni parola chiave appena decisa con le sue tre facce (prodotto, business, tech: identificatore e bounded context nel codice) e la spiegazione del significato, alla conferma del PM; la richiamano prd-draft, idea-intake, inbox-triage, discovery-questions, log-ceremony e context-intake quando una parola viene decisa. In modalità verifica controlla che il glossario regga — voci senza definizione o senza faccia tech, parole usate nei documenti e non definite, nomi deprecati ancora in uso — e che sia allineato con la sezione Domain language dell'audit framework nelle app di apps/, preparando le righe mancanti come bozza per il team tech. In modalità mostra presenta il dizionario. Scrittura diretta, non passa da approvazione; non scrive mai in apps/.
---

# glossary

Mantiene `product/reference/glossary.yaml`: **un solo vocabolario** per
prodotto, business e tecnologia (playbook, "Il glossario: ogni parola
chiave decisa si annota" — leggi quella sezione prima di scrivere, il
playbook evolve). Ogni voce è insieme:

- una **keyword** con tre facce — come la dice il prodotto (`term`), come
  la dice il business (`business.name`, `external_name` per i clienti),
  come si chiama nel codice e in quale bounded context (`tech`);
- una voce di **dizionario** — cosa significa (`definition`), un esempio
  d'uso, cosa non confondere.

È un **dato di riferimento condiviso** come `product-lines.yaml`:
scrittura diretta, **non** passa da `product/approvals/pending/`. Si scrive
solo ciò che il PM conferma in conversazione: una parola non è "decisa"
perché compare in un documento.

## Coordinamento con l'audit framework

Le app in `apps/` possono adottare `claude-audit-framework` (si riconosce
da `apps/<slug>/.claude/CODING_STANDARDS.md`, di solito con
`apps/<slug>/.claude/framework/`). Il suo criterio 2.8 (principio 20) dice:
il codice è in inglese; i termini che tradotti perderebbero precisione
legale, regolatoria o di business restano nella lingua del dominio e si
**dichiarano** nella sezione `## Domain language` di quel file, una riga
per termine: `Term | Context | Meaning | Why it is not translated`. Un
termine è corretto solo **dentro** il suo contesto; fuori è una fuga di
confine.

Il glossario di governance e quella tabella non sono due dizionari: la
tabella è il **sottoinsieme tech** del glossario, le voci con
`tech.domain_language: true`. Regole di coordinamento:

- **Il test dell'audit, applicato alla faccia tech:** *in questo contesto,
  la parola inglese nomina la stessa cosa?* Sì → `identifier` inglese,
  `domain_language: false`, nessuna riga da dichiarare. Nomina qualcosa di
  più ampio, più stretto o diverso → `domain_language: true` e
  `reason_not_translated` obbligatoria. La decisione la prende il PM con
  il `tech_reference` (o il team tech), mai la skill da sola: proponila.
- **Il glossario di governance può essere ampio, la Domain language no.**
  Una voce di business (es. "Product Line") vive benissimo nel glossario
  con un identificatore inglese. Non proporre mai una riga di Domain
  language per una parola che in inglese si traduce senza perdite: l'audit
  la conta come amnistia, non come dichiarazione.
- **Stesso spelling, stesso contesto.** Se la voce dichiara
  `FatturaElettronica` nel contesto `billing`, la riga dell'app deve dire
  lo stesso. Uno spelling diverso o un contesto diverso è `divergent`.
- **Non si scrive mai in `apps/`.** La riga mancante o divergente si
  prepara come bozza (`proposed_row`, già nel formato della tabella) da
  girare al `tech_reference` dell'idea o al presidio dell'app in
  `team.yaml`; la aggiunge il team tech nel repo dell'app, con una sua PR
  (l'audit la vuole "una decisione deliberata").
- **Una riga nell'app che il glossario non ha** è una parola decisa dal
  team tech senza passare dal vocabolario condiviso: proponila come voce
  nuova (il significato si prende dalla colonna `Meaning`), chiedendo al
  PM la faccia di prodotto e di business.

## Prerequisiti

`.governance/config.yaml` deve esistere (istanza inizializzata); altrimenti
segnalalo e fermati. Se `product/reference/glossary.yaml` non esiste,
crealo in memoria da `framework/schema/glossary.template.yaml` (scaffold
lazy).

## Modalità

| Modalità | Quando | Scrive |
|---|---|---|
| `annota` (default se c'è una parola da registrare) | una parola chiave è stata decisa — a mano, o richiamata da un'altra skill | `glossary.yaml` |
| `verifica` | periodicamente, prima di un PRD verso tech, dopo un rilascio, o su richiesta | `glossary.yaml` (solo `tech.alignment`, `last_checked_at`) |
| `mostra` | "cosa vuol dire X?", "fammi vedere il glossario" | niente |

> **Dry-run.** Se la skill è invocata in simulazione (argomento
> `dry-run`, o `dry_run: true` in `.governance/config.yaml`), applica il
> contratto della sezione "Modalità dry-run (simulazione)" del playbook:
> leggi e analizza normalmente, mostra le voci che avresti scritto,
> **non** scrivere il file, **non** invocare `governance-sync.sh push`, e
> chiudi con `🔍 DRY-RUN — nessun file scritto, nessun commit, nessun
> push.` Se ti ha richiamato un'altra skill in dry-run, vale il suo.

### `annota`

Richiamata da un'altra skill, ricevi la parola, dove è stata decisa e il
contesto della conversazione: **non** rifare l'intervista da capo, chiedi
solo i campi che mancano, e lascia alla skill chiamante il commit (scrivi
il file, non invocare `push`: lo fa lei includendo
`product/reference/glossary.yaml`).

1. **Sincronizza** (solo se invocata direttamente): `bash
   .claude/hooks/governance-sync.sh pull`. Leggi `glossary.yaml`,
   `.governance/config.yaml` (`apps[]`) e, se la parola tocca un'idea o un
   PRD, il suo `tech_reference`.

2. **È davvero una parola chiave?** Va nel glossario una parola che un
   lettore esterno (nuovo assunto, design, sviluppatore, stakeholder di
   un'altra funzione) potrebbe non conoscere o fraintendere, o su cui
   l'azienda ha **deciso** un nome: nomi di entità e processi del dominio,
   ruoli utente, sigle, nomi di prodotto/feature, unità di misura di
   business. Non ci va il vocabolario generico. Nel dubbio chiedi.

3. **Cerca duplicati e collisioni** in `terms` — su `term`, `aliases`,
   `business.name`, `external_name`, `tech.identifier`:
   - stessa parola, stesso significato → aggiorna la voce esistente,
     non crearne un'altra;
   - stessa parola, significato diverso → collisione: non scrivere,
     mostrala al PM (una delle due va rinominata, o si distinguono con
     `tech.context` se sono due bounded context davvero diversi);
   - parola nuova che sostituisce una esistente → la vecchia passa a
     `status: deprecated`, `replaced_by: <nuova>`, e si tiene in `aliases`
     della nuova. Mai cancellare.

4. **Componi la voce** con il PM — proponi, lui conferma o corregge:
   - **dizionario**: `definition` (1-3 righe, per un nuovo assunto; niente
     definizioni circolari che usano la parola stessa), `example`,
     `not_to_confuse_with` con la differenza;
   - **prodotto**: `term`, come compare nei documenti;
   - **business**: `business.name` se gli stakeholder la chiamano
     diversamente, `external_name` se i clienti la vedono con un altro
     nome; altrimenti `null`;
   - **tech**: `identifier` e `context`, applicando il test dell'audit
     (sezione sopra) — proponi tu l'identificatore inglese o il termine
     di dominio con la ragione, ma chi decide è il PM con il
     `tech_reference`; se non sono disponibili ora, lascia `tech` vuoto
     e dillo (la voce resta valida, `verifica` la segnalerà). `apps`:
     gli slug in cui il concetto vive, validati contro `apps[].slug`;
   - **provenienza**: `decided_by` (chi l'ha decisa, mai presunto),
     `source` (path della cerimonia, del PRD, della guida di discovery,
     del file di `context/`), `added_at`/`updated_at`.
   Più parole decise nella stessa occasione: una conferma unica sul
   blocco, non una per voce.

5. **Se `tech.domain_language: true`** e una delle `apps` adotta l'audit
   framework, prepara già la riga per la sua Domain language e mettila in
   `tech.alignment` con `status: missing` e `proposed_row` (o `aligned` se
   la riga c'è già, uguale). Ricorda al PM a chi girarla.

6. **Scrivi** `product/reference/glossary.yaml`: `terms` in ordine
   alfabetico di `term` (stabilità dei diff). Se invocata direttamente,
   `bash .claude/hooks/governance-sync.sh push "glossary: <termini>"
   product/reference/glossary.yaml`.

7. **Ricorda le copie leggibili.** Se la parola compare in un brief
   (`product/prds/*/README.md`, sezione "Parole che usiamo") o se ne
   sostituisce una, elenca i brief da allineare: li aggiorna `prd-draft`
   (o la skill chiamante, se è `prd-draft`), un PRD `approved` solo su
   richiesta esplicita.

### `verifica`

1. **Sincronizza** il repo e il codice: `bash
   .claude/hooks/governance-sync.sh pull`, poi `bash
   .claude/hooks/governance-sync.sh apps`. Leggi `glossary.yaml`,
   `config.yaml`, `team.yaml` (presidio delle app), i brief e i PRD in
   `product/prds/`.

2. **Il dizionario regge?**
   - voci senza `definition`, o con una definizione circolare;
   - voci senza faccia tech (`tech.identifier` vuoto) su concetti che
     vivono nel codice;
   - `domain_language: true` senza `reason_not_translated`;
   - collisioni (stessa parola, voci diverse) e `replaced_by` che puntano a
     voci inesistenti.

3. **I documenti usano il vocabolario?**
   - parole delle sezioni "Parole che usiamo" dei brief assenti dal
     glossario, o con una definizione diversa;
   - nomi `deprecated` (o loro `aliases`) ancora usati in brief/PRD non
     `approved`.

4. **Allineamento con l'audit framework**, per ogni app di `apps/`:
   - nessun `.claude/CODING_STANDARDS.md` → `no_audit_framework` per le
     voci che la toccano; nessun altro controllo su quell'app;
   - leggi la tabella sotto `## Domain language` (se la sezione non c'è,
     l'app si dichiara uniformemente in inglese);
   - per ogni voce con `domain_language: true` che la tocca: riga uguale
     (term e context) → `aligned`; assente → `missing` con
     `proposed_row`; spelling o contesto diversi → `divergent` con la
     riga trovata in `found` e quella attesa in `proposed_row`;
   - voce con `domain_language: false` → `not_required`; se però l'app la
     dichiara comunque nella sua tabella, è `divergent` (o il glossario è
     indietro, o l'app tiene un'eccezione che non serve): chi ha ragione
     lo decidono PM e team tech;
   - righe della tabella dell'app senza voce nel glossario → proposte di
     voce nuova (modalità `annota`, su conferma).
   Registra `checked_at` e il `commit` letto (lo stampa
   `governance-sync.sh apps`).

5. **Riepilogo al PM** in tre blocchi: dizionario da completare, documenti
   da allineare, righe di Domain language da girare al team tech (già
   pronte da incollare, raggruppate per app, con il destinatario dal
   `tech_reference`/`team.yaml`). Su conferma, applica le correzioni al
   glossario (modalità `annota`).

6. **Scrivi** `tech.alignment` e `last_checked_at` (fatto osservato,
   scrittura diretta), poi `bash .claude/hooks/governance-sync.sh push
   "glossary: verifica" product/reference/glossary.yaml`.

### `mostra`

Sola lettura. Senza argomento: il dizionario in ordine alfabetico — parola,
significato, e una riga con le tre facce (prodotto · business · codice e
contesto) solo dove differiscono. Con una parola: cercala anche fra
`aliases`, `business.name`, `external_name`, `tech.identifier`, e se è
deprecata dillo e mostra quella che la sostituisce.

## Cosa NON fare

- Non scrivere mai in `apps/`: le righe di Domain language si propongono
  come bozza e le aggiunge il team tech.
- Non registrare una parola come decisa senza la conferma del PM, né
  attribuirle un `decided_by` presunto.
- Non proporre righe di Domain language per parole che in inglese si
  traducono senza perdite.
- Non cancellare una voce: si depreca con `replaced_by`.
- Non "armonizzare" due nomi che appartengono a due bounded context
  diversi: è il contesto che li distingue (audit framework 2.8).
- Non far passare il glossario da `pending/`: non è una decisione di
  priorità.
