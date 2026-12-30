# BTWN · Bussola – regole del progetto

Gestionale interno di BTWN – Between Contract & Design. Questo file lo legge Claude
all'inizio di ogni sessione: contiene le regole decise con il titolare, così non
dipendono dalla memoria di una singola chat. **Aggiornalo ogni volta che il titolare
dà una regola nuova.**

Si parla in italiano. Il titolare scrive spesso a voce (dettatura): interpreta il senso,
non le parole esatte.

## Struttura del repository

- Repository GitHub **shahin-droid/btwn-gestionale** (rinominato dal titolare il 04/12/2026, prima `rondoni18`: il vecchio indirizzo rimanda al nuovo).

- `gestionale/index.html` – tutta l'app (single page, un solo file: HTML, CSS, JS).
- `gestionale/SGANCIO-DA-CLAUDE.md` – cosa fare quando l'app esce da Claude e va su un sito nostro.
- `gestionale/mappa.html`, `gestionale/mappa-b2c.html` – mappe dei flussi.
- `gestionale/flusso-privato-v2.html` – schema del flusso privato v2 (tronco + binari).
- `gestionale/lib/` – pdf.js. `img/` – immagini.

## ⚠️ Riservatezza

- **Il repository è pubblico.** Mai committare dati veri: clienti, indirizzi, importi di
  commesse reali, mail, telefoni. Nel codice solo dati di esempio inventati.
- Mai mettere email o dati personali del titolare in richieste a servizi esterni.
- Niente identificativi del modello AI nei commit.

## Come si lavora (ciclo di ogni modifica)

Il titolare commenta direttamente sulla pagina (commenti sull'artifact) o scrive in chat.
Per ogni richiesta:

1. Leggi il codice interessato, modifica `gestionale/index.html`
   (per modifiche lunghe: script Python con `replace` controllati, `assert count==1`).
2. **Prova sempre con Playwright** (Chromium preinstallato) prima di pubblicare.
   Dentro Claude `confirm()` e `alert()` non funzionano: nei test forza
   `window.confirm=()=>true` per simulare l'ambiente reale.
3. Commit (con le righe di attribuzione) e push **direttamente su `main`** (deciso dal titolare il 24/11/2026).
4. Pubblica **solo la versione ufficiale** (archivio condiviso con il team, capability `db`). Dal 02/12/2026 il titolare
   non usa più la versione **prova**: non si ripubblica. Le prove si fanno in locale con Playwright prima di pubblicare.
5. Rispondi **nel thread del commento** (non in chat); in chat una riga sola.
6. Niente pull request se non richieste.

## Regole decise dal titolare (rispettale sempre)

### Interfaccia
- **Si carica e il sistema legge** (titolare 14/12/2026, regola generale): dove entra un documento (fatture, contratti, preventivi, estratti conto…)
  ci deve sempre essere il caricamento del file (PDF, XML, Excel, foto) con lettura automatica dei dati, da controllare prima di salvare; mai solo
  campi da scrivere a mano. Per le fatture c'è `leggiUnaFattura` (XML/p7m → PDF noti → parole chiave → Claude con `sample`).
- **Fornitori di montaggio e trasporti in Clienti** (titolare 18/12/2026): tipo "Montaggio e trasporti" in `TIPI_CLIENTE`. Nella scheda di una società (non privato) "Dati della società da un documento": si carica un preventivo, una fattura o una visura (PDF, XML/p7m, foto) e `datiSocietaDaFile` compila i campi vuoti (in giallo): XML → cedente/cessionario che non è BTWN; altrimenti Claude (`sample`); senza Claude parole chiave (P.IVA, mail, PEC, telefoni, ragione sociale SRL/SPA, indirizzo). Il file resta nella scheda (`docAzienda`).
  **Società di montaggio nel preventivo** (titolare 21/12/2026): in "+ Montaggio" il menu "Società di montaggio" e il menu del brand sulle righe dei servizi (montaggio, trasporto) prendono le schede di Clienti con tipo "Montaggio e trasporti" (`montOpts`), non i brand.
  **Magazzino del fornitore di montaggio** (titolare 18/12/2026): nella scheda "Montaggio e trasporti" la sezione Magazzino (`magVia`, `magCap`, `magCitta`, `magRef`, `magTel`, `magMail`, `magOrari`, `magNote`), diversa dalla sede legale. Negli ordini "Consegna al magazzino" (`o.magId`, ricordato sulla commessa `c.magId`; se ce n'è uno solo si propone da solo, `magDi`); nella mail d'ordine (`formInviaOrdine`) il blocco "Consegna presso il magazzino …" con indirizzo, referente, telefono e orari (`magTesto`), che cambia scegliendo un altro magazzino.
- **Nomi dei clienti sempre in MAIUSCOLO.**
- **Maiuscole sistemate da sole** (titolare 16/12/2026, `capIndirizzo`, `capNota`, ascoltatore `change` in cattura): uscendo da un campo, gli indirizzi
  (via, città, luogo, immobile…) diventano "Via Guerzoni 33, Milano" (di/del/della… minuscoli, sigle provincia e numeri romani maiuscoli), i nomi dei
  clienti MAIUSCOLO, le note con la maiuscola a inizio frase (il resto non si tocca).
- **Commesse dei clienti di cantiere** (titolare 04/12/2026): nome = sigla del cantiere + unità + cliente, es. "TGO 10.05.25 · ROSSI MARIO",
  "OIKOS B32 · ROSSI" (`nomeCantNuovo`, le commesse vecchie si rinominano da sole all'apertura; anche `aqCrea` e "+ Cliente segnalato").
  Cambiando cantiere o unità da "Configura" (titolare 21/12/2026, `spostaUnitaCant`) l'unità passa al cantiere nuovo e lascia il vecchio se nessun'altra commessa la usa; la nuova commessa ha sempre la data di creazione (`creata`).
  Nella finestra "Nuova commessa" (titolare 21/12/2026) ci sono anche **telefono ed email** del cliente (`nuovoTel`, `nuovoEmail`): il cliente nuovo nasce in rubrica con i contatti; se si sceglie un cliente già in rubrica completano la sua scheda solo dove mancano.
  **Cliente società** (es. una SRL che firma per l'acquirente, titolare 21/12/2026): nei nomi dei file il cognome si prende dal nome della commessa (`prefissoDoc`: SIGLA_UNITÀ_ROSSI_TIPO, non …_SRL_…).
- **Caselle dei numeri senza frecce** (titolare 18/12/2026): niente frecce su/giù, la rotella e i tasti freccia non cambiano la cifra; la cifra si scrive a mano e deve leggersi tutta (listino della riga 92px, "al cliente" 86px).
- Le opzioni escluse o non pertinenti sono **in grigio o nascoste**, mai cliccabili a vuoto.
- Dopo un'azione **resta sulla stessa pagina e nello stesso punto** (`render.keepScroll=true`): dopo il salvataggio di
  una finestra `openForm` lo fa da solo se la pagina non cambia, e `render` ripristina anche lo scorrimento dei binari.
- Testi semplici, da ufficio, non tecnici. Ogni finestra spiega cosa succede dopo.
- Dentro Claude: **niente `alert`/`confirm`/`prompt`** per decisioni importanti
  (sono disattivati e rispondono sempre "sì"). Usa `openForm(...)` con messaggi nella pagina.
  Download di `.eml`/`.ics` e `fetch` di `data:` URL sono bloccati: usa le alternative già presenti
  (`mailOutlook`, conversione base64 manuale, `scaricaStampa`/`dlPronto`).
  Anche le chiamate a siti esterni sono bloccate (es. ricerca indirizzi OpenStreetMap in `wireIndirizzo`):
  dentro Claude l'indirizzo si scrive a mano e resta il link "Vedi su Google Maps" (Street View da lì).
- **Documenti da stampare dentro la pagina** (titolare 21/12/2026, `apriInPagina`): se il browser blocca la finestra nuova (offerta, proposta, verbale, condizioni generali, pagina cliente) il documento si apre in un riquadro sopra la pagina con "Stampa / salva PDF", "Scarica" e "Chiudi", invece del messaggio "Consenti i pop-up". Aprire l'anteprima dell'offerta non la segna più come Inviato (il `confirm` dentro Claude rispondeva sempre sì).
- **ESC disattivato** (26/11/2026): non chiude le finestre né fa uscire dalla pagina (si perdeva il lavoro); chiude solo
  menu e ingrandimenti. Le finestre si chiudono con Annulla o Salva.
- **Finestre allargabili** (titolare 03/12/2026): ogni finestra `openForm` ha "⤢ Allarga / Riduci" in alto (classe `dlg-big`, quasi tutto
  lo schermo); la scelta resta per le finestre successive (`ui.dlgBig`).
- L'intestazione della commessa resta visibile scorrendo (sticky, senza sfarfallio).
- Il pulsante "Passa a: <fase dopo>" compare solo quando i passaggi obbligatori della fase attuale sono tutti fatti (titolare 16/12/2026). Dentro la commessa la barra in alto non c'è (solo da telefono, per il menu); lo stato del salvataggio sta in basso nel menu a sinistra (`side-save`). Barra in alto (titolare 16/12/2026): dentro una commessa (anche preventivo, post rilievo, verbale) niente "Nuovo contatto" e "Nuova commessa";
  niente "BTWN /" nel percorso; dentro la commessa il percorso sta sulla stessa riga del nome, più piccolo, nell'intestazione (`comm-path`: Commesse / CANTIERE / nome, cliccabili: il cantiere torna alla scheda con unità e clienti; nome una volta sola, titolare 16/12/2026) e lo stato del salvataggio. Barra bassa (46px) e meno spazio sopra l'intestazione della commessa (titolare 16/12/2026). "Fissa l'appuntamento" (`formFissaApp` → `formAppuntamento`, titolare 16/12/2026 e 17/12/2026): nella griglia "Scelgo io data e ora" (tocchi un orario = data, inizio e fine) oppure "Propongo 2-3 date al cliente" (diventano proposte per mail, `appPropostaMail`); "Dove" = indirizzo della commessa (`c.immobile`, altrimenti "Cantiere / indirizzo" `c.cantiere`; senza il comune `c.luogo`, che è quello del cliente), mai la residenza del cliente; se manca è vuoto e quello scritto si salva in `c.immobile`. Due spunte: "Mettilo nel mio calendario Outlook" e "Manda l'invito al cliente"; per il rilievo di un cliente in cantiere (`noInv`) l'invito è spento di base, perché il permesso di andare si chiede al cantiere.
  Intestazione della commessa: solo nome + stato (etichetta piccola), pulsanti, barra delle fasi e schede; **chi segue (capo commessa, binari, `chiSegueBox`), consegna entro e unità stanno nella Panoramica della commessa** (titolare 16/12/2026: la Panoramica inquadra la situazione e l'organizzazione iniziale; Workflow, Preventivi, Ordini devono essere snelli); tolta la riga "Assegnate a parte" (chi segue una fase si vede e si cambia sulla fase nel Workflow); codice solo B2B. Nel preventivo, nel cruscotto post-rilievo e nel verbale niente riga "commessa · cliente" sopra il titolo (titolare 16/12/2026): il nome c'è già nel percorso in alto (il pulsante "← commessa" è tolto: si torna indietro dal percorso). Sotto il titolo del preventivo solo data e validità (niente nome del piano di pagamento). Le card dei totali del preventivo sono piccole (`cards-sm`). Cella del listino della riga: solo le caselle listino e "al cliente" e l'icona ↺ dello storico, niente scritte sotto (titolare 18/12/2026); differenza dal rilievo, "vede −x%" e versioni passando col mouse. Le card dei totali sono una **riga sottile** (`cards-strip`: solo nome corto `lb-s` e cifra, piccola e sempre su una riga sola; si clicca solo sulle card, non sullo spazio vuoto: titolare 17/12/2026); cliccandola si apre a destra il pannello "Dettagli dell'offerta" (`A.prevDett`, `#drawer`) con le card complete. Nella card "Offerta cliente" del pannello c'è l'elenco per punti di cosa è incluso e cosa no (`offertaPunti`, titolare 17/12/2026): prodotti, sconto al cliente sui prodotti (% e € sul listino), servizi (montaggio "da compilare" se a 0), credito Home Book, ✗ costi interni e trasporto/montaggio non inclusi. Nelle righe del preventivo la descrizione sta su una riga sola e stretta (`desc-1`, 130px); cliccando si apre e si legge tutta. Righe del preventivo compatte (titolare 16/12/2026: celle e caselle più basse, listino e "al cliente" sulla stessa riga, "vede −x%" corto sotto l'offerta); titolare 18/12/2026: righe un po' staccate tra loro, 8px sopra e sotto con una linea sottile tra una riga e l'altra; più spazio sotto la riga dei totali e "Aggiungi riga" con gli altri pulsanti sta in cima al riquadro delle righe, `prev-tb-in`). Se lo sconto d'acquisto della riga è diverso da quello della scheda del brand compare in arancione "scheda Brand: x%" (riscegliendo il brand si applica). Pagina del preventivo compatta (titolare 16/12/2026): titolo e pulsanti piccoli, meno spazio in cima a tutte le pagine (`.main` 16px). Pulsanti dell'offerta (Impostazioni, Offerta cliente, Totali, Pagina cliente, Invia) sulla riga dei collegamenti Workflow · Preventivi · …; sulla riga del titolo (titolare 17/12/2026) nome dell'offerta piccolo, "rev. N" grande in arancione, "Nuova revisione", "Elimina rev. N" e la barra dello stato corta (accettando si segna da sola la data, `accettatoIl`). Percorso del preventivo: Commesse / COMMESSA / Preventivi / Offerta rev. N (anche il cruscotto post-rilievo).
- Nelle tabelle lunghe l'**intestazione delle colonne resta fissa** scorrendo (classe `dp-scroll`: tabella che scorre
  dentro il riquadro, th sticky). Usata nel Design Pack (Prodotti, Abaco, elenco unità, scheda appartamento);
  anche la barra delle sezioni del Design Pack (`dp-nav`) resta fissa sotto l'intestazione della commessa.
- Le fasi completate si chiudono (`details.fase-chiusa`); anche le **fasi non ancora iniziate** (dopo quella attuale, nessun passaggio spuntato) sono chiuse con "non ancora" e si aprono con un clic (`fase-futura`, titolare 16/12/2026); i binari arredi/varianti scorrono separati.
- **Passaggi fatti** (titolare 16/12/2026): testo grigio chiaro, senza riga sopra (niente barrato), spunta verde (`.check-row.done`); i passaggi da fare hanno la casella col bordo rosso. Cerchio del numero della fase: verde = fatta, **arancione = avviata** (almeno un passaggio spuntato, anche se la fase è superata con passaggi mancanti: titolare 17/12/2026), rosso = superata senza nessun passaggio fatto, bianco = non iniziata.

- **Appuntamenti dal gestionale come in Outlook** (titolare 17/12/2026, `formAppuntamento`, usata da Agenda `formEvento`, commessa e passaggi `formFissaApp`):
  titolo, commessa, tipo, data, inizio e **fine**, tutto il giorno, dove, **riunione Teams**, **invitati** (colleghi della Squadra con la loro mail `u.email`
  in `formUser`; il cliente; altre mail), descrizione, si ripete (settimana, 2 settimane, mese × N volte), mostra come, privato. **Griglia della
  disponibilità** (10 giorni lavorativi, ‹ ›): i tuoi impegni (Outlook `outlook_calendar_search` + agenda) e quelli dei colleghi spuntati (Outlook con
  `outlook_find_available_time` per collega e giorno, `liberiCollega`, + i loro appuntamenti del gestionale `e.partecipanti`); "?" = calendario non leggibile.
  Salvando: Agenda del gestionale (`e.fine`, `e.partecipanti`, `e.altri`, `e.online`) e, con la spunta, Outlook con gli inviti (`outlook_create_event`; se esiste
  già `outlook_update_event`; eliminando `outlook_delete_event` con l'annullamento agli invitati). In Agenda: fine, "con …", "in Outlook", "Entra in Teams".

### Workflow
- **Vista nuova della commessa** (semplificazione tappa 1, titolare 11/12/2026): nella scheda Workflow interruttore **Vista nuova / Vista classica**
  (`vistaNuova`, `uiSet({vista})`, per persona; di base nuova; si torna indietro quando si vuole). Vista nuova (`vnView`): (riga **Regole del gioco** `vnRegole` tolta dalla commessa il 16/12/2026: le regole stanno in Configura), quattro **spie** (`vnSpie`: soldi, documenti non caricati, chi segue, scadenza/prossima data), scheda **Adesso**
  (`vnAttivita`: le attività della commessa che non sono attese, max 3, ognuna con spunta, un'azione, Rimanda, "Altro…" = apre il percorso sul
  passaggio `vnVai`), **In attesa di altri** (`VN_ATTESA`: firme del cliente, squadra, brand, merce, conferme), **Percorso** in 5 macro-fasi (`VN_MACRO`)
  + binario varianti, chiuso; "Vedi tutto il percorso" (`ui.vnPerc`) apre il workflow di sempre. In vista nuova barra delle fasi e "Assegnate a parte"
  in alto sono nascoste (`vn-hide`). Nessun dato cambia: è solo un altro modo di mostrare la commessa.
- **Lavori affiancati** (titolare 14/12/2026, commesse private): nella vista nuova al posto delle 5 macro-fasi c'è **Partenza comune**
  (`LV_START`: Contatto · Contratti dei servizi · Brief e documenti) e un riquadro per **lavoro** (`vnLavori`): Varianti (binario, passaggio attuale),
  Home Book (contratto, fee, presentazione), **Arredi** nelle fasi `LV_ARR` (Progetto e preventivo · Presentazione · offerta di massima · Offerta di massima firmata 💶 acconto 20%, con il preventivo di montaggio ·
  Impianti per l'arredo · Rilievo e offerta definitiva · Ordine merce 💶 40% · Saldo e consegna 💶 saldo prima dell'uscita · Chiusura), ognuno con chi
  lo segue (`lvChi`, se manca il responsabile del binario quelli della commessa) e le sue rate (`lvRate`). Solo vista: le fasi di `WF_PRIVATO` restano. Ogni riga dei lavori si apre con un clic e mostra i suoi passaggi (`lvPassi`, ✓ e data; titolare 16/12/2026).
  TGO senza arredo: "Arredi non attivo, si può proporre più avanti". B2B: restano le 5 macro-fasi.
  **Lavoro Varianti** (titolare 14/12/2026): in cima il modo, "Scelte dal cliente" (privati, OIKOS, Blossom) o "Per incarico della proprietà"
  (TGO: accordo quadro, fee acquirente e proprietà, perimetro); fasi `LV_VAR` (Brief · Progetto e costi 💶 serve la fee incassata · Firma del cliente ·
  Esecutivi all'impresa · Cantiere e verifica) e per l'AQ `LV_VAR_AQ` (Step 1 varianti 💶 dopo la fee · Step 2 finiture · Cantiere e verifica).
  **Percorso varianti TGO** (titolare 14/12/2026): contatto → fissa l'incontro → contratto per mail firmato prima → incontro: capitolato presentato e
  osservazioni raccolte (`aq_inc1`) → se fa varianti fattura e incasso della fee → **progetta varianti e preventivo** (`aq_prog`; D.L. per fattibilità
  e prezzi `aq_dl` facoltativo) → **fissa call o showroom** (`aq_pres_app`) → **presentazione** (`aq_pres`, pulsante "Presentato" `A.aqPres`: tutto ok /
  chiede modifiche = si riapre la progettazione, `c.aqRev` rev. 2, 3…, poi "Rimanda progetto e preventivo") → **firmati** (`aq_schede1`) → **materiale
  inviato al cantiere** (`aq_invio`) → finiture, cantiere e verbale. Gruppi nel lavoro Varianti: Progetto varianti 💶 · Presentazione e firma · Invio al
  cantiere · Step 2 finiture · Cantiere e verifica. Migrazione una tantum `c.aqVar2` (chi aveva già le schede firmate ha i passaggi nuovi fatti).
  Confermato dal titolare (14/12/2026): il passaggio D.L. resta (si aspettano ancora risposte dalla D.L.); dopo la firma restano finiture (step 2),
  controllo in cantiere e verbale, perché la proprietà paga lo 0,2% proprio per verificare che il cantiere lavori sui disegni che mandiamo.
  **Perimetro dell'accordo quadro** (`k.aq.perimetro`, in `formAQ` "Fin dove seguiamo i clienti"): 'lavori' (di base, fino al verbale come TGO) o
  'esecutivi' (fino agli esecutivi di cantiere: `varWF` toglie i passaggi di cantiere `AQ_CANTIERE`, anche dalle attività). Commesse AQ senza
  responsabile delle varianti: `respVarB` = chi segue la commessa (migrazione all'apertura).
  Con le varianti gli **impianti** stanno nel lavoro Varianti e li segue chi fa le varianti (confermato dal titolare 14/12/2026); senza varianti stanno negli Arredi.
- **Lista unica del percorso** (titolare 16/12/2026, privato con varianti e arredo, non AQ; `workflowView`, `LU`): niente binari affiancati.
  Le fasi in ordine di tempo, con i passaggi delle varianti al loro posto: "Varianti · brief" dopo il brief, **"Impianti e varianti"** (impianti,
  preventivo dell'impresa, presentazione, firma, invio al cantiere: con l'accordo varianti li gestiamo noi) dopo l'offerta di massima firmata e
  **"Verifica impianti in cantiere"** dopo il rilievo (si fa con il rilievo: se ci sono difformità il progetto arredi si aggiorna solo quando il cantiere
  conferma che le sistema). Uniche due parti che vanno avanti insieme: progetto/offerta arredi e impianti. Su ogni passaggio chi lo fa (`chiStep`:
  `respStep`, altrimenti chi segue la fase o il binario) e in cima "Tutti / Solo i miei" (`ui.wfMiei`). I binari restano come regola di assegnazione.
  Le conferme "Con il cliente" vuote sono una riga sola. Prova approvata: artifact "Lista unica commessa".
- **Fasi arredo B2C nel percorso vero** (titolare 14/12/2026, solo nomi: gli id restano): Presentazione · offerta di massima → **Offerta di massima
  firmata** (`firma`, `acconto`; titolare 16/12/2026: nei nomi delle fasi niente pagamenti, stanno in Pagamenti) → **Impianti per l'arredo** (dopo l'acconto, prima del rilievo; campo "servono all'impresa entro"
  sulla riga `impianti` = `c.impEntro`: i promemoria scadono 4/2/0 gg prima per `imp_fatto`/`imp_prog`/`impianti`, `IMP_GG`, in `mk`) → Rilievo →
  **Offerta definitiva (post rilievo)** → Ordine (rata 60% del definitivo − acconto) → Merce in magazzino (saldo prima dell'uscita) → Consegna.
  **Montaggio** (titolare 14/12/2026): il preventivo della squadra si chiede col progetto completo, quando il cliente dice sì all'offerta di massima
  (`log_prev`, `log_off`), ma **al cliente il costo del montaggio si dice solo con l'arredo definitivo**; dopo il rilievo, se gli arredi cambiano, si
  rivede e si decide se scontarlo (`ril_mont`, facoltativo, anche nel cruscotto post-rilievo).
- **Home Book scontato se il cliente compra l'arredo** (titolare 14/12/2026: di solito sì, non sempre): è il "ritorno" Home Book già presente
  (Configura → Condizioni: `hbRitorno` % o `hbRitornoFisso`, soglia `hbSoglia`; scalato nell'offerta arredi come credito). Si vede nella scheda
  Home Book dei lavori (`hbScontoRiga`: importo, soglia, se è già nell'offerta); se non si fa, si mette 0.
  **Il credito entra sempre e solo nell'offerta post rilievo** (titolare 17/12/2026, `hbCreditoMetti` in `creaPostRil`, `p.hbAuto`): lì si scrive da solo dalla
  regola della commessa (una volta: se lo azzeri a mano resta 0). Preventivi nuovi e revisioni prima del rilievo hanno credito 0; nelle card dell'offerta
  (solo amministratore) "Dopo il credito Home Book" mostra il margine che resterà (`hbCreditoRegola`). Una revisione normale non diventa più post rilievo
  da sola (`collegaRevRilievo` non converte più).
- **Pagina "Oggi"** (titolare 14/12/2026, in cima alla Panoramica, `oggiPanel`): In ritardo · Da fare entro oggi · Appuntamenti di oggi (anche Outlook) ·
  In attesa di altri, e il **memo veloce** (`memoVeloce`: scrivi e Invio = to-do tuo di oggi).
- **Cruscotto** (titolare 16/12/2026: la voce del menu a sinistra si chiama Cruscotto, non più Panoramica, perché "Panoramica" è la scheda dentro la commessa; nel codice resta `dashboard`).
- **Panoramica** (= Cruscotto, titolare 15/12/2026): Oggi · **Da fare** · Prossimi 14 giorni (appuntamenti del gestionale + Outlook); "Commesse attive" e
  "Pipeline" solo all'amministratore. **"Da guardare" tolto** ("o devo fare qualcosa o non ha senso"): i controlli automatici di `alerts()` che chiedono
  un'azione diventano attività (`avvisiAttivita`, dentro `mieAttivita`) con chi la fa (soldi, brand, fornitori = amministratore; il resto chi segue la
  commessa) e una scadenza (`entro` sull'avviso, altrimenti oggi o ieri se grave); quelli solo informativi (`avvInfo`: documenti mancanti, segnalazioni
  in attesa, merce a magazzino) restano nella commessa. **To-do e attività in una lista sola** (`daFarePanel`, id `attPanel`): passaggi delle commesse,
  controlli e to-do a mano (con la casella), "Più avanti", to-do dati ai colleghi a tendina. Conteggio "in ritardo" uguale ovunque (`nRitardo`).
- **Da fare / In attesa di altri** (titolare 16/12/2026): Da fare = quello che devi fare tu; **In attesa di altri** = quello che aspetti
  (`isAtt`: `VN_ATTESA` + `aq_dl`, conferme, merce in arrivo, correzioni dello studio di architettura `ar_attesa`), lista che si apre cliccando il
  riquadro in Oggi (`ui.oggiAtt`, `attesaLista`: cosa, da chi `attChi`, da quanti giorni, quando sollecitare). Un'attesa che tarda (`attScaduta`)
  passa in Da fare su una riga sua con l'etichetta "sollecita: <chi>" e conta tra le cose in ritardo; la merce passa in Da fare il giorno dell'arrivo.
- **Niente "Checklist committente"** (titolare 22/12/2026): tolta dalla scheda Documenti delle commesse B2B, con il conteggio sulla scheda (ora "Documenti (N file)") e l'avviso "documenti n/N".
- **Documenti mancanti fin qui** (titolare 16/12/2026, al posto della lista di controllo fissa): passaggi già fatti che chiedevano un documento
  non caricato (`docMancanti`, stessa regola della spia Documenti della vista nuova). Etichetta rossa "Mancano N documenti" negli elenchi delle
  commesse accanto a "Manca un pagamento" (`docBadge`, solo Attiva/Chiusa) e riquadro in cima alla scheda Documenti (`docMancantiBox`).
  **Contano solo 7 documenti** (titolare 16/12/2026, `DOC_OBBL`): CONTRATTO HOME BOOK FIRMATO (`hb_firma`), CONTRATTO VARIANTI FIRMATO
  (`var_accordo`), PREVENTIVO DI MASSIMA FIRMATO (`firma`), PREVENTIVO DEFINITIVO FIRMATO post rilievo (`ril_rifirma`), PLANIMETRIA DWG (`dwg`),
  PREVENTIVO IMPRESA (`var_prev`), SCHEMA IMPIANTI STATO PROGETTO (`imp_prog`). **Niente più "contratto incarico"** come tipo (anche con l'incarico
  unico si caricano contratto Home Book e contratto varianti; i file vecchi CONTRATTO INCARICO / ACCORDO … restano validi, `DOC_VALE`, `docTipiOk`).
  Ogni voce del riquadro ha **Carica** (`stepDoc`), **Collega** un file già caricato (`formDocCollega`: `f.step`, cambia il tipo) e **Non serve**
  (`formDocNoServe`, `c.docNo[k]` = {il, da, nota}). Tolta la migrazione che cambiava CONTRATTO HOME BOOK in CONTRATTO INCARICO.
- **Primo filtro B2B o B2C** (titolare 14/12/2026): nell'elenco Commesse "Tutti · B2C · privati · B2B · promotori" (`ui.filtroTipo`, ricordato per
  persona); nella nuova commessa la prima scelta è "B2C · Cliente privato" o "B2B · Promotore".
- **Le tue attività** (cruscotto, `mieAttivita`): di base solo quelle entro `ORIZZONTE` (5 gg) e le scadute; il pulsante "Mostra anche quelle
  più avanti" (`ui.attAvanti`, titolare 02/12/2026) apre la sezione "Più avanti" per portarsi avanti con il lavoro. I **to-do** (`S.todo`) sono
  promemoria liberi (a mano, ripetuti, avvisi); le attività si calcolano dal workflow e spariscono facendo il passaggio.
- Il workflow è una **catena rigida di to-do con promemoria**: niente deve essere dimenticato.
- **Righe delle attività senza pulsanti** (titolare 11/12/2026, `rigaAttivita`): solo il testo cliccabile e "Apri", che portano dentro la commessa
  (workflow, servizi o ordini); spunte, Rimanda, Passa e le altre azioni si fanno lì. Sulla riga solo il **nome della commessa** (cantiere, unità, cliente) e la scadenza (in ritardo di X gg / entro …); cosa fare e chi lo segue passando col mouse. Una riga per commessa (`unaPerComm`, "N cose da fare"). "Rimanda" è sulla riga del primo passaggio da fare della fase
  attuale o del binario (`rinvioRiga`; nelle commesse AQ sotto ogni passaggio della fase 1).
- **Rimanda un'attività** (titolare 10/12/2026, es. cliente che dice "ci sentiamo più avanti"): pulsante "Rimanda" sulla riga delle attività
  (`A.rimanda`, `c.rinvii[rk]` = {al, nota, il, da}; `rk` = passaggio). Fino alla data l'attività non è in ritardo e sta in "Più avanti";
  da quella data torna (scadenza = `al`). Si rimanda di nuovo o si toglie il rinvio dalla stessa finestra. Non spunta nulla.
- **Togliere una spunta** (titolare 04/12/2026, se spuntata per errore): `stepTogli` toglie anche i passaggi collegati (`stepCollegati`: quelli dopo
  nella catena `STEP_DOPO`, quelli spuntati da soli insieme a lui `c.stepsAuto`, l'altro binario se fatto insieme) chiedendo conferma, e la fase torna
  indietro se il passaggio è di una fase precedente. Le spunte che vengono dai dati (rate, documenti, budget) tornano finché i dati restano.
- Una fase è **verde solo se tutti i passaggi obbligatori sono fatti**, altrimenti rossa.
  Il contatore conta solo i passaggi obbligatori (flag `1` = facoltativo).
- **Tutte le fasi sono vincolate ai pagamenti**: non si va avanti se la rata collegata non è
  incassata (`pagBlocca`, `puoiAvanzare`, `STEP_PAG`, `TRIG_FASE`).
  **Nessun ordine senza acconto all'ordine incassato** (`okOrdinare` blocca, non chiede).
  Eccezione (titolare 03/12/2026): le fee di **Home Book e varianti** non bloccano documenti della casa (DWG) e brief; bloccano dalla
  progettazione in poi (`pagBlocca`). Intanto si vedono come pagamento da fare.
- **Pagamento mancante** (titolare 02/12/2026): una rata non incassata quando la commessa ha superato la sua fase (o è Chiusa) è rossa
  "Manca un pagamento" (`pagMancanti`, `pagBadge`) nel cruscotto e nell'elenco commesse. Se col cliente si è concordato di pagare più avanti,
  "Deroga" sulla rata (`formDeroga`, `r.deroga` = accordo + data facoltativa): diventa gialla "Pagamento in deroga"; passata la data torna rossa.
- Un passaggio di pagamento si spunta solo confermando l'incasso in una finestra esplicita:
  mai segnare rate incassate in automatico.
- Fase 15 "Riordino e ripristino" compare **solo se il verbale ha difetti**.
  Verbale senza difetti → firma → Finito. Dopo Finito le segnalazioni sono **ticket post-vendita**
  (garanzia 24 mesi), la commessa non torna indietro.
- Il capitolato si chiede solo se arriva dal cantiere.
- Una commessa **Chiusa** (lavoro finito) con rate non ancora incassate resta nel filtro "Attive" dell'elenco commesse (`soldiAperti`)
  finché non è tutto incassato (titolare 02/12/2026).
- Tempi dei to-do (`SLA_STEP_DEF`, decisi dal titolare il 25/11/2026; modificabili in Impostazioni › Scadenze dei to-do):
  merce in arrivo **8-9 settimane** ("È arrivata la merce?" 60 gg dall'invio o data di arrivo della conferma);
  **conferma d'ordine da ricevere 5 gg** dall'invio (`CONF_RIC_GG`), poi **verifica 2 gg** (`CONF_VER_GG`, data `o.confIl`);
  **schede di montaggio 3 gg**; **richiesta preventivo di montaggio 2 gg** (`log_prev`), **risposta della squadra 5 gg** (`log_off`);
  **sollecito al cliente per risposta o firma 4 gg** (`SLA_CLIENTE`: passaggi di firma e conferme "Con il cliente"). Il resto 3 gg.

### Pagamenti
- **Un solo piano di rate per commessa** (`rateCommessa`): ogni offerta accettata aggiunge la sua
  quota alle rate esistenti; una nuova revisione della stessa offerta sostituisce la precedente.
  Mai due "Saldo". I doppioni vecchi si uniscono all'avvio (`unisciRateDoppie`).
- La rata Home Book ha trigger `hb` (non `firma`): non deve toccare il contratto arredi.
- **Percorso della fornitura** (titolare 21/12/2026, modello G `c.modello='forn'`, `WF_FORN`, `wfForn`, `isForn`): Primo contatto · Lista della merce (`forn_lista`) · Preventivo del brand (`forn_rich`, `forn_prev`) · Offerta al cliente (`economica`, `forn_inv`) · Offerta firmata (`firma`) · Ordine (rata, **dove va la merce** `forn_dove` → `c.fornCons` magazzino/cantiere con "Scegli" `A.fornDove`, ordini, conferme controllate) · Merce arrivata · Consegna · Finito. Niente Home Book, DWG, progetto, impianti, rilievo. Con la consegna diretta in cantiere la fase Consegna sparisce, il saldo si incassa prima che il brand spedisca e la mail d'ordine dice "Consegna diretta in cantiere" (`o.diretta`). Gli id dei pagamenti e degli ordini sono quelli del privato. Migrazione una tantum `migraForn` (`c.wfForn`): commesse con solo Fornitura arredi e preventivo accettato "Fornitura · fattura unica" (Rocca) passano al percorso corto; la fase va al primo passaggio vero ancora da fare.
- **Conferme e offerte Davide Groppi lette dal PDF** (titolare 21/12/2026, `progGroppi`): "Importa PDF" sulla riga del preventivo legge data, nome, prezzo, codice, sconto, q.tà e le sezioni "--- PIANO 3 ---" (= ambiente); alimentatori e lampadine prendono il nome davanti. Le righe si abbinano per codice e ambiente (`perCod` in `pdfRigaArticoli`), così ricaricando un PDF si aggiornano le righe giuste.
- **Servizi in un riquadro a parte** nel preventivo (titolare 21/12/2026): sotto i prodotti il riquadro "Servizi" (trasporto, montaggio, progettazione, costi interni, ambiente "Servizi"), con "Aggiungi servizio"; "Aggiungi riga" prende l'ambiente dell'ultimo prodotto.
- **Fattura unica della merce** (titolare 10/12/2026, primo uso fornitura lampade): termini di pagamento "Fornitura · fattura unica" (`forn1`,
  100% con trigger `ordine`: senza incasso la merce non si ordina). I passaggi di pagamento senza rata nel piano spariscono dal workflow
  (`trigFornitura`, `TRIG_STEP`, wrapper di `wfSteps`): niente "Acconto alla firma" e "Saldo", all'ordine "Fattura unica di tutta la merce".
- **Fatture e verifica incassi vanno all'amministratore** (passaggi `hb_fatt`, `hb_pagato`,
  `var_fatt`, `var_pagato` assegnati via `respStep`); si possono passare a un collega.
- **Anche le fatture di acconto, ordine e saldo** (`fatt_acconto`, `acc2_rich`, `saldo_rich`) e i loro incassi vanno all'amministratore (titolare 16/12/2026); nel riquadro del lavoro in Pagamenti ogni rata mancante dice chi la fa (`chiRata`: "fattura: …" o "incasso: …").
- La fee varianti è legata al binario varianti, l'Home Book alla fase Home Book.
- **Rate per lavoro** (titolare 15/12/2026): ogni rata appartiene a un lavoro (`lavoroRata`, `LAVORI_RATA`: Home Book · Varianti · Arredi ·
  Design Pack · Leve commerciali · Marketing · Altri servizi), dal trigger e dalla commessa (hb, varianti, `mk`, unità/Design Pack, privato o
  fornitura = Arredi, fee proprietà AQ = Varianti), oppure scelto a mano nella rata (`r.lavoro`). In Pagamenti un riquadro per lavoro
  (`rateLavori`, `lavoroRateBox`: sotto il titolo "N rate da incassare" e l'elenco di cosa manca, rata per rata, con quando si paga, in rosso se in ritardo, titolare 16/12/2026; valore, fatturato, incassato, da incassare, prossima rata, "Manca un pagamento" del solo lavoro); in cima il
  totale della commessa. Sotto il nome del lavoro niente frase con la regola di pagamento (titolare 16/12/2026): il quando sta su ogni rata mancante. Colori dello stato della rata (titolare 16/12/2026): **Da emettere rosso**, Da incassare arancione (rosso se in ritardo), **Incassata verde**. **Home Book e varianti si pagano alla firma del loro contratto** (il servizio si paga prima, poi ci si attiva); la fee
  varianti del privato è cifra o % decisa caso per caso. Con l'incarico unico restano **due rate** (Home Book e varianti), anche in un'unica fattura.
  La **fee di segnalazione** è un costo della commessa: nel riquadro Arredi (`segnCosto`), con il pannello sotto.

### Chi segue la commessa
- **Capo commessa** (`c.capo`): primo contatto con il cliente, fase 1.
- **Binario arredi e Home Book** (`c.respArr`): tutti i to-do delle fasi arredo.
- **Binario varianti** (`c.respVarB`): solo i to-do della gestione varianti.
- Il capo commessa può essere uno dei due operativi. Una singola fase si può assegnare a parte (`c.respFase`).
- Ruoli utente: Amministratore, Collaboratore.

### Offerte, preventivi, ordini
- Al cliente **non si mostra il prezzo per singola voce**, tranne quando si sceglie l'offerta "Righe con listino e offerta".
- **Prepara offerta cliente** (titolare 17/12/2026, `formTipoOff`, `TIPI_OFF`, `p.tipoOff`, in `stampaOfferta`): prima di aprire l'offerta si sceglie il tipo:
  1 righe con listino e offerta + totale listino e totale offerta (`righe`) · 2 niente prezzi sulle voci, totale listino e totale offerta (`totLO`) ·
  3 totale offerta senza trasporto e montaggio (`soloProd`: le righe dei servizi non compaiono) · 4 totale offerta con trasporto e montaggio (`chiavi`, di base) ·
  5 come la 4 ma IVA inclusa (`ivato`); le altre sono IVA esclusa.
  **Grafica dell'offerta** (titolare 17/12/2026, `CSS_OFF`, `copertinaOff`, `testataOff`): copertina con il logo BTWN vero (`LOGO_BTWN`, PNG incorporato; anche piccolo nell'intestazione delle pagine), titolo, cliente, riferimento,
  luogo dei lavori, referente, **rev. N, data e "valida fino al"**; pagine interne con intestazione e piè di pagina (dati aziendali di Impostazioni:
  ragione sociale, sede, P.IVA, email, telefono, PEC, sito). In fondo le **Condizioni generali di vendita** su due colonne con le firme e
  l'approvazione specifica artt. 1341-1342 (`cgvHtml`); si caricano dal PDF in Impostazioni → Offerta al cliente (`cgvPdf` → `cgvPulisci`,
  `S.azienda.cgvTxt`, "Correggi il testo", "Vedi come escono"). Il testo delle CGV sta solo nei dati, mai nel codice. In "Prepara offerta cliente"
  la spunta "Allega le condizioni generali" (`p.noCgv`). **Offerta post rilievo, condizioni e pagamenti** (titolare 18/12/2026): niente più "potranno subire modifiche a seguito di rilievo" né le condizioni del rilievo; al loro posto "Offerta definitiva redatta dopo il rilievo esecutivo del …: sostituisce l'offerta di massima firmata" e "L'eventuale utilizzo di autoscala o piattaforma aerea… sarà quantificato a parte". Termini di pagamento con l'acconto già fatturato/versato (`pagOffHtml`): totale definitivo, acconto, (20+40)% del totale − acconto all'ordine, saldo 40%. Nell'offerta post rilievo **niente sezione "Adeguamenti dopo il rilievo"** (titolare 17/12/2026): il cliente legge solo i prodotti nuovi, mai vecchio e nuovo. Il riquadro sotto il totale si chiama **"Condizioni specifiche dell'offerta"** (per distinguerlo dalle condizioni generali allegate) e contiene anche le note dell'offerta; la frase fissa sulla piattaforma aerea è "Resta escluso il costo di utilizzo della piattaforma aerea per il sollevamento al piano della merce" e non compare se le note parlano già della piattaforma. Frase fissa sul rilievo (titolare 17/12/2026): si esegue con pavimenti posati, pareti finite, impianti fatti e casa libera; niente rilievo con sacchi, macerie, trabattelli o altre ditte al lavoro; le condizioni non idonee le valuta BTWN. Voci dell'offerta per ambiente: **i servizi sempre per ultimi** (gruppo "Servizi"), gli arredi senza ambiente in "Altri arredi" subito prima (mai "Altro"). Le note interne nella descrizione delle righe ("da compilare", stime e costi della squadra, sconti, tra parentesi) non escono nell'offerta (`descCli`). Avviso se il montaggio è ancora a 0. Con montaggio incluso la frase della nota
  "Resta escluso il servizio di trasporto e montaggio…" si toglie da sola (`noteOffertaEff`). Le personalizzazioni usano ancora il menu "Totali" (`vistaTot`).
- **Consulenza e coordinamento forniture** (titolare 22/12/2026, servizio B2B `SV.cof`, `WF_B2B.cof`, `cofPanel`, `cofCalc`, `cofLeggi`; primo uso un committente B2B con un fornitore di arredi per ufficio): due compensi nella stessa commessa (tipo F · Servizi B2B). 1) **Compenso del committente** (scouting, confronto delle proposte, capitolato definitivo): rate normali con `lavoro:'cof'`. 2) **Compenso commerciale del fornitore** (accordo quadro con esclusiva, Allegato B "differenziale commerciale"): "Carica le offerte (Excel)" legge i due Excel della stessa offerta (`xlsxRighe(buf,true)` = tutti i fogli; Riepilogo, piani, voci, trasporto, extra sconto), il più basso = netto dell'azienda, il più alto = prezzo al cliente; compenso = differenza, "Confronto" per piano e voce per voce. Stato dell'offerta (proposta, accettata = matura, superata, non accettata). Il compenso si fattura **a quote sugli incassi del fornitore** ("Incasso del fornitore": quota = compenso × incassato ÷ prezzo cliente) con "Prepara la fattura della quota" → rata `cof:'forn'` intestata alla scheda del fornitore in Clienti (`r.clienteId`, usata da `formFatturaXml`), pagamento entro 10 giorni. Tipi documento CONTRATTO CONSULENZA, ACCORDO QUADRO FORNITORE, OFFERTA FORNITORE. **Scheda economica firmata** (titolare 30/12/2026, Allegato B, `c.cof.schede`, `cofScheda`, `cofRiparti`): il compenso concordato per iscritto vale al posto della differenza degli Excel; una scheda copre una o più offerte e si divide tra loro in proporzione al prezzo al cliente (`o.concordato`), da lì anche la quota sugli incassi. La differenza dagli Excel resta visibile per confronto.
- **Filtro per brand nelle righe del preventivo** (titolare 22/12/2026, `PREV_BR`, menu "Brand" nella barra delle righe): mostra solo le righe di un brand (anche "(senza brand)") con il riepilogo listino, offerta e (amministratore) costo e margine di quel brand; "mostra tutte" lo toglie. Solo vista: i totali dell'offerta restano di tutte le righe; non si ricorda riaprendo la pagina.
- **Progettazione esterna e servizi** (titolare 21-22/12/2026, `r.progEst`, `r.cliPaga`, `servTipoHtml`, `servOpts`): nel riquadro Servizi le colonne sono **Voce** (ex ambiente), **Tipo** (menu: Montaggio e trasporto · Progettazione esterna) e **Fornitore del servizio** (montatori di Clienti "Montaggio e trasporti" + brand con categoria Progettazione, es. la consulente di progettazione, + BTWN). Scegliendo Progettazione esterna su qualsiasi commessa la riga ha il menu **chi paga** (`progModo`): Costo nostro (il cliente non la vede, `interna`, sconto cliente 100) · Paga il cliente, senza voce (`cliPaga`: nel totale ma non come voce, né nell'offerta né nella pagina cliente) · Paga il cliente, voce visibile. Mai negli ordini né nel verbale.
- **Testi dell'offerta modificabili** (titolare 21/12/2026, `TESTI_OFF`, `tOff`/`tOffH`, `S.azienda.testiOff`, `A.testiOff`): in Impostazioni il riquadro "Testi dell'offerta" con le frasi fisse del riquadro "Condizioni specifiche dell'offerta" (piattaforma, modifiche dopo il rilievo, condizioni del rilievo, offerta definitiva post rilievo, autoscala, tempi di consegna, validità, rimando alle CGV, titolo dei pagamenti, riga della firma). Casella vuota = la frase non esce; segnaposto {giorni}, {data}, {consegna}, {allegate}; "Testo di base" rimette la frase di partenza. Le righe delle rate vengono dai Piani di pagamento.
- **Confronta le rev.** (titolare 17/12/2026, `A.confrontaRev`, `revConfronto`): dopo "Nuova revisione" ed "Elimina rev.", sempre visibile (grigio finché c'è una sola revisione); scegli due revisioni e vedi i totali
  (listino, offerta, margine solo amministratore) e solo le voci aggiunte, tolte o cambiate (q.tà, listino, sconto cliente, brand). Non modifica niente.
- **Verifica prodotti della conferma d'ordine** (titolare 21/12/2026, `formVerificaProdotti`): si spuntano **solo i prodotti difformi** con la nota di cosa non corrisponde; quelli non spuntati sono conformi. Sull'ordine "Verifica prodotti" / "Prodotti conformi ✓" / "N prodotti difformi" (in rosso, e avviso "segnalalo al fornitore") (`statoProdotti`: `fatta`, `diff`).
- **Importo della conferma diverso dal preventivo** (titolare 21/12/2026, `formImpOk`, `A.impOk`, `o.impOk` = {diff, il, da, nota}): accanto a "importo da verificare" il pulsante "✓ Va bene così" con il motivo; l'ordine diventa "✓ differenza verificata" (`verificaOrdine` → ok, spunta `conf_ver` se tutte ok). Se cambia la differenza l'avviso torna.
- **Più conferme per lo stesso ordine** (titolare 21/12/2026, Rocca: Moon a settembre e il resto a dicembre, stesso brand): sotto la conferma "Un'altra conferma" (`caricaConferma(…, parteDi)`): nasce un ordine `tipo:'parte'` con `o.parteDi` = ordine principale (`ordMain`, `ordGruppo`), fuori da `syncOrdini`. L'importo si controlla sulla **somma** delle conferme (`verificaOrdine`, `impOk` sul principale), i prodotti per conferma (`righeOrdine`: quelli trovati nel suo testo; quelli in nessuna restano alla prima). Eliminando la conferma di una parte la riga sparisce.
- **Scadenze vere dalla fattura del fornitore** (titolare 21/12/2026): se l'ordine ha la fattura collegata (`o.fatturaId`) con le scadenze (`scad`), `scadenzeOrdine` usa quelle (es. RiBa 10/01/2027), non la stima da data fattura + termini ("90 gg DFFM" = 90 giorni dalla fine del mese della fattura, che arriva alla spedizione).
- **Ordine già dato fuori dal gestionale** (titolare 21/12/2026, `ordInviato`): se lo stato è oltre "Da ordinare" l'ordine conta come inviato (data = `inviatoIl`, altrimenti passaggio `ordinato`, altrimenti data della conferma): "Ordinato il …" e "Reinvia" invece di "Invia ordine".
- **Sequenza dell'ordine** (titolare 21/12/2026, `ordFlusso`, colonna "A che punto" subito dopo il fornitore, al posto del menu dello stato e dei pulsanti sparsi): ✓ Ordine inviato (`ordInviato`) → ✓ Conferma ricevuta (`ordConf`) → ✓ Conferma controllata (`ordCtrl`, `o.controllo` = {il, da, esito ok/diff}) → Merce in arrivo / arrivata; **un solo pulsante per il passo dopo**: Invia ordine (o Già ordinato) · Carica la conferma · **Controlla la conferma** (`formCtrlConf`: una finestra con 1 · importo, se diverso il motivo, e 2 · prodotti da spuntare solo se difformi; si apre da sola dopo il caricamento) · La merce è arrivata (`A.ordArrivato`). Tutto ok = stato Confermato e `conf_ver` spuntato quando tutte le conferme della commessa sono ok. "Reinvia" solo finché non c'è la conferma; lo stato a mano dalla matita. Una conferma sostituita va ricontrollata.
- Revisioni: l'ordine segue sempre l'**ultima revisione accettata** (`syncOrdini`), una riga per brand,
  i riordini a parte.
- Dopo il rilievo: cruscotto semplice (`#/postrilievo/<id>`), differenziale calcolato dal preventivo,
  non avanti e indietro con il workflow.
- **Listino al cliente** (titolare 16/12/2026, quando al cliente si mostra un listino più alto di quello vero): sotto il listino della riga
  la casella "al cliente" (`r.listinoCli`, `listCli`; vuota = uguale). In `rigaCalc` costo, sconto cliente e offerta dal listino ufficiale (`Luff`);
  il listino al cliente cambia solo il totale di listino mostrato (`L`) e lo sconto che il cliente vede (nota "vede −x%"). Caso Pedrali: listini giusti,
  al cliente mostrato un totale di listino più alto di 2.000 (+1.000 su cucina e armadio).
  `SIG` (firma modificata) guarda listino mostrato e offerta, non lo sconto d'acquisto. Nota arancione "al cliente +X" sulla riga, card "Listino al cliente"
  con l'ufficiale sotto (solo amministratore). Offerta e PDF mostrano solo il listino al cliente.
- **Brand a listino IVA inclusa** (es. Lema, titolare 17/12/2026, `ivaNet`, `scDaVisto`, `scVistoDi`): al cliente il listino si mostra **+ IVA** come
  tutti gli altri (1.000 ivato = 819,67 + IVA) e lo **sconto cliente si scrive come lo vede il cliente**: il gestionale lo trasforma nello sconto vero sul
  listino ivato (30% visto = 42,6% vero) e mostra costo e margine reali. Vale per i preventivi nuovi e le bozze (`p.ivaNetto`), non per le offerte già
  inviate o firmate. Tolto il pulsante "Sconto visibile al cliente". Anche "Sconto cliente su tutte" e "Prezzo obiettivo" ragionano in sconto visto.
- **Importa PDF sulla riga del preventivo** (titolare 17/12/2026, `pdfRiga`, `leggiPdfProgetto`): il PDF del programma di progettazione compila
  listino, modello e una descrizione di massima (tipo, dimensioni, finiture, elettrodomestici; niente codici), da controllare in una finestra prima
  di salvare; il listino di prima va nello storico della riga, il PDF resta collegato (`r.progPdf`). Formati letti: riepilogo del configuratore Lema
  (`progConfig`: "Listino Lema / Conferma / Concordato", riquadro finiture, L×H×P), conferma o preventivo cucina Cubo Design / Binova (`progCucina`:
  "Totale lordo", "LISTINO APPLICATO", testata Modello/Colore frontale/Struttura/Top); gli altri li legge Claude (`sample`), se no a mano.
  **PDF con più prodotti** (fattura, conferma o preventivo del brand; primo: Gervasoni, `progArticoli`, `pdfRigaArticoli`): finestra "Prodotti dal PDF"
  con l'elenco da spuntare (fodere di protezione spente); il primo va sulla riga, gli altri diventano righe nuove sotto con lo stesso ambiente:
  oggetto dalla descrizione, codice in Modello, q.tà, listino unitario, sconto d'acquisto della scheda del brand (se manca, quello del PDF, es. 50+15).
  **Listato Lema con più composizioni** (titolare 17/12/2026, `progComposizioni`): ogni "Comp. - N NOME" è un oggetto (armadio, libreria Selecta…) con
  listino = somma dei pezzi e descrizione dal suo riquadro finiture; le composizioni di soli pezzi finiti (letto, comodini, materasso, `OGG_PEZZO`) si
  dividono un oggetto per riga. Totale = "Listino Lema". Nella finestra ogni prodotto ha **"Va sulla riga"**: proposta da sola la riga con lo stesso
  oggetto e brand (aggiornata, listino vecchio nello storico), altrimenti "+ riga nuova" sotto con lo stesso ambiente; si cambia a mano o "non metterlo".
- **Lucchetto sulle righe del preventivo** (titolare 17/12/2026, `lockRiga`, `r.lock`, `rigaCompleta`, `rigaBloccaHtml`): una riga completa (brand, descrizione,
  listino, sconto cliente) si blocca da sola quando passi a un'altra riga; 🔒 = bloccata (icona piena arancione; aperta = lucchetto verde vuoto con l'arco alzato, `lkIco`) (caselle in sola lettura, niente elimina), clic = si sblocca
  per modificarla e si riblocca uscendo dalla riga. Servizi e montaggio in % solo a mano.
- **Il collaboratore vede tutte le colonne del preventivo** (titolare 17/12/2026, Matteo vedeva solo il listino): nella tabella delle righe
  (`prev-all`) sconto d'acquisto, costo e margine si vedono anche ai collaboratori; il resto `adm` resta solo all'amministratore.
- Campo "Oggetto" con menu (cucina, mobile bagno, armadio, tavolo, sedie, madia, mobile TV, letto,
  comodino, scrivania) e testo libero. Un solo menu a tendina: il pulsante ▾ (`oggMenu`), niente elenco del browser (titolare 18/12/2026).
- Riordini: Binova dal portale, Lema via mail. Nessuna trattenuta al cliente.
- Nel preventivo "Sconto cliente su tutte" (`scontoTutte`) e "Prezzo obiettivo" (`obiettivoPrev`) usano `openForm` con offerta e margine
  calcolati mentre scrivi (prima usavano `prompt`, che dentro Claude non funziona; 10/12/2026).
  Stanno vicini, dopo "+ Montaggio" (titolare 17/12/2026). **Si attivano e si disattivano**: applicati, il pulsante è colorato con ✓
  (`p.scBak` = sconti di prima, `scBakMetti`/`scBakTogli`); ricliccandolo tornano gli sconti cliente di prima. Cambiare a mano lo sconto di una riga
  chiude l'attivazione (si tiene quello che hai scritto).

### Brand e sconti d'acquisto (titolare 09/12/2026)
- Gli sconti riservati a BTWN stanno **nella scheda del brand** (voce **Brand e sconti** nel menu a sinistra, `#/fornitori`, `S.fornitori`): sconto standard (`scontoAcqF`,
  anche a cascata "25+10") e sconto appartamento campione (`scontoCamp`); si possono leggere dal contratto del brand caricato nella scheda.
  Niente sconti decisi commessa per commessa: quando una riga ha il brand, lo sconto d'acquisto è quello della scheda (`scBrandStd`, `dpScFix`
  all'apertura e dopo il caricamento dei PDF; cambiando il brand sulla riga si aggiorna subito). Oggi: Pensare Casa e IMAB 46%; Le Comfort (divani, anche dentro i preventivi Pensare Casa) 25+10.
  Ricaricando i PDF una voce già presente tiene il brand scelto a mano (es. divano Le Comfort).
  Nella scheda di un brand in alto "BTWN / Brand e sconti / NOME" (clic = torna all'elenco) e il pulsante "← Tutti i brand".
- **Niente sconto abituale al cliente per brand** (titolare 09/12/2026): tolto dalle schede dei brand (`scontoCli`, si cancella all'apertura) e non si
  mette più da solo sulle righe; lo sconto cliente si decide sul preventivo o col margine target.
  Il pulsante "Sconti d'acquisto per categoria" della commessa resta solo come eccezione e vince sul brand. Da fare più avanti: compattare.

### Arredo a capitolato: chi paga (deciso 26/11/2026)
- Nella commessa si sceglie **solo il metodo** (`capFormula`, `capFormOpts`): nel prezzo di vendita (tutto lo sviluppatore),
  on top (tutto l'acquirente) oppure **"Quota per appartamento"** (`CAP_QUOTA_U`, `isQuotaU`). La cifra dello sviluppatore
  **non è uguale per tutti**: si scrive su ogni appartamento (`u.dpQuota`, colonna "Quota sviluppatore" nel Capitolato);
  il resto lo paga l'acquirente nella personalizzazione (`quotaSvilU`). "Metà e metà" resta solo per le commesse vecchie.

### Ordine delle fasi B2B (WF_PACK, deciso 26/11/2026)
- Contatto → Presentazione servizi → Arredo a capitolato (metodo) → Parte documentale (DWG) → **Simulazioni** (`op_simul`:
  1–2 tipologici campione, simulazioni, presentate, ok dello sviluppatore) → **Accordo quadro** (inviato, firmato) →
  Capitolati arredi (tutti i tipologici / design pack) → Progetti e preventivi → Offerta → Personalizzazioni → …
  Le commesse create prima si spostano da sole alla fase giusta (`c.wfpk2`).

### Pack fatti dal brand (deciso 26/11/2026)
- Fase "Capitolati arredi" del B2B: "Chi prepara i pack" = noi oppure **il brand o le sue agenzie** (`c.progChi`, `c.progBrand`,
  `progBrand`). Se è il brand i passaggi diventano "Mandati a [brand] DWG e tipologici" (`op_pack_rich`, 2 gg) →
  "Ricevuti da [brand] i pack" (`op_pacchetti`, attesa esterna, `c.progData` data prevista di ricezione, se manca 10 gg dalla richiesta; poi "sollecita") →
  "Controllati progetti e preventivi ricevuti". Chi li segue (es. Matteo) si assegna sul passaggio.

### Design Pack per appartamento (B2B, accordo quadro Design Pack, deciso il 26/11/2026)
- Commessa B2B con servizio Leve commerciali e formula **`designpack`** (`isDP`): scheda "Design Pack" (`dpView`).
  Primo uso: operazione di uno sviluppatore con 27 unità, arredi del gruppo IMAB / Pensare Casa (ogni brand il suo sconto).
- **Si parte dall'abaco** (deciso dal titolare 26/11/2026): dall'analisi dei DWG si creano gli **arredi tipo** della commessa
  (`c.dpAbaco`: K1 cucina 3 m, ARM1, B1, divano, tavolo, sedie… con brand, listino, sconto d'acquisto, sconto cliente, "Fissi")
  e si **assegnano agli appartamenti** dove vanno bene (`u.dpAss` per posto: Cucina, Armadio, Armadio 2, …; "Assegna" su più
  appartamenti insieme o la matrice "Arredi tipo per appartamento"). Il pack di un appartamento = somma degli arredi tipo
  assegnati (`dpRighe`) + eventuali voci in più solo sue. Cambiando un arredo tipo cambiano tutti i pack che lo usano.
- **Scheda Design Pack in tre sezioni** (`ui.dpSez`, titolare 30/11/2026): **1 · Prodotti** (catalogo della commessa =
  abaco degli arredi tipo, caricabile dai PDF) → **2 · Abaco unità ↔ prodotti** (matrice appartamenti × prodotti) →
  **3 · Offerta per unità** (pack, quota sviluppatore, prezzo al cliente, forfait). **Margine target** della commessa
  (`c.dpMarg`, default 30%): per ogni prodotto "→ x%" = sconto cliente che dà il margine (`dpScTarget`), "Applica il margine
  target a tutti"; colonna Margine per prodotto (`dpMargProd`). La scheda "Tipologici" nel Design Pack si chiama
  "Tipologie appartamenti" (BILO/TRILO…): i prodotti tipo stanno nella sezione Prodotti.
- **Prodotti dell'operazione** (30/11/2026): nell'Abaco i pulsanti ●/○ per categoria (`c.dpCatsOff`, `dpCatOff`) tolgono
  o rimettono una categoria (es. niente tavolo e sedie): spenta = colonna nascosta e fuori da tutti i pack. Solo in alcuni
  appartamenti = categoria accesa e "—" negli altri. Le categorie senza prodotti si creano da lì (+ Tavolo…).
- **Due metodi per commessa** (`c.dpModo`, pulsante "Metodo" nella barra, deciso 30/11/2026): **prodotti + abaco** (sopra)
  oppure **preventivo per appartamento** (`'preventivi'`): quando il brand manda un preventivo già fatto per ogni unità, senza
  codici prodotto. Sezioni: 1 · Preventivi per unità (`dpPrevView`: caricati/mancanti, voci, listino, costo, offerta, margine;
  "Applica il margine target a tutti" `dpPrevTarget`) → 2 · Offerta per unità. Il PDF scrive le voci dell'unità (`u.dp.righe`,
  ricaricando restano gli sconti cliente sulle voci uguali). Passando al metodo preventivi i prodotti agganciati diventano
  voci delle unità. Branda Castiglioni usa il metodo preventivi. Sul montaggio il margine target può dare uno sconto negativo
  (= ricarico sul costo).
- **Preventivi PDF del brand** (Pensare Casa fa un PDF per appartamento): "Carica i preventivi PDF del brand" (`dpPdf`, anche
  molti file insieme) legge "APPARTAMENTO P-01.01", le sezioni e per ogni voce descrizione, "Totale Listino € X + IVA" e
  "Prezzo Between € Y + IVA", più il trasporto e montaggio (`pdfRigheCol`, `pcParse`, `pcCat`: una voce che comincia con "Cucina" è sempre Cucina,
  anche se nomina forno o frigo; Elettrodomestici solo per pacchetti/elettrodomestici a sé).
  Se nella stessa cella ci sono cucina + pacchetto elettrodomestici con un solo prezzo, si divide in due prodotti
  (Cucina + Elettrodomestici) usando il prezzo del pacchetto già presente nell'abaco. **Con il metodo preventivi no** (titolare 30/11/2026, P-01.01: il listino della cucina è quello del PDF, il totale è "No Elettrodomestici"):
  la cucina tiene il prezzo del PDF e il pacchetto è una voce a 0 € "compreso nel prezzo della cucina". Le righe di descrizione dopo il prezzo
  restano della voce anche se maiuscole quando dopo arriva una sezione o il totale. Le righe di descrizione sotto il
  prezzo che iniziano in minuscolo o con una cifra restano della voce sopra (`coda`). Trova l'unità (`normCod`:
  P-01.01 = P-1-01; codice = P (piano) + piano + codice dell'unità nel piano: P-1 = piano −1, PR = piano rialzato, P1/P2/P3 = piano 1/2/3
  si scrive col **punto** prima dell'unità (titolare 30/11/2026: P-1.01, PR.01, P2.05; `fmtCodUnita`, anche nell'import Excel);
  il codice letto nel PDF resta in `u.dpFonte.cod` e si vede accanto all'unità), crea o riusa gli arredi tipo nell'abaco (stessa categoria + descrizione + listino = stesso arredo) e li
  assegna (`pcApplica`). Listini convertiti IVA inclusa, sconto d'acquisto = 1 − prezzo/listino. I prezzi del PDF sono arrotondati all'euro: lo sconto più
  frequente della commessa (al mezzo punto) vale per tutte le voci entro 0,35 punti (`dpScontoComune`, es. Pensare Casa 46%; il divano con altro sconto resta; titolare 09/12/2026). Con il metodo preventivi le voci nuove
  prendono subito lo sconto cliente del margine target (offerta e prezzo al cliente escono al caricamento, titolare 03/12/2026).
- Ogni appartamento ha il **suo pack** (`u.dp.righe`: categoria `CAT_DP`, brand, q.tà, listino, sconto d'acquisto dal brand,
  flag "Fissi", "Sc. cliente %" per riga → offerta calcolata `offA` se non scritta a mano); due offerte: **Full pack** (`u.dp.off`) e **Arredi fissi** (`u.dp.offFissi`). Importi salvati **IVA inclusa**,
  trasporto e montaggio compresi, come nel Design Pack presentato (`dpK`). **A schermo tutto IVA esclusa con l'ivato sotto** (titolare 30/11/2026,
  `ivaDue`); le caselle listino/offerta si scrivono + IVA (`data-iva`, il programma salva × 1,22).
- **Come si fa il prezzo** (titolare 30/11/2026): listino → sconto d'acquisto solo sui prodotti (non sul montaggio) → costo merce +
  costo montaggio → **offerta = costo ÷ (1 − margine target)** (25, 28, 30 punti…, `dpScTarget` senza limite al listino: il cliente vede
  solo il totale) → **al cliente = offerta − quota sviluppatore**, tutto + IVA (es. offerta 18 − quota 3 = 15; in `dpCalc` `cli = off − q×1,22`
  perché gli importi sono salvati IVA inclusa). Riquadro "Come si arriva al prezzo" e pulsante "Offerta col margine x%" (`dpUnTarget`)
  nella scheda dell'appartamento; "Applica il margine target a tutti" chiede se togliere le offerte scritte a mano.
- **Sconti d'acquisto per categoria** (titolare 09/12/2026): pulsante nella barra dei preventivi (`dpScCat`, `c.dpScCat`, es. Divano "25+10" =
  32,5%): vince sullo sconto ricavato dal PDF in tutti gli appartamenti, anche ricaricando i PDF (`dpScFix`, anche all'apertura).
- **Offerte inviate = bloccate** (titolare 09/12/2026): quando i Design Pack sono stati mandati, "🔒 Blocca le offerte (inviate)" (`c.dpOffLock` = data,
  `dpMargCtrl`): l'offerta al cliente non si ricalcola più (margine target, "→ x%", sconto cliente delle righe fermi); se cambia il costo (sconti dei brand)
  cambia solo il **margine reale** di BTWN (`dpMargReale`), mostrato al posto del margine target. Branda Castiglioni bloccata il 09/12/2026 (24,9% → 26,4%).
- **Trasporto e montaggio** (titolare 09/12/2026): costo = quello del PDF del brand (circa il 10% del prezzo del brand a BTWN); **al cliente = 10%
  dell'offerta dei prodotti** (`dpMontP`, `c.dpMontPerc`, casella "Montaggio % dell'offerta" accanto al margine target; calcolato in `dpCalc`, che
  riscrive lo sconto cliente della voce montaggio). Tutto + IVA a schermo.
- **Quota dello sviluppatore IVA inclusa** (titolare 03/12/2026, sostituisce "+ IVA" del 26/11): `u.dpQuota` si scrive IVA inclusa
  (es. 2.000 € = 1.639,34 € + IVA); in `dpCalc` `qI` = IVA inclusa, `q` = imponibile (colonne e rata allo sviluppatore), al cliente = offerta IVA
  incl. − quota IVA incl. (es. 19.419,16 − 2.000 = 17.419,16).
- **Quota dello sviluppatore** per unità (`u.dpQuota`, 2.000–3.000 €) (storico: + IVA): BTWN la fattura allo sviluppatore come
  consulenza commerciale strategica (deciso 26/11/2026). **Al cliente = offerta − quota** (come nell'Excel
  "listino / offerta / offerta al cliente"). Unità, tipologie e quote si incollano dall'Excel (`dpImporta`: codice ·
  tipologia · quota · listino · offerta). L'Excel vero resta al titolare: mai nel repository.
- **Adesione** (`dpAdesione`): acquirente, pack scelto, data adesione e preliminare. Con preliminare + adesione matura il
  corrispettivo: rata allo sviluppatore (`dpUnita`). Nasce la personalizzazione (`p.dp`): righe del pack come "capitolato",
  più la riga "prezzo riservato" (al cliente). Il cliente può togliere arredi (**il valore tolto resta nel conteggio**) e
  cambiarli: paga solo il **differenziale di listino** in più; di base puro differenziale (`scDiff` 0), lo sconto si decide dopo.
- **Logica** (titolare 26/11/2026): commessa = cantiere (es. 27 unità); ogni unità ha codice, quota sviluppatore, il suo
  design pack con gli item e il prezzo per l'acquirente. Quando l'acquirente aderisce l'unità diventa **"B27 · ROSSI MARIO"**
  (`unitaNome`) e parte la sua gestione: personalizzazione, nuove revisioni (rev. 2…) sul suo preventivo.
- **Scheda dell'appartamento** (30/11/2026): clic sul codice → si apre in cima alla sezione Offerta per unità (`dpSel`,
  `#dpUnita`) con il riquadro cliente (`dpClienteBox`): prima dell'adesione "Aderisce"; dopo, "B27 · CLIENTE", pack scelto e
  l'elenco delle revisioni della personalizzazione (rev., stato, listino, differenziale, prezzo) con "Apri". Sotto restano i
  prodotti del Design Pack di partenza. Nella personalizzazione le righe del pack ricordano il valore di partenza
  (`listinoPack`, `qtaPack`, `scAcqPack`): se cambi listino o quantità di una voce (es. K1 + componenti = +5.000) il
  differenziale si calcola da solo.
- **Differenze voce per voce nella personalizzazione** (titolare 14/12/2026): la voce del pack non si sovrascrive. "Sostituisci" sulla riga di
  capitolato (`A.sostRiga`) la lascia come riferimento (esclusa, grigia "sostituita") e aggiunge sotto la voce nuova collegata (`r.sost` = id della voce
  del pack); le voci in più sono righe nuove ("aggiunta", da 0), quelle tolte restano a favore del cliente (non si rimborsano). `persVoci`/`persVociHtml`:
  tabella listino nel pack → listino nuovo → differenza, nel preventivo e nell'offerta al cliente ("Differenze rispetto al Design Pack", solo listini,
  mai il prezzo per voce). Eliminando la voce nuova torna quella del pack. Differenziale totale → sconto → upgrade.
  **Pagina in due parti** (titolare 17/12/2026, `packBloccato`, `persDiffTxt`): in alto **🔒 Design Pack di partenza** bloccato (voci del pack con il
  listino del pack, "Con il cliente": come nel pack / cambiata / tolta; pulsanti **Cambia** = `sostRiga`, **Togli** `A.packTogli`, **Torna come nel pack**
  `A.packRipristina`); sotto **Personalizzazione del cliente** con le voci nuove (nate da Cambia o "Aggiungi riga") e la colonna "Differenza di listino"
  calcolata da sola; in fondo "Conti della personalizzazione" (differenziale, sconto sul differenziale, upgrade, montaggio extra, totale). Nella
  personalizzazione niente sconto cliente per riga, "Sconto cliente su tutte" e "Prezzo obiettivo": lo sconto è sul differenziale.
  Montaggio in più in % sulle voci cambiate: **ancora da decidere** (titolare 17/12/2026, né A né B per ora).
  **Montaggio extra** (`A.montExtra`, riga servizio `montExtra`; scelta C del titolare 14/12/2026): nessuna formula, si scrive a mano la quotazione
  della squadra (costo e prezzo al cliente); se non è ancora arrivata si può mettere una stima spuntando "È una stima". Si somma al totale da pagare.
- **Totali che vede il cliente nell'offerta** (titolare 14/12/2026, `p.vistaTot`, `VISTE_TOT`, `totaliOfferta`; menu "Totali:" accanto a "Offerta cliente"
  e in Impostazioni del preventivo): Solo il totale · **Offerta prodotto + offerta servizi + totale** · **Differenziale di listino per voce** + prodotto +
  servizi + totale (solo personalizzazioni, di base per loro) · **Totale listino + totale offerta chiavi in mano** (trasporto e montaggio compresi).
  Nel Design Pack il prezzo riservato si divide in **quota prodotto e quota servizi** (titolare 14/12/2026, come Branda Castiglioni): `dpMontPack` =
  trasporto e montaggio del pack (righe "Trasporto e montaggio", in proporzione se l'offerta è a mano, IVA esclusa) va nei servizi insieme al montaggio extra; il resto, upgrade compreso, è prodotto.
- **Rate dell'acquirente separate per appartamento** (`rateUnita`, piano "Fornitura privati" 20/40/40): all'accettazione
  della personalizzazione ogni acquirente ha le sue rate, legate all'unità e intestate a lui (`dpCliente`, `dpSlot`).
  Eccezione voluta a "un solo piano per commessa". Una revisione accettata aggiorna le rate non fatturate; se una parte è
  già fatturata la differenza va in "(integrazione)". Le rate dello sviluppatore (quota, forfait) restano a parte.
- **Garanzia minima / forfait** (art. 6.3): interruttore "C'è un forfait" (`c.dpForfaitOn`) e una **frase da completare**
  come nel contratto (`dpFrase`): "Se entro [8] mesi dalla consegna dei materiali ([data]) non ci sono almeno [4] appartamenti
  con preliminare e adesione, lo sviluppatore paga [6.000] € + IVA" + riga "Quindi: scadenza…". Promemoria all'amministratore
  30 giorni prima se la soglia non è raggiunta; scaduto → to-do e "Crea la rata del forfait".

### Marketing, voucher, partnership dei brand (titolare 14/12/2026)
- **Marketing e comunicazione** (servizio B2B, `WF_B2B.mk`): analisi del lavoro con il promotore (`mk_brief`) → brief alla società di produzione
  (`mk_forn_brief`) → suo preventivo (`mk_forn_prev`) → preventivo su carta BTWN con il mark-up (`mk_prev`) → firma + prima rata → bozze → revisioni
  (2-3 giri) → consegna → ultima rata; società di produzione pagata a fasi (`mk_forn_pag`, facoltativo). Tabella Lavori con "Costo produzione" e
  margine; riquadro `mkSoldi`: mark-up % (`c.mkMarkup`, "Applica il mark-up" = prezzo = costo × (1 + mark-up)), pagamento a fasi `c.mkPag`
  (`MK_PIANI` 60/40 o 40/30/30) e "Crea / Aggiorna le rate" (rate con `mk:1`; non tocca rate già fatturate).
- **Voucher** (Leve commerciali, formula voucher, `vchBox`): valore a listino della sola merce (`c.vchValore`), quanto paga il promotore (`c.vchProm`)
  e quanto l'acquirente (`c.vchAcq`, 0 se è un regalo), quanti voucher (`c.vchNum`); calcola incasso, sconto sul listino, costo merce con lo sconto
  d'acquisto medio e margine. Trasporto e montaggio esclusi: li paga l'acquirente nel suo preventivo con la cifra della squadra.
- **Partnership dei brand** (scheda del brand, riquadro "Accordo di partnership" se c'è un corrispettivo): corrispettivo annuale (`ctrFee`) fatturato
  alla firma e a ogni rinnovo (`ctrFeeFatt`, anno di accordo `ctrAnno`: avviso all'amministratore "da fatturare"), rinnovo automatico che porta avanti
  la scadenza di anno in anno (`ctrFineEff`, disdetta = scadenza − preavviso), premio a fatturato con avviso a febbraio-marzo "da verificare entro il
  31/03" (`ctrPremioVer` = anno verificato), listino bloccato (`ctrListino`), fido RiBa (`ctrFido`). Contenuti veri degli accordi mai nel repo.

### Fee di segnalazione (titolare 14/12/2026)
- Commessa privata, scheda Pagamenti, riquadro "Fee di segnalazione" (`segnPanel`, `c.segnFee` = {chi, tipo architetto/segnalatore/cantiere, perc}):
  % sugli **arredi** dell'ultima offerta accettata (non servizi, trasporto, montaggio: `segnBase`). Riduce il margine: nel preventivo card "Dopo la fee
  di segnalazione" e il "→ x%" (`scMaxMargine(r,p)`) usa margine obiettivo + fee, cioè offerta = costo ÷ (1 − margine − fee).
- Stati (`segnCalc`): matura a fine lavori (Chiusa o `finito`) **con tutto incassato** → avviso all'amministratore "chiedi la fattura di segnalazione"
  → "Fattura ricevuta" (numero, data, imponibile) → "Pagata". Entra in `costiCommessa` (`segn`), una volta sola anche se la fattura è caricata tra
  le fatture fornitori della commessa con lo stesso numero.
- **Non sempre c'è** (titolare 14/12/2026): si imposta solo dove serve; senza percentuale non cambia niente.
- "Fattura ricevuta" ha il caricamento della fattura (PDF, XML, p7m, foto) e la legge da sola (`leggiUnaFattura`): numero, data, imponibile,
  avvisa se è diversa dalla fee prevista; il file resta allegato alla commessa (tipo FATTURA SEGNALAZIONE).

### Cantieri convenzionati · segnalazioni (titolare 03/12/2026)
- Cantiere dove lo sviluppatore **segnala gratis** gli acquirenti; noi offriamo varianti, Home Book e arredi, **ognuno con il suo contratto**
  (`contratti:'separati'`). Niente capitolati né formule commerciali. Dati in `S.cantieri` (`formCantiere`, vista `#/cantiere/<id>` `vCantiere`,
  riquadro "Cantieri convenzionati" in Commesse): sviluppatore, sigla, referente, **documenti comuni** chiesti una volta sola (`DOC_CANT`:
  DWG, capitolato, schemi impianti, scadenze varianti, listini), **unità** (`k.unita`, DWG per unità), clienti segnalati (`clientiCantiere`,
  `cantiereDi`: `c.cantiereId` o stessa sigla), lavori per lo sviluppatore (fatture al suo cliente).
- "+ Cliente segnalato" (`formNuovoContatto(pre)`): contatto con cantiere, unità e data di segnalazione, contratti separati. Il cliente
  **eredita il DWG** della sua unità (o del cantiere): `autoPassi` spunta `dwg_fonte/dwg_rich/dwg`. Primo cantiere: OIKOS Burago; poi Blossom.

### Cantiere con accordo quadro varianti (titolare 03/12/2026, primo uso The Green One)
- La proprietà incarica BTWN in esclusiva della gestione varianti di più edifici. Il cantiere ha `k.aq` (`formAQ`: proprietà `propId`,
  fee acquirente `pCli` 0,5%, fee proprietà `pProp` 0,2%, consegne previste per edificio, penali, note) e la vista `vCantiereAQ`.
- Ogni acquirente firma l'accordo varianti e paga lo 0,5% + IVA del prezzo alla firma (solo se chiede varianti); la proprietà paga lo 0,2% + IVA
  del prezzo di **tutte** le unità vendute (consulenza fino al verbale di fine lavori). Penali per ritardo: **a parte, con accordo transitorio**
  (nessun calcolo automatico). Per ora la fee 0,2% si fattura alla società di commercializzazione.
- **Una riga per unità** (`k.unita`, `u.aq=1`, codice edificio.piano.interno es. 07.01.06) che sostituisce la "bibbia clienti" in Excel:
  acquirente, prezzo, pack arredo, primo incontro, esito (non fa varianti / in uscita), accordo, fattura della fee (`fattCliId`), solleciti,
  in gestione con la D.L., schede firmate, finiture, verbale, fattura alla proprietà (`fattPropId`), interesse arredo (`formUnitaAQ`).
  La fase si calcola (`aqFase`): da contattare → accordo da firmare → fee da fatturare/incassare → scelte da firmare / in gestione → varianti
  firmate (finiture gennaio–febbraio 2027). Filtri per edificio e fase. L'Excel vero resta al titolare.
- **Ogni unità venduta è un cliente vero** (titolare 04/12/2026, sostituisce "solo vista dell'Excel"): "Crea le commesse" (`aqCrea`, idempotente)
  apre una commessa per acquirente "NOME · TGO 08.05.25" (`c.aq`, `contratti:'separati'`, servizio varianti) con i passaggi già fatti presi
  dall'unità e la fee 0,5% come rata `varianti` (dalla fattura collegata). Workflow AQ (`isAQ`, `varWF`): primo contatto + primo incontro
  (`aq_inc1`) → Accordo varianti (o "Senza varianti" `aq_novar`) → binario `WF_VAR_AQ` (step 1 alla D.L., schede firmate, step 2 finiture dal
  `k.aq.finDal`, extracapitolato, coordinamento, verifica, difformità, verbale). To-do con il codice dell'unità; i tempi partono dalla creazione.
  La fase in tabella si calcola dalla commessa (`aqFase`).
  **Primo contatto AQ** (titolare 11/12/2026, `aqContattoSt`): presentazione di BTWN e della gestione varianti (`contatto`) → **fissa la data del primo
  incontro** (`aq_app`, "Fissa l'incontro"; se il cliente dice di risentirsi più avanti: "Rimanda" con la data del richiamo) → contratto di gestione
  varianti mandato e **firmato prima dell'incontro** (`var_acc_invio`, `var_accordo`) → **incontro fatto con l'esito** (`aq_inc1`, "Incontro fatto",
  `A.aqEsitoInc`: fa varianti / non fa varianti). Se non fa varianti contratto e fee non servono (facoltativi) e resta la conferma scritta `aq_novar`;
  se fa varianti la fase dopo è la fee (`var_pagato`) e il binario varianti parte con accordo firmato + incontro fatto. Fasi in tabella: Incontro da
  fissare (`fissa`), Primo incontro fissato (`inc`). Migrazione una tantum `c.aqApp2`.
  Contratto **a mano** (titolare 11/12/2026, cliente che non lo vuole per mail): "A mano all'incontro" sulla riga del contratto (`c.aqContrMano`): i due
  passaggi del contratto diventano facoltativi e in "Incontro fatto" la spunta "firmato all'incontro" li segna con la data dell'incontro.
  **La procedura varianti parte solo dopo la fee incassata** (`aqVarOk`: incontro fatto + accordo firmato + `var_pagato`; chi aveva già iniziato il
  binario continua). Fa varianti → fattura della fee secondo contratto → incasso → binario. Non fa varianti → nessuna fattura.
  Terzo esito **"Ci deve pensare"** (titolare 11/12/2026, `c.aqEsito='pensa'`): si sceglie quando risentirlo (rinvio `c.rinvii.aq_decide`, di base 7 gg);
  la fase dopo diventa "Il cliente ci sta pensando" (`aq_decide`, pulsante "Ha deciso" = stessa finestra), niente fee né varianti finché non decide.
  In tabella "Ci sta pensando · risentire il …" (`pensa`); anche nella scheda dell'unità.
  L'esito resta **scritto sulla riga** "Primo incontro varianti fatto" (`aqEsitoTag`: "Esito: fa varianti / non fa varianti / ci sta pensando · risentire il …",
  con "Cambia"); lo storico delle decisioni in `c.aqEsitoLog` (passando sopra l'etichetta). Spuntare la casella dell'incontro apre la finestra dell'esito.
  **Storico per passaggio** (titolare 11/12/2026, sostituisce il "Diario dei contatti" in cima alla fase): sotto ogni riga della fase 1 AQ ci sono
  "+ Nota" e "Rimanda" e, a tendina, "Storico di questo passaggio: N voci · rimandato X volte" (`aqStoria`, `aqDiario(c,k)`): note (`c.aqDiario` con `k`),
  rinvii ed esiti dell'incontro (`c.aqEsitoLog` con `k`), dal più recente. **Azioni su più clienti** (spunta + barra, `formAqBulk`): segna un passaggio, solleciti
  (una bozza Outlook per cliente), fatture della fee (numero e data → Fatturata), attiva l'arredo. L'**arredo** si attiva nella stessa commessa
  (`aqAttivaArredo`: aggiunge Fornitura arredi, compaiono le fasi arredo). Le commesse AQ senza arredo e la commessa della proprietà
  (`c.aqProp`, B2B con le rate 0,2%) non compaiono nell'elenco Commesse se non cercate.

### Richieste dai moduli pubblici · campagne (titolare 04/12/2026, primo uso The Green One – Lotto 1 con BeCò)
- Il gestionale vive in Claude (solo utenti invitati): il **modulo pubblico** sta fuori, in `docs/index.html` (GitHub Pages del repo dalla cartella `docs`, dominio **arredo.btwn.it** con `docs/CNAME`;
  solo `docs` è pubblicato, mai la cartella principale; link `RQ_BASE` + `?c=<codice campagna>`, es. https://arredo.btwn.it/?c=tgo-l1), da smartphone e senza login, due passaggi (tipologia, stato arredo, ambienti mancanti, entro quando,
  facoltativi altri preventivi e budget → nome, email, telefono, nota, privacy `docs/privacy.html`), pulsante «Chiedete di essere ricontattati».
  **Mai importi, voucher o contributi della proprietà nella pagina** finché non sono definiti. Testo per campagna nell'oggetto `CAMPAGNE` della pagina.
- Invio con **FormSubmit** (nessun account; la prima volta arriva a info@btwn.it la mail di attivazione da confermare): mail a info@btwn.it = notifica
  al team, con il link al gestionale e il codice `BTWNRQ1:<base64url JSON>:FINE`. Il gestionale legge quelle mail da Outlook (`rqControlla`: casella
  propria e, se c'è accesso, la condivisa `RQ_CASELLA`; ogni 5 minuti mentre è aperto e aprendo Richieste) e crea la richiesta (`S.richieste`, `rqDaDati`):
  campagna, origine, data di arrivo, stato **Da contattare**, aggancio al cliente in rubrica (email, telefono, nome: `rqCliente`) e il to-do
  "Richiama…" (`td_<id>`, a `resp` della campagna o all'amministratore; scadenza da `rqUrg`). Nessun doppione: stesso invio = stesso `rid` (`rq_<rid>`),
  stesse risposte = scartata. Chi risponde alla mail invece del modulo: "Richiesta a mano".
- Vista **Richieste** (`#/richieste`, `vRichieste`): **Richiamare** (`rqUrg`: consegna, altri preventivi in corso, giorni di attesa) separato dal
  **Potenziale** (`rqPot`: ambienti, cucina, tipologia, stato dell'arredo, budget); ambienti, consegna, budget, altri preventivi; stato
  (Da contattare → Contattata / Appuntamento fissato chiudono il to-do; Non interessata; Diventata commessa con "Crea contatto e commessa").
- **Campagne** (`S.campagne`, `formCampagna`): nome, codice nel link, origine, cantiere, commessa associata, chi richiama, titolo e testo della pagina.
  Per un cantiere nuovo: campagna nel gestionale + voce in `CAMPAGNE` di `docs/index.html`.

### Verbale di fine lavori
- Squadre con smartphone: pagina verbale digitale con foto; anche versione cartacea.
- "Nessun difetto" è sempre possibile.
- Due parti separate: **chi compila** (Squadra di montaggio / BTWN / Cliente + nome) e
  **chi firma per accettazione** (Cliente / Impresa / Proprietà + nome + firma).
- Al cliente resta la copia firmata.

### Varianti
- Modifiche del cliente tra invio e firma: ping-pong di conferme ("Con il cliente").
- Coordinamento con il cantiere prima della verifica; difformità dopo la verifica, con ticket
  al cantiere (scheda Difformità: aggiungi/modifica/elimina). "Cantiere ha sistemato" non si spunta
  se ci sono difformità aperte.

### Flusso privato v2 (in uso dal 24/11/2026; schema in `gestionale/flusso-privato-v2.html`)
- Nel codice: fasi `contatto`, `homebook` (= Incarico BTWN), `dwg` (= Documenti della casa) sono il
  **tronco** (`TRONCO`); punti d'incontro in `INCONTRI` (+ `c.insieme`); fonte documenti `c.docFonte`;
  righe di pagamento = `STEP_PAG` (`hb_pagato` copre rate `hb` e `varianti`), dettaglio in `stepExtra`.
  Migrazione delle commesse vecchie con `c.wfp4` (le nuove nascono con `wfp2/wfp3/wfp4`).
- **Tronco comune** (capo commessa): primo contatto → **incarico unico** (un contratto con i servizi
  scelti: Home Book, varianti o entrambi; una fattura con le righe; se una parte la paga un altro,
  fattura separata a lui) → **documenti della casa richiesti una volta sola**.
- **Contratti separati** (titolare 03/12/2026, privati e clienti di cantiere): in Configura › Condizioni "Come si firmano i servizi"
  (`c.contratti`: '' = incarico unico, 'separati'). Con 'separati' la fase `homebook` si chiama "Incarichi BTWN" e ha per ogni servizio
  contratto, firma e incasso: Home Book `hb_invio/hb_firma/hb_pagato` (rata `hb`), varianti `var_acc_invio/var_accordo/var_pagato`
  (rata `varianti`, `pagTr(k,c)`). Il contratto arredi resta sempre a parte.
  Documenti (titolare 16/12/2026, sostituisce 03/12): i passaggi Home Book chiedono **CONTRATTO HOME BOOK** / **FIRMATO**
  (cartella 00_INCARICO); le varianti CONTRATTO VARIANTI / FIRMATO, con incarico unico o separati. Caricando un documento con il tipo scelto in Documenti
  si spunta da solo il passaggio che lo chiede (`uploadDocs`).
- **DWG nel privato**: spesso non c'è sviluppatore né impresa. Fonte da scegliere: cliente, architetto
  del cliente, impresa, studio di progettazione, oppure **non esiste → rilievo dello stato di fatto**.
- **Punti d'incontro flessibili** (brief, presentazione, sopralluogo): insieme di default se entrambi
  i binari sono attivi, ma sempre separabili. Mai rigidi.
- Lo schema impianti dipende dal layout arredo, ma alcune richieste sono sganciate (es. presa
  aspirapolvere): **avviso, non blocco**.
- **Responsabili**: ognuno fa il suo binario (non tutto al capo commessa); assegnazione automatica
  per binario, sempre modificabile anche per singolo passaggio.
- **Preventivo di montaggio** (deciso il 25/11/2026): si chiede alla squadra **solo quando il cliente ha detto sì
  all'offerta arredi senza modifiche** (`accetta`) → primo passaggio della fase Contratto arredi (`log_prev`, entro 2 gg),
  la squadra risponde entro 5 gg (`log_off`, attesa esterna con sollecito), poi offerta con montaggio e firma (`firma` dopo `log_off`).
- I controlli automatici restano visibili: non perdere mai il controllo della commessa.
- Pagamenti come **una riga per rata**: da provare e far validare al titolare.
- **Varianti, tre situazioni**: A privato senza cantiere (paga il cliente); B cliente in un cantiere
  (paga cliente o sviluppatore); C cantiere con accordo quadro (impianti elettrico/idrico, architettonico = modifica pareti,
  finiture di capitolato: pavimenti, rivestimenti, sanitari, rubinetterie; extra capitolato: rubinetterie
  o pavimenti diversi/superiori, pagatore cliente/sviluppatore/ripartito, eventuale fee proprietà per monitoraggio
  cantiere) → **C va disegnata a parte**, con la parte B2B.

### Pianta di massima: privato con varianti e arredi (titolare 04/12/2026, primo uso OIKOS 88P)
- Dopo il brief fatto insieme (Alberto tecnico, Matteo arredo in pianta, solo ingombri) c'è un passaggio comune prima del progetto arredi
  (`conPianta`, `c.pianta`, `WF_VAR_PIANTA`; fase "Brief e pianta di massima"): chi segue le varianti **aggiorna il DWG (muri, porte, idrico)**
  e scrive la **data di consegna** (`pe_dwg`, `c.peDwg`) → chi fa l'arredo vede il to-do del **layout arredo di massima** da quella data
  (`pe_layout`) → **presentazione insieme al cliente** di architettonico + idrico + arredo di massima (`pe_pres`) → **il cliente conferma** (`pe_ok`)
  → in parallelo progetto **elettrico** tenendo conto degli arredi (`imp_prog`, poi presentazione, firma, invio al cantiere come prima) e
  **progettazione arredi** vera. L'elettrico si discute dopo il layout, non nella prima call.
- Binario arredi (titolare 04/12/2026): call fatta → note emerse o resoconto Fireflies (`incontro`; budget facoltativo) → aspetta il DWG →
  layout (`pe_layout`) → **fissa la nuova call** con il cliente (`pe_app`) → presentazione insieme → se il cliente chiede **modifiche**
  ("Passa le modifiche", `formModPianta`: architettonico e idrico a chi segue le varianti, arredo a chi fa l'arredo, o tutte e due; to-do con `t.pe`)
  → fatte tutte, to-do "ripresenta" (`pe_ripres`, call o mail) → **conferma e firma** del cliente in call o per mail (`pe_ok`, documento
  PIANTA DI MASSIMA FIRMATA). Poi chi fa l'arredo esce di scena e chi segue le varianti fa l'elettrico con i clienti; chi fa l'arredo fissa un
  **incontro dedicato all'arredo** (fase `incarredo`: `ba_app` fissa, `ba_inc` fatto con note `c.noteArredo` su budget, finiture, materiali,
  tessuti, `budget`) e solo dopo progetta e preventiva gli arredi. Il budget non si chiede più nella prima call.
- **Note e appunti** (titolare 04/12/2026): sotto il brief arredo (`incontro`, `noteRaccolta`), il brief varianti (`var_richieste`, `noteVarianti`)
  e l'incontro arredo (`ba_inc`, `noteArredo`) ci sono note, "Importa dal resoconto Fireflies" (nel campo giusto, `ffCampo`) e **"Foto degli
  appunti"** dal telefono (`caricaAppunti`: ridotta a 1600 px, tipo APPUNTI BRIEF, `f.appunti` = passaggio, copia su OneDrive in 02_BRIEF).
  "Trasforma in testo" chiede a Claude di trascriverla nelle note (capability `sample` con immagini, `appuntiTesto`); se non si può resta la foto.
  La versione ufficiale dichiara quindi anche `sample: {images: true}`.
- Si decide una volta per commessa (`piantaDecidi`): sì se è ancora al brief, le commesse già oltre restano come prima.

### Rilievo
- Si fa solo quando la casa è **rilevabile**: lo conferma l'impresa o l'architetto del cliente (a volte il
  cliente o la direzione lavori). Passaggio `ril_pronto` + riquadro "Casa rilevabile" (`c.rilevabile`:
  chi, referente, data, confermata, sollecito, storico). Finché non è confermato c'è un to-do di sollecito;
  "Rispondi al cliente" prepara la mail su quando si fa il rilievo. Con le varianti e il sopralluogo
  insieme, "cantiere pronto" (`var_pronto`) e casa rilevabile si spuntano a vicenda.
- **Fase Rilievo** (titolare 04/12/2026; il rilievo serve all'arredo e sta nel binario arredo): tre scelte in cima (`rilStato` = `c.rilievo`,
  `rilievoMode`), ognuna con i suoi passaggi (`RILIEVO_STEPS`), niente di più articolato:
  **Non rilevabile** (`attesa`, di base): `ril_rich` data indicativa del possibile rilievo (campo data sulla riga, `rilData`; si può scrivere già
  creando la commessa, campo "Data indicativa del rilievo") → `ril_pronto` "Conferma la data del rilievo" (to-do da **2 gg prima**, titolare 16/12/2026; "È confermata" e "Slitta" solo nel
  riquadro Adesso, sulla riga nessun pulsante) → `ril_app` fissa il giorno in cui vai a fare il rilievo (appuntamento, "Cambia la data") →
  `ril_uscita` rilievo fatto, caricalo. **Casa rilevabile**: subito `ril_app` (to-do da quando si sceglie, `c.rilievoDal`) → `ril_uscita`.
  **Procedura speciale**: i passaggi della procedura speciale.
  **Azioni solo sulla riga del passaggio** (titolare 16/12/2026: tolto il riquadro "Adesso" in cima, `rilAdesso` vuoto, era un doppione):
  `ril_rich` "Scrivi la data indicativa"; `ril_pronto` "rilevabile dal X?" + "È confermata" + "Slitta: nuova data"; `ril_app` "Fissa l'uscita";
  `ril_uscita` carica + **"Non era rilevabile"** (`A.rilNonRil`, dopo che il rilievo è fissato): siamo andati ma non si poteva rilevare → nuova data
  indicativa, si tolgono conferma, giorno fissato (anche dall'Agenda) e rinvio, si riparte dalla conferma. Sulle righe già fatte niente pulsanti;
  con il sopralluogo insieme alle varianti `var_pronto` non rispunta `ril_pronto` se la data è da confermare. Chi ha dato la data (impresa, cliente…) e la data del cantiere nel form `A.rilevabile`.
- **La rev. post rilievo nasce solo a rilievo fatto** (titolare 16/12/2026, `offRilievo`): prima di `ril_uscita` (tranne procedura speciale) il cruscotto non crea la copia dell'offerta firmata; "Nuova revisione" fa **sempre** una revisione normale, anche a rilievo fatto (titolare 17/12/2026: il cruscotto post-rilievo si apre solo con il suo pulsante, quando si decide); fino ad allora "Nuova revisione" fa una revisione normale (copia della precedente, storico tenuto: rev. 2, 3… quando il cliente chiede modifiche al progetto di massima). Poi viene la rev. post rilievo. Anche aprire il cruscotto post-rilievo prima del rilievo fatto non crea la copia (`vPostRil` mostra solo l'avviso, titolare 16/12/2026).
- **Listini nel cruscotto post-rilievo IVA esclusa** (titolare 18/12/2026): "Carica il listato pezzi" sulla voce (`aggRilievo`) legge con `leggiPdfProgetto` (poi `riassuntoListato`); se il totale è circa il 22% più di prima avvisa che sembra IVA inclusa; pulsante "Togli l'IVA (÷ 1,22)". Brand a listino IVA inclusa (Lema): come prima.
- **Montaggio fuori dal differenziale del rilievo** (titolare 18/12/2026): trasporto e montaggio prima del rilievo non erano quotati, quindi nel cruscotto post-rilievo non entrano nel differenziale (`rilServ`, `deltaRilievo`); il confronto (`rilTotHtml`, `rilParti`) mostra a parte listino e prezzo degli arredi, trasporto e montaggio ("si dice ora"), credito Home Book, totale; con il listino al cliente diverso anche "Listino vero degli arredi" (amministratore). Cifre IVA esclusa con sotto l'IVA inclusa; nella tabella delle voci "Δ listino" e "Δ prezzo cliente" (scontato) con ▲ arancione / ▼ verde (titolare 18/12/2026).
- **Voci che costano meno dopo il rilievo** (titolare 18/12/2026): nel cruscotto post-rilievo, in "Quanto chiedere al cliente", la scelta **"Solo gli aumenti"** (`rilModo` 'aumenti', `rilAumenti`): il cliente paga gli aumenti (e le voci nuove o tolte), le voci più economiche restano al prezzo firmato. Sulla riga più economica il listino "al cliente" resta quello di prima (`listinoCli`, `lcRil`) e una riga interna nascosta (`abbRil` + `nascosta`, fuori dall'offerta e dai totali mostrati) tiene il prezzo; costo e margine veri. Offerta senza prezzi sulle voci (tipi 2-5). La scelta "Quanto chiedere al cliente" si vede già mentre si scrivono i listini nuovi (titolare 18/12/2026).
- **Presenta l'offerta post rilievo** (titolare 21/12/2026, cruscotto post-rilievo › Offerta al cliente): il passaggio dice "Presenta l'offerta post rilievo: in call oppure via mail" con "Presentata in call" (`A.presOffRil`: data e note) o "Invia via mail" / "già inviata via mail"; fatto = `p.presOk` = {come call/mail, il, da}, riga verde "presentata in call il …" / "inviata via mail il …", con "togli" (`presOffRilNo`). Lo stato Inviato da solo non basta più a segnarlo fatto.
- **Fase Post rilievo** separata (titolare 04/12/2026, `postrilievo` dopo `rilievo`): riquadro "Cruscotto post-rilievo · rev. N" (`diffRilievoBox`)
  e i passaggi riprogetta/listini (`ril_adegua`), salva il cruscotto (`ril_diff`), offerta post-rilievo firmata (`ril_rifirma`); con procedura
  speciale sono facoltativi. Le commesse già oltre il rilievo scalano di una fase una volta sola (`migraPR`, `c.wfpr`, chiamata anche in `avanzaAuto`).
  Sopra resta la scelta (`rilStato`, `c.rilievo`): Casa rilevabile · Non rilevabile (`'attesa'`) · Procedura speciale (`'speciale'`).
- **Data master del cantiere** (25/11/2026): per i clienti di un cantiere (stessa sigla, `siglaCantiere`) la data in cui è
  rilevabile si registra una volta per tutto il cantiere (`S.rilCantiere[sigla]`, "Vale per: Tutto il cantiere") e scende
  su tutti gli appartamenti, anche quelli creati dopo (`rilDaMaster`). Un appartamento può avere una data propria
  (`c.rilevabile.proprio`, "Solo questo appartamento") e tornare alla data del cantiere. Il to-do "casa rilevabile?"
  non scade prima della data prevista. Primo uso: cantiere Blossom (rilevabile dal 10/01/2027).
  Vale solo per i clienti veri di un cantiere (`rilCant`: cantiere collegato, sigla del cantiere o almeno 2 commesse con la stessa sigla): un privato
  con il solo campo "cantiere" (indirizzo dei lavori) non vede nulla del cantiere nel rilievo (titolare 16/12/2026, Pedrali).

### Banca
- Estratto conto (PDF Banco BPM, CSV dell'home banking o **Excel .xlsx**: Banco BPM "Saldo e Movimenti" non dà il CSV) caricato
  in **Economia**, anche più file insieme → `movimentiDaFile` (`movimentiDaTesto` / `movimentiDaCsv` / `movimentiDaXlsx`, il .xls vecchio no) → `candidatiRata` (importo con/senza IVA o totale fattura, nome cliente, n. fattura) →
  `formBanca`: **propone, l'amministratore conferma** (mai incassi automatici). Movimenti in `S.banca`
  (abbinato / ignorato / da abbinare). Mai committare estratti conto o dati bancari veri.
- **Agente banca** (titolare 20/12/2026): il giro banca programmato (Claude in Chrome, vedi `gestionale/AGENTE-FATTURE.md` › Banca)
  scrive da solo le entrate in `c_banca` e abbina i bonifici sicuri (movimento `abbinato` + `fatturaIds`, `f.incasso`, rate `Incassata`);
  i dubbi restano "da abbinare" con un to-do al titolare. Sempre dubbio se lo stesso cliente ha più rate/fatture aperte con lo stesso importo e la causale non dice il numero. Segna anche i **pagamenti ai fornitori già usciti dal conto** (RiBa addebitate, bonifici: `pagati` sull'ordine o sulla fattura ricevuta, titolare 21/12/2026); i dubbi diventano to-do. La regola "mai incassi automatici" vale per il gestionale (`formBanca`), non per l'agente.
- **Riconciliazione fatture ↔ banca** (titolare 03/12/2026, Economia, `riconcilia`/`riconciliaPanel`): abbina fatture emesse e bonifici in entrata
  (stesso importo + nome o numero di fattura in causale; un bonifico per più fatture; una fattura in più bonifici; stesso nome con importo
  diverso = "da chiarire"). Mostra fatture non pagate con i giorni dall'emissione, bonifici senza fattura, incassate senza bonifico
  (compensazioni). "Controlla e conferma" segna incassate solo quelle spuntate (fattura, rate, movimento abbinato). Esclude le fatture annullate
  da nota di credito e quelle precedenti all'estratto conto caricato (45 gg prima del primo movimento).

### Fatture (Fattura SMART – Wolters Kluwer, sme.genya.it)
- Nessuna API pubblica: si caricano in **Economia → Fatture emesse → "Da Fattura SMART"** gli XML FatturaPA
  (anche firmati `.p7m`), l'export Excel/CSV (con lo stato SdI) → `caricaFattureSmart` → `formFattureSmart`.
- Emesse (`S.fatture`, cedente = P.IVA BTWN): cliente per CF/P.IVA (`clienteDaFattura`), rata proposta
  (`rateCandFatt`); confermando la rata passa a Fatturata con numero/data/`fatturaId`. Stato SdI scartata/
  mancata consegna/rifiutata → to-do all'amministratore (`avvisiSdi`).
- Ricevute (`S.fattureRic`): fornitore per P.IVA/nome, collegate a ordine o commessa (`ordiniCandFatt`);
  il costo reale entra in `costiCommessa`; se diverso dalla conferma d'ordine → to-do di verifica.
- **Verificato:** Fattura SMART NON accetta XML di fatture attive da inviare (l'import XML è solo storico,
  non va allo SdI). Quindi "Dati fattura" sulla rata (`formFatturaXml`) prepara i dati da copiare in
  Fattura SMART (Nuova fattura); l'XML si scarica solo come archivio. Fattura SMART importa anche
  anagrafiche clienti/fornitori/prodotti. Dentro il programma non c'è un canale per l'assistenza:
  la richiesta API a Wolters Kluwer va via mail (bozza in Outlook).
- Sempre: propone, l'amministratore conferma. Mai fatture vere nel repository (test con XML sintetici).
- **Incasso della fattura emessa** (titolare 02/12/2026): colonna "Incasso" nell'elenco Fatture emesse (`incassoFatt`): incassata se le rate
  collegate sono incassate, oppure segnata a mano con "Segna incassata" (`formIncassoFatt`, `f.incasso` = data, come: bonifico,
  **compensazione**, contanti, carta, altro conto; nota). Serve per i pagamenti senza bonifico abbinabile (es. MO1950 compensa le partite).
  Una fattura annullata da una nota di credito dello stesso cliente e importo (stesso anno, NC successiva) si vede "Annullata · nota di credito n." (`ncAnnulla`;
  una NC annulla una sola fattura, la più recente non incassata).
- **Carica fattura emessa dalla commessa** (titolare 03/12/2026, scheda Pagamenti, `formFatturaCommessa`): per le fatture fatte fuori dal
  gestionale. Legge XML/p7m/PDF, propone le rate per importo (una, o la somma di 2-3) o per descrizione delle righe (`trigDaDescr`: varianti,
  Home Book…), crea la rata se manca, segna la rata **Fatturata** (numero, data, `fatturaId`), spunta i passaggi di fattura e, se lasciato
  spuntato, contratto inviato e firmato. L'incasso resta da confermare a parte.
- **Amministrazione** (titolare 19/12/2026): la voce Economia si chiama **Amministrazione** ed è divisa in schede (`ammTab`, `#/economia/<scheda>`):
  Panoramica · **Da fatturare · Fattura SMART** · Incassi · Pagamenti ai fornitori · Fatture emesse · Banca. Nelle commesse i pagamenti
  restano come passaggi del workflow; la gestione operativa è qui.
- **Coda Fattura SMART** (titolare 19/12/2026, `r.fs`, `codaFsPanel`, `FS_ST`): "Prepara fattura" sulla rata (`formFatturaXml(r,true)`,
  controlla CF/P.IVA, indirizzo, codice destinatario o PEC, importi) → `coda` → **Claude nel browser** crea la **bozza** in Fattura SMART
  e la bozza della mail al cliente con il PDF di Fattura SMART → `bozza` → "Ho mandato la mail" → `cliente` → dopo **5 giorni** (`FS_GG`,
  modificabile) promemoria → "Ok, invia allo SdI" → `sdi` → Claude invia → `inviata` (rata Fatturata). "Annulla la bozza" prima dello SdI
  → `annulla` → Claude la cancella → `annullata`: **nessuna nota di credito**. Mai invio allo SdI senza l'ok. Protocollo dell'agente:
  `gestionale/AGENTE-FATTURE.md` (anche giro settimanale: import, confronto, proforma e RiBa dalla posta).
- **Ritardi delle rate** (titolare 19/12/2026, `rataScad`): due cose diverse. **Fattura in ritardo** = rata Prevista con la data passata
  e non ancora in coda Fattura SMART (dovevi emettere la fattura). **Pagamento scaduto** = fattura emessa, scadenza (data della rata o
  vista fattura dalla data fattura) + **5 giorni di tolleranza** (`INC_TOLL`, `S.azienda.incToll`) per vedere il bonifico in banca.
  Etichette "Da emettere · in ritardo" / "Pagamento scaduto", avvisi separati, filtri "Fatture in ritardo" e "Pagamenti scaduti" in Incassi.
  "Scaduto" parla sempre del gestionale, non di Fattura SMART.
- **Nomi delle rate** (titolare 19/12/2026, ripensamento dello stesso giorno): piano privati **Acconto alla firma · Acconto all'ordine · Saldo**
  (20/40/40); Home Book e varianti **tutto alla firma**. I nomi "Acconto 1/2" (usati un giorno) tornano da soli ai nomi di sempre (`RATA_NOMI`, `nomeRata`).
- **Sollecito dei pagamenti scaduti**: l'agente controlla la banca; se il bonifico c'è crea il to-do "conferma l'incasso", se no prepara la
  **bozza** della mail di sollecito in Outlook. La mail la manda il titolare.
- **Documenti dalla posta** (titolare 19/12/2026; **OneDrive non si tocca**, le cartelle saranno un lavoro a parte): l'agente legge la posta
  a ogni giro e carica fatture, conferme d'ordine, ordini, proforma, RiBa, preventivi di montaggio nell'**archivio file del gestionale**
  (capability `assets`, `{upload:"interact"}`) con una riga in `S.arrivi` (`c_arrivi`). Se è sicuro del cliente (`a.sicura`) il documento va da
  solo nei Documenti della commessa (`arriviAuto`, file con `asset`/`assetUrl`, "archivio condiviso"); altrimenti in Amministrazione ›
  **Dalla posta** (`arriviPanel`): Vedi (anteprima), Assegna (commessa + tipo), Scarta, Cambia. Avviso all'amministratore finché ce ne sono.
  **RiBa e insoluti dei fornitori** (titolare 19/12/2026, oggi Cubo Design per Binova e Miton): l'avviso degli effetti emessi (`AVVISO RIBA`,
  `a.effetti`) e la lettera di insoluto (`INSOLUTO`, `a.importo`, `a.iban`) non sono di una commessa (`arrAmm`, stato `amministrazione`):
  riquadro a parte in Dalla posta; avvisi "RiBa … il …" 7 giorni prima e "Insoluto … da pagare" (ordini e consegne bloccati, premi a rischio)
  finché non si segna "Pagato" (`a.pagato`). Il bonifico lo fa il titolare.
- **Bozza o proforma** in Fattura SMART: il numero della fattura nasce solo all'invio allo SdI; al primo giro l'agente verifica le due strade
  e il titolare sceglie (`AGENTE-FATTURE.md`). Giri dell'agente: coda e posta a inizio e fine di ogni giorno lavorativo; banca ogni 3 giorni
  dopo le 10:00. Restano sempre al titolare: invio allo SdI, mail ai clienti, pagamenti, conferma degli incassi.
  Nel giro della banca l'agente legge anche le **RiBa passive** in scadenza dall'home banking e le confronta con i pagamenti ai fornitori
  del gestionale (to-do se mancano fatture, importi diversi o scadenza entro 7 giorni); mai autorizzarle o pagarle.
- **Cosa succede sui pagamenti quando si ordina** (titolare 19/12/2026, `previsioneOrdine`, `previsioneHtml`, `previsionePanel`): nella finestra
  "Invia ordine" il riquadro con i termini (dell'ordine o della scheda del brand), quando arriva la fattura (alla spedizione, o proforma/acconto
  prima), RiBa (addebito automatico, provvista sul conto, avviso degli effetti per mail) e le scadenze stimate. In Amministrazione › Pagamenti ai
  fornitori la **Previsione dei prossimi mesi** (uscite ai fornitori, di cui RiBa e stime, entrate dalle rate, differenza) e le **fatture dei
  fornitori in arrivo** (ordini inviati senza fattura). Avviso all'amministratore per gli ordini inviati senza termini di pagamento.
- **Pagamenti ai fornitori nella commessa** (titolare 21/12/2026, `fornPagCommessa`): nella scheda Pagamenti, sotto le rate del cliente, il riquadro con le scadenze ai fornitori della commessa (da ordini e fatture, stessi pulsanti Pagato/Addebitata di Amministrazione), il confronto incassato dal cliente / pagato / da pagare (IVA inclusa), l'avviso se entro 30 giorni paghi più di quanto hai incassato e gli ordini senza termini di pagamento.
- **Conto con il rivenditore** (titolare 21/12/2026, MO1950, sostituisce la fattura a vista per ogni documento): il rivenditore vede i suoi clienti e progetta, la consulente passa l'ordine a Cubo e fattura a BTWN la consulenza a fine mese (a ore, una riga per lavoro con il nome del cliente), Cubo fattura la merce a BTWN, BTWN rifattura tutto al costo **quando decide** (per ora nessun guadagno: accordo con MO). In Amministrazione › Pagamenti ai fornitori il riquadro "Conto con MO1950" (`serviceRivPanel`, `vociRiv`): voci da fatture del brand collegate (`f.service`), righe della consulente (`f.righeDest[i]='r:MO1950'`) e voci a mano (`S.contoRiv`: merce, consulenza, gestione ordine, altro, es. ripristino del pittore; `attesa` = riga di una fattura della consulente non ancora caricata, si sostituisce da sola, `sost`). "Prepara fattura a MO1950" (`rivFattPrep`, `S.rivFatt`: voci spuntate, + IVA 22%, riepilogo da copiare in Fattura SMART e da mandare come conteggio) → numero e data → "Incassata" confermata a mano. Niente più avviso "fattura da emettere" per ogni fattura; resta "non ha ancora pagato" 5 giorni prima della RiBa del brand.
  **Fattura del brand con righe di altri lavori** (titolare 21/12/2026, es. Cubo 10370: cucina SOFFREDINI di MO + carter di un lavoro BTWN): la fattura resta nel conto (`f.service`) e le righe assegnate a una commessa o a BTWN (`righeDest`) si tolgono dall'importo da rifatturare (`vociRiv`).
  **Fattura della consulente divisa per righe** (`ricRighe`, "Dividi per righe" sulle fatture dei fornitori con più righe): ogni riga va su una commessa (costo della commessa, in `costiCommessa`), nel conto MO1950 o nei costi di BTWN (bollo, arrotondamento); proposta dal nome del cliente nella riga (`propRiga`, `commessaDaTesto`), da controllare.
  **Omaggio in garanzia** (`OMAGGIO_RE`: "cessione gratuita", "senza rivalsa", "Omaggio Assistenza"; PDF e XML): `f.omaggio`, niente IVA, nessuna scadenza, nessun costo sulla commessa, niente da rifatturare. Per un cliente del rivenditore è un **ticket di assistenza** (`S.rivTicket`, sezione "Assistenze in garanzia" del conto: BTWN apre il ticket sul portale Cubo, "+ Ticket" con cliente e riferimento MOC…; collegando l'omaggio al conto, `rivTicketDaOmaggio` lo passa a "ricambio arrivato" e l'avviso dice di avvisare MO1950 e chiudere il ticket; ticket aperto da 15 giorni = sollecita). Il cliente finale si legge dalla riga "Ordine … - NOME" (`f.cliFin`).
- **Fatture dei fornitori** (02/12/2026): riquadro sempre visibile in Economia con "Carica fattura fornitore (PDF o XML)". Il PDF
  (es. Cubo Design / Binova) si legge con `fatturaDaPdf` (numero, data, fornitore, totale, IVA, scadenze "gg.mm.aaaa RB importo",
  "Riferimento"); l'XML con `fattureDaXmlFull` (scadenze con `MP_MODO`, MP12 = RiBa). Le scadenze delle fatture non legate a un ordine
  entrano in "Pagamenti da fare ai fornitori" (`scadenzeFattRic`, "Addebitata" = `pagatoFR`).
- **Service per rivenditore** (titolare 02/12/2026): merce comprata con il nostro sconto per un rivenditore (oggi **MO1950**, `rivService`)
  e **rifatturata solo al costo, a vista fattura**. Collegando la fattura del fornitore a "Service per rivenditore" nasce il riaddebito
  (`f.service`, `f.riaddebito`: Da fatturare → "Dati fattura" da copiare in Fattura SMART + numero/data → Fatturata → "Incassata" confermata a mano).
  Dal 21/12/2026 sostituito dal **Conto con il rivenditore** (sopra): le voci si rifatturano insieme quando decide il titolare; resta l'avviso
  del rivenditore che non ha pagato a 5 giorni da una RiBa. Non entra nei costi o margini delle commesse.

### Costi di BTWN e conto economico (titolare 03/12/2026)
- Obiettivo: capire quanto costa BTWN rispetto a quanto guadagna (oggi il margine è solo quello delle commesse).
- Categorie (`CAT_COSTI`, `GRUPPO_COSTO`): **costi diretti** (merce per commesse, montaggio e trasporti, collaboratori sui lavori, service
  rivenditore) · **spese generali** (software e telefonia, auto e spostamenti, ufficio e consumi, affitto e utenze, consulenze, marketing,
  banca e assicurazioni, altre) · **personale** (collaboratori fissi = i 2 collaboratori a partita IVA; stipendi e contributi; compenso
  titolare: oggi il titolare non prende compenso).
- **Una categoria per fornitore** (`S.catForn`, chiave P.IVA o nome; "Categorie dei fornitori" `classForn` propone dal nome con `catSuggerita`),
  vale anche per le fatture future; una singola fattura si cambia dall'elenco (`f.cat`). `catCosto(f)`.
- **Costi fissi senza fattura** (`S.costiFissi`: descrizione, categoria, € al mese, dal/al) contano nei mesi già passati.
- **Riquadri di Economia** (titolare 04/12/2026): **Lavoro potenziale** (valore delle commesse attive/sospese/chiuse; Design Pack = tutti i pack
  se aderiscono tutti, convertiti IVA esclusa) · **Fatturato** · **Da fatturare** · **Incassato** · **Da incassare**, tutto + IVA, con
  potenziale = fatturato + da fatturare e fatturato = incassato + da incassare. Nella tabella "Per commessa" la colonna si chiama Potenziale.
  La tabella "Per commessa" scorre con barra propria e intestazione fissa e ha i filtri (`ui.ecoFil`): Tutte · Fatture da incassare ·
  Scadute · Da fatturare · Tutto incassato, con il totale del filtro.
  Accanto, menu **cantiere** (`ui.ecoCant`: un cantiere convenzionato/AQ via `cantiereDi`, es. solo THE GREEN ONE con la fee della proprietà,
  oppure "Senza cantiere") e ricerca per commessa o cliente (`ui.ecoQ`); si combinano con i filtri (titolare 04/12/2026).
- **Conto economico BTWN** in Economia (`contoEconomicoPanel`, solo amministratore): fatturato − costi diretti = margine lordo − spese
  generali − personale = risultato; mese per mese, per categoria, punto di pareggio (costi fissi medi ÷ % di margine lordo).
- **Margine per tipo di lavoro** (titolare 03/12/2026, arredi e servizi separati): ogni fattura emessa ha un tipo (`TIPI_RICAVO`: Arredi,
  Varianti, Home Book e progettazione, Accordi con i brand, Altri servizi) riconosciuto dalla descrizione (`tipoRicavo`), cambiabile
  dall'elenco Fatture emesse (`f.tipoRicavo`). Agli arredi vanno merce e montaggi; ai servizi i collaboratori sui lavori in proporzione.
  **Margine per commessa**: fatturato dalle rate fatturate della commessa (una fattura divisa tra più commesse, es. un voucher dello
  sviluppatore, conta per la sua parte), altrimenti dalle fatture collegate; costi = fatture dei fornitori collegate.
- **Clienti storici di un cantiere convenzionato** (titolare 03/12/2026): commesse "COGNOME · CANTIERE unità" collegate al cantiere, con il
  rivenditore partner (margine 50/50); chiuse (fase Finito, rate = fatture emesse incassate, costi = fatture del partner) oppure aperte
  (prima la cucina, poi il resto degli arredi).
- Le fatture dei fornitori di spese generali/personale non sono "da collegare". Le scadenze già passate quando la fattura è stata caricata
  (storico) si considerano pagate (`caricataIl`, `f.caricata`): non finiscono in "Da guardare".

### To-do ripetuti
- "+ To-do" → "Ripeti" ogni settimana (giorno) o ogni mese (1-28); modelli in `S.ricorrenti`, generati da
  `generaRicorrenti` all'apertura e nel promemoria del mattino (un to-do per occorrenza, `ricId`+`dataRic`).
  Gestione da "↻ Ripetuti" nella lista to-do. Di base (`S.ricDefault`): ogni **lunedì** all'amministratore
  "carica l'Excel delle fatture da Fattura SMART" e "carica il CSV della banca".

### File e cartelle
- Contratti del tronco (titolare 16/12/2026): **CONTRATTO HOME BOOK** e **CONTRATTO VARIANTI** (+ FIRMATO); il tipo CONTRATTO INCARICO non si usa più.
- Nomi dei documenti (`prefissoDoc`, deciso il 25/11/2026): privato **`COGNOME_TIPO`** (mai la città o la via
  dell'anagrafica); un privato con il solo campo "cantiere" (indirizzo dei lavori) resta COGNOME_TIPO (`rilCant`, titolare 16/12/2026); cliente di un cantiere **`SIGLA CANTIERE_UNITÀ_COGNOME_TIPO`** (`c.siglaCantiere`, `c.unitaApt`,
  nella sezione "Cantiere di provenienza" della commessa). B2B: codice commessa_TIPO.
- **Formato cartelle BTWN** (lavori nuovi, deciso il 24/11/2026), in SharePoint › General › LAVORO:
  cartella `VIA E CIVICO_COGNOME CLIENTE` (cantieri: `CANTIERE/APT_COGNOME`), sottocartelle `SP_SOTTO`:
  00_INCARICO · 01_DOCUMENTI CASA · 02_BRIEF · 03_PROGETTO (per brand) · 04_OFFERTA · 05_PRESENTAZIONI ·
  06_VARIANTI (solo con varianti) · 07_RILIEVO · 08_ORDINI (per brand) · 09_MONTAGGIO · 10_AMMINISTRAZIONE · _ARCHIVIO.
- Ogni documento caricato in un passaggio del workflow viene copiato da solo nella sottocartella giusta
  (`cartellaPerTipo` / `CARTELLA_DOC`, `spCopiaDoc`), con il nome standard. I lavori vecchi non si toccano:
  `ALIAS_CARTELLE` riconosce BRIEF, DWG, OFFERTA, CONFERME ORDINE, POST RILIEVO… Dentro Claude il caricamento
  è limitato a 1 MB: i file più grandi si trascinano a mano nella cartella indicata.
- Nell'interfaccia si dice **OneDrive** (non SharePoint): riquadro "Cartella del lavoro (OneDrive)". I file già nella
  cartella si portano nei Documenti con "+ Documenti" (`spDocAgg`: collegamento, nessuna copia, spunta il passaggio del tipo).
- **Scheda Documenti** (titolare 16/12/2026): in cima l'elenco dei file a tutta larghezza, una riga per file (nome cliccabile, tipo modificabile, data,
  **Dove**: OneDrive / solo qui con "Copia su OneDrive" `A.spCopiaFile` / non disponibile = file rimasto nel browser di chi l'ha caricato), poi i documenti mancanti, poi la cartella OneDrive. Clic sul nome = **si apre in visualizzazione** nella pagina (`A.vediDoc`: PDF con pdf.js, immagini), non si scarica; scaricare con l'icona accanto; i file su OneDrive si aprono su OneDrive.
- **Metti in ordine la cartella** (titolare 15/12/2026: cartelle e file organizzati e nominati correttamente sono la base). Aprendo la scheda
  Documenti di una commessa collegata il gestionale controlla la cartella del lavoro (`spScan`, `SP.scan`, riquadro `spScanBox`): **solo dentro
  la cartella della commessa** (principale + sottocartelle standard o con i nomi vecchi `ALIAS_CARTELLE`; un livello in più per 03_PROGETTO e
  08_ORDINI per brand; `_ARCHIVIO` e cartelle sconosciute non si toccano). Trova le sottocartelle mancanti e i file nuovi (non collegati, non
  già visti `c.sp.visti`; quelli caricati dal gestionale si riconoscono dal nome). "Metti in ordine" (`spOrdineForm`): per ogni file il tipo
  proposto dal nome e dalla cartella (`spIndovina`), modificabile, oppure "decido dopo" / "non è un documento del lavoro" / "collegalo col suo
  nome"; con Conferma (`spOrdineEsegui`) crea le sottocartelle, **rinomina** col nome standard (`nomeDoc`, + brand se nella sottocartella del
  brand, " 2" se il nome c'è già) e **sposta** nella sottocartella giusta (`sharepoint_rename_item`, `sharepoint_move_item`), collega ai
  Documenti (`daOneDrive`) e spunta i passaggi del tipo (`spPassiDi`). Mai rate. Le fatture tengono il loro nome dopo il tipo (COGNOME_FATTURA_nome originale).
- **Lettura del contenuto da OneDrive** (titolare 15/12/2026): `read_resource` sul file (`file:///driveId/id`) dà il testo di PDF, Word, Excel, XML
  senza scaricarlo (niente limite di 1 MB). Dopo "Metti in ordine" la finestra "Documenti da leggere" (`spLeggiForm`); poi "Leggi"/"Rileggi" sui
  documenti OneDrive in Documenti (`spLeggi`, tipi `SP_LEGGIBILI`): **conferma d'ordine** → `caricaConferma(c,ordine,…,{txt,doc})` sull'ordine del
  brand nel nome (`o.confermaSpUrl`, `confermaFileId='sp:'+id`); **fattura** (tipo FATTURA) → XML o PDF noto con `caricaFattureSmart` (la ricevuta si
  collega alla commessa, `SP.legaComm`), altrimenti finestra con i dati letti (`leggiUnaFattura`) salvata tra le fatture dei fornitori della commessa;
  **fattura di segnalazione** → finestra "Fattura ricevuta" già compilata. Sempre da controllare prima di salvare, mai incassi. I `.p7m` si caricano a mano.
- **Controllo di tutte le cartelle** (Panoramica, riquadro "Cartelle OneDrive", `spTuttePanel`): commesse collegate attive (o chiuse con soldi aperti),
  file nuovi da sistemare con "Metti in ordine", sottocartelle mancanti e cartelle non lette a tendina. Parte da solo una volta al giorno alla prima
  apertura della Panoramica (`spControlloMattino`, chiave `btwn-spcheck-<utente>`) e a mano con "Controlla OneDrive" (`spControllaTutte`).

## Pubblicare il gestionale in un nuovo account (es. Claude Team BTWN)

1. Nell'account vecchio, dalla versione **ufficiale**: "Esporta backup" (file JSON, resta al titolare: mai nel repo).
2. `python3 gestionale/tools/build_artifact.py <cartella>` → crea `ufficiale/index.html` e `prova/index.html`
   (pdf.js incorporato, immagini, nessun dato).
3. Pubblica `ufficiale/index.html` (+ `img/`) come artifact "BTWN · Bussola – ufficiale" e dichiara le capability:
   - `db` con regola `{path:"", read:"interact", write:"interact"}` (archivio condiviso del team);
   - connettori **Microsoft 365** (outlook_create_draft, outlook_send_mail, outlook_email_search,
     outlook_create_event, outlook_calendar_search, get_me, read_resource, sharepoint_folder_search,
     sharepoint_create_folder, sharepoint_upload_file, sharepoint_rename_item, sharepoint_move_item,
     outlook_find_available_time, outlook_update_event, outlook_delete_event) e **Fireflies** (fireflies_get_transcripts);
   - `sample` con `images: true`;
   - download di file.
   Poi la versione **prova** allo stesso modo, senza `db`.
4. Il titolare apre l'ufficiale, fa "Importa backup" e la condivide con l'organizzazione (lo fa lui dal menu
   di condivisione). Ognuno collega il proprio Microsoft 365 in Impostazioni → Connettori.
5. Ricaricare nel nuovo account le skill (profilo BTWN, prontuari Lema/Flou/Gervasoni).

## Architettura (riferimento rapido)

- Stato globale `S` in `localStorage` (`btwn-bussola-v1`); file in IndexedDB (`putFile`, mappa `FILES`).
  Versione ufficiale: dati nell'archivio condiviso `claude.use('db')` (`cloudAvvio`).
- Migrazioni dati in `load()`: devono essere idempotenti (girano a ogni apertura).
- Form: `openForm({title,intro,fields,values,okLabel,onSave})`; campo HTML libero = `{type:'html',html:...}`.
- Azioni: mappa `A{}` con `data-act`; i cambi con `data-change`. Nei dialog i click `data-act` sono
  ignorati: usa listener diretti.
- Workflow privato `WF_PRIVATO` (contatto, homebook, dwg, raccolta, progettazione, presentazione,
  esito, firma, impianti, rilievo, ordine, magazzino, consegna, verbale, ripristino, finito) +
  binario `WF_VAR_PRIV` (id `varianti`). B2B: `WF_B2B` (fasi `op_*`), servizi: `WF_SERVIZIO` (`sv_*`).
- Passaggi: `wfSteps`, `STEP_DOPO` (catena), `STEP_AZIONE` (pulsante), `STEP_PAG`, `STEP_DOC`,
  `autoPassi` (spunte automatiche da rate, documenti, ordini), `avanzaAuto`.
- Microsoft 365 (Outlook, calendario, Teams, SharePoint) e Fireflies via connettori di Claude (`m365(...)`).
- **Agenda + Outlook** (titolare 02/12/2026): l'Agenda mostra anche gli appuntamenti del calendario Outlook di chi è collegato
  (`caricaOutlook`, `outlook_calendar_search`, 60 giorni avanti o indietro), in grigio con l'etichetta "Outlook", solo lettura, non salvati
  nell'archivio; quelli già presenti nel gestionale (stesso giorno e titolo) non si ripetono. Interruttore "Mostra anche il mio calendario Outlook".

## Mac del titolare: Chrome + Claude (titolare 20/12/2026)

- Guida e testi delle attività in `gestionale/MAC-CLAUDE-CHROME.md`. Profilo Chrome **"Claude – lavoro"** con la mail di lavoro btwn.it
  (Gmail personale solo nel profilo personale; Safari per le ricerche personali); Claude in Chrome con l'account del Team BTWN. **I preferiti non si toccano.**
- Siti con "Consenti sempre" dopo l'accesso fatto dal titolare: Fattura SMART, Outlook/M365, claude.ai, GitHub, Fireflies, ClickUp, Lovable, home banking (solo lettura).
- Attività dell'app Claude (sezione **Pianificate**, create il 20/12/2026): "Agente fatture e posta BTWN (mattina)" lun–ven 8:40 e "(sera)" 18:10;
  "Banca BTWN" ogni giorno alle 10:20, con il giro vero solo ogni 3 giorni (file `ultimo-giro-banca.txt`). Profilo di lavoro riusato e rinominato.
- **Il Mac non si accende né lavora da solo prima che arrivi il titolare**: niente `pmset`, niente "tieni sveglio"; i giri saltati si recuperano alla riattivazione.

## Dove vive il gestionale (dal 24/11/2026)

- Il gestionale in uso è nell'account **Claude Team "Btwn"**: artifact "BTWN · Bussola – ufficiale" (archivio
  condiviso, Matteo e Alberto come Contributori) e "BTWN · Bussola – prova", pubblicati dalla sessione Team.
  Le modifiche si pubblicano **lì**. I vecchi artifact dell'account personale non si usano più.
- Importati nel Team: rubrica clienti (anche The Green One) e parametri/sconti dei brand. Le commesse si
  ricreano a mano. Cartella dei lavori collegata: SharePoint › General › LAVORO.
- Sessione "Programma delle fatture" (sul Mac del titolare, browser): ha esplorato Fattura SMART
  (vedi sezione Fatture). Struttura export Excel ridotto: intestazioni in riga 4, 20 colonne
  (Numero, Suffisso, Anno, Data, Tipo Documento, Soggetto, Codice Fiscale, Partita IVA, Imponibile, …,
  Totale, Ritenuta, Netto a pagare, Note piede, Stato, Stato esito).

## Da fare (prossimi passi)

- **Semplificazione** (titolare 11/12/2026: il gestionale è troppo frastagliato). Il workflow non può essere unico: BTWN fa lavori diversi con
  regole d'ingaggio diverse. Proposta: **modello di commessa** (Privato, Cliente di cantiere convenzionato, Acquirente AQ varianti, Proprietà AQ,
  B2B Design Pack, Servizi B2B, Fornitura semplice) → **accordo** (cantiere/accordo quadro, regole ereditate) → **commessa** (solo eccezioni); i
  modelli usano gli stessi blocchi di lavoro dentro 5 macro-fasi. Tappa 0 = mappa dei modelli (artifact "Mappa dei modelli di commessa"), da
  verificare con Matteo e Alberto prima di toccare il codice. Poi: scheda "Regole del gioco" + "Adesso" in cima alla commessa, cruscotto
  Oggi / Settimana / In attesa di altri, semafori soldi e documenti, modelli veri. Regola: ogni nuovo tipo di lavoro = nuovo modello fatto con
  i blocchi esistenti, mai passaggi aggiunti alle commesse degli altri.
  **Nomi dei modelli** (titolare 15/12/2026): A Privato · B Cliente da cantiere · C Privato in cantiere Varianti (TGO) · D Commessa B2B che ci
  incarica del servizio varianti (proprietà) · E B2B Design Pack · F Servizi B2B · G Fornitura arredi già scelti.
  **Gestione varianti cantiere** (titolare 15/12/2026): TGO è un cantiere, non una commessa. La scheda del cantiere è il contenitore: dati del
  cantiere, proprietà, impresa, referenti, accordo quadro, regole del gioco, documenti comuni (capitolato finiture ecc.), unità, futuri clienti.
  Le commesse dei clienti ereditano tutto. **Niente fee diversa per singolo cliente**: le regole si decidono all'inizio, nell'accordo.
  La **fee della proprietà resta in una commessa** (legata alle unità vendute e gestite da noi, pagata dalla proprietà: per noi è ricavo).
  Nuova commessa con il modello come prima domanda: approvata dal titolare (da preparare e far vedere prima di metterla in uso).
  **Nuova commessa = tipo di lavoro** (titolare 15/12/2026: "a noi arriva un lavoro, non un cliente"; il cliente può essere B2B, B2C o partire B2B e
  diventare B2C). Prima domanda della finestra (`MODELLI`, `c.modello`): A Privato · B Cliente da cantiere (convenzionato: si propongono i servizi) ·
  G Fornitura · D Gestione varianti cantiere (B2B: crea il cantiere con accordo quadro, `formCantiere(null,'aq')`) · E Leve commerciali con l'arredo
  (Design Pack o voucher) · F Servizi B2B (marketing, analisi, configuratore). **Niente modello C nella finestra**: i clienti di un cantiere AQ nascono
  dentro il lavoro D (scheda del cantiere "+ Cliente" `formClienteAQ`, o "Crea le commesse"), con le regole dell'accordo; poi Home Book e arredi si
  aggiungono nella stessa commessa come per un privato (`aqAttivaArredo`). Nella commessa del cliente AQ "Questa unità rende" (`aqRendeRiga`): fee del
  cliente + fee della proprietà (fatturata solo nella commessa della proprietà). Cliente da cantiere: nome "SIGLA UNITÀ · COGNOME" già alla creazione.
  **Scheda cantiere** (15/12/2026): Regole del gioco, "Proprietà, impresa e referenti" (`refCantPanel`), documenti comuni caricati nella cartella
  OneDrive del cantiere (`docCantPanel`, `cantSp`, 00_DOCUMENTI CANTIERE). Capitolato finiture: per ora PDF; più avanti selezionabile (report del configuratore).
  **Chi paga il Design Pack** (titolare 15/12/2026, `c.dpChiPaga`, `DP_CHI`, in `dpCalc`): tutto lo sviluppatore (pack nel prezzo della casa, quota =
  offerta) · una quota lo sviluppatore e il resto il cliente (di base, come Branda Castiglioni, `u.dpQuota`) · tutto il cliente (lo conferma o lo
  personalizza). In tutti i casi chi personalizza paga a BTWN la differenza di listino scontata. Voucher: es. 10k di listino regalati, venduti allo
  sviluppatore al 30% di sconto (paga 7k).
  **Importi sempre IVA esclusa** (titolare 15/12/2026, regola generale): a schermo la cifra + IVA, sotto in piccolo l'IVA inclusa.
  **Clienti e lavori** (titolare 14/12/2026, artifact "Clienti e lavori BTWN"): la commessa diventerà la cartella del cliente con dentro
  i **lavori** (Marketing e comunicazione, Home Book, Varianti, Arredi, Leve commerciali arredo, Fornitura semplice, Service), ognuno col suo
  percorso, contratto, rate e responsabile. **B2B = promotore** (sviluppatore, fondo, SGR, imprenditore): ci chiede marketing per il lancio
  (sito, render, materiale), varianti, leve commerciali con l'arredo (voucher, Design Pack a capitolato o in vendita) o ci segnala i clienti.
  Varianti in cantiere: chi paga, modalità, percentuali e **perimetro** (solo clienti fino agli esecutivi di cantiere, oppure anche la fase lavori
  fino al verbale come TGO) si decidono ogni volta nell'accordo quadro. **B2C, tre strade**: privato da cantiere (regole del cantiere: DWG dal
  cantiere, varianti se il cantiere non le offre, Home Book, arredo, capitolato finiture con il cliente), privato diretto (documenti da lui o dal
  suo architetto, Home Book scontato se compra l'arredo, progetto su carta, rilievo quando rilevabile, offerta finale), privato da architetto o
  segnalatore (parliamo con architetto e cliente, firma e acquisto sempre del cliente; impianti della casa all'architetto, noi solo quelli per
  l'arredo, dati dopo firma di progetto + preventivo arredi e incasso della prima fattura).
  **Fee di segnalazione** (architetto, segnalatore, anche cantiere): percentuale sugli **arredi** che riduce il nostro margine (per tenere il
  margine obiettivo non si fa quello sconto al cliente: offerta = costo ÷ (1 − margine − fee)); si paga **a fine lavori, con tutto incassato**,
  contro la **fattura di segnalazione** ricevuta, ed entra nei costi della commessa. Ancora da realizzare nel gestionale.
  **Marketing e comunicazione** (render, sito, materiale per il lancio): lo produce una società esterna nostra; noi analizziamo il lavoro, riceviamo
  il materiale, facciamo il brief, prendiamo il suo preventivo e lo rifacciamo su carta BTWN con un **mark-up** → firma del cliente → produzione con
  revisioni (2-3 giri) → consegne. Pagamento **a fasi** (es. 60% alla firma e 40% alla consegna, oppure 40/30/30); il fornitore lo paghiamo a fasi.
  **Voucher** (leva commerciale): buono da X € a listino merce, trasporto e montaggio esclusi; il promotore lo compra da noi scontato e lo regala
  all'acquirente, oppure ne paga una parte e l'acquirente il resto (es. 5k + 5k = buono da 10k a listino).
  **Brand partner**: i brand con gli accordi vecchi pagano una fee a BTWN per essere partner, regolata dal loro accordo quadro (con sconti dedicati e
  termini); ai nuovi oggi non si chiede. Chi segue (per ora): titolare capo commessa, Matteo arredi, Alberto varianti, TGO ad Alberto.
  Accordo di partnership tipo (uno per brand, contenuti riservati: mai nel repo): durata 1 anno con rinnovo automatico e disdetta 6 mesi prima;
  corrispettivo annuale fatturato alla firma e a ogni rinnovo; sconto standard e sconto per campioni/showroom/Project House; listino bloccato
  alla firma dell'accordo quadro B2B e del progetto del cliente; RiBa con fido; premi a fatturato da verificare entro il 31/03. Proposta: sezione
  "Accordo" nella scheda del brand, non una commessa. Marketing: lo segue il titolare, mark-up deciso ogni volta. Voucher: trasporto e
  montaggio a carico dell'acquirente, nel preventivo con la cifra data dalla squadra di montaggio. **Service** = trasporto e montaggio per chi
  compra arredi (privati, acquirenti in cantiere, Design Pack), non legato al rivenditore: a vista fattura, **al costo oppure con un mark-up deciso caso per caso** (titolare 14/12/2026).
  **Rivenditore partner** (titolare 14/12/2026, es. Bellosi, MO1950): partner interno, non cliente. Da lui compriamo la merce dei brand che
  non sono nostri partner (es. cucine Veneta Cucine con Bellosi) con il suo sconto d'acquisto (il progetto lo fa lui: dal suo listino e sconto
  dedicato si ricava il costo) e il servizio di trasporto e montaggio, che rivendiamo al cliente. Gli paghiamo costo merce + costo trasporto e
  montaggio + una parte del margine del lavoro (finora 50%). Resta anche il caso inverso con MO1950 (merce comprata col nostro sconto e
  rifatturata a lui, "Service per rivenditore" in Economia): per ora si fa ancora (titolare 14/12/2026).
  **Fatto nel gestionale (14/12/2026)**: nel preventivo "Rivenditore partner" + quota (`quotaRiv`, 50%) che vale di base sul margine di **tutto
  il lavoro** (merce, non il montaggio); si può scegliere "solo la merce comprata da lui" (`quotaRivSu='sua'`, anche nella commessa). Righe con
  "Chi acquista" = Rivenditore (`acquista:'Partner'`) → **ordine al rivenditore** (`ordK`/`ordOk`: fornitore = rivenditore, `o.viaRiv`, nota con i
  brand) con la sua **conferma d'ordine** da caricare e verificare come gli altri ordini. Il suo progetto arriva come PDF con disegni e listato pezzi:
  "Importa → Listato pezzi" con "Merce comprata tramite il rivenditore" e lo sconto d'acquisto su quella merce (`scRiv`, vuoto = scheda del brand,
  sconto "tramite rivenditore"). Merce e montaggio si pagano sulle sue fatture man mano: nel Conto rivenditore "Sue fatture ricevute" vs da pagare.
  **Decisioni del 14/12/2026** (artifact "Percorsi dei lavori BTWN": partenza comune + lavori affiancati, ognuno in 4 tappe: accordo e soldi,
  preparazione, esecuzione, chiusura): **rate per lavoro**, viste insieme in Pagamenti, schema definito per tipo di lavoro; **Service** = blocco
  dentro Arredi e Fornitura semplice; **ordine di lavoro**: struttura (con interruttore per tornare indietro e **primo filtro B2B o B2C**) →
  Varianti → Arredi e Home Book → Marketing, Voucher, Partnership brand. **TGO ≠ Blossom**: in TGO la proprietà ci incarica delle varianti dei
  suoi clienti (niente arredo né Home Book; l'arredo solo per le prese; Home Book e arredi eventualmente proposti dopo da noi, e si aggiungono
  alla commessa); in Blossom/OIKOS la proprietà segnala il cliente e lui sceglie varianti, Home Book e arredi.
  **Il gestionale è la base di lavoro** (titolare 14/12/2026): si sta lì la maggior parte del tempo e si esce verso gli altri programmi;
  agenda, memo, scadenze e attività devono stare dentro, con le cose scadute ben in vista. Fasi del cliente arredo B2C ipotizzate dal titolare
  (da decidere): contatto, raccolta osservazioni, progetto, preventivo, offerta, contratto accettato, rilievo, ordine merce, consegna.
  **Soldi del privato** (titolare 14/12/2026, già così nel codice: `privati` 20/40/40, `TRIG_STEP`): 1) servizi scelti (varianti e/o Home Book) →
  contratto → firma → fattura → incasso; 2) progetto → il cliente firma il **preventivo di massima** e paga l'**acconto 20%**; 3) rilievo →
  riprogettazione → nuova offerta firmata → fattura prima dell'ordine (40%) → ordine; 4) merce in magazzino → fattura di **saldo**, incassato
  **prima che la merce esca dal magazzino** → montaggio. **Impianti per l'arredo** del cliente: si danno all'impresa dal progetto firmato col
  preventivo di massima, **prima del rilievo** (al rilievo si rilevano pareti e impianti fatti). Diverso dagli impianti di un cantiere AQ (TGO):
  servono all'impresa per tutte le unità, anche senza progetto arredo; stanno nel lavoro Varianti.
  **Acconto 20%** (titolare 14/12/2026): serve a vincolare il cliente e anticipare la cassa, **resta sempre a BTWN**; è il 20% del totale definitivo
  post rilievo: la rata prima dell'ordine = 60% del nuovo totale − acconto già pagato, saldo = 40% del nuovo totale (`rateCommessa`: una rata già
  tutta fatturata passa la differenza alla rata dopo, `riporto`; niente "(integrazione)" tranne sull'ultima). **Impianti per l'arredo**: progetto di massima → il cliente
  lo firma → paga l'acconto → escono gli impianti (impianti al centro delle basi: c'è margine se poi la cucina cambia un poco); la data la dà l'impresa ("entro quando servono
  all'impresa", da lì il promemoria). Fasi arredo B2C proposte il 14/12: Contatto · Contratti dei servizi · Brief e documenti · Progetto e preventivo ·
  Offerta di massima (firma + 20%) · Impianti per l'arredo · Rilievo e offerta definitiva (40%) · Ordine merce · Saldo e consegna · Chiusura.
  Verifica sulle 113 commesse (11/12/2026): le regole d'ingaggio iniziali sono 5 (servizi + chi fa il progetto, contratti, accordo sopra,
  fonte dei documenti, chi paga — quest'ultima comanda i soldi, non i passaggi); spiegano 90 percorsi su 113. Le altre differenze sono scelte prese
  durante il lavoro (esito del primo incontro AQ, difetti nel verbale, pianta di massima): restano dentro il loro blocco, non si chiedono all'inizio.
- **Condizioni generali di vendita per casistica** (titolare 17/12 e 30/12/2026, FATTO 30/12; **tre versioni** dal 30/12: `capitolato` = cantiere con arredo a capitolato della proprietà, Design Pack e personalizzazioni, le modifiche al capitolato sono varianti regolate dalla proprietà; `cantiere` = cliente segnalato da un cantiere senza arredo a capitolato, compra tutto l'arredo da noi; `privato` = privato nella sua casa. `cgvAuto(c,p)`: `p.dp`/personalizzazione o `isDP`/`capFormula` → capitolato; cantiere → cantiere; altrimenti privato). In origine due versioni in Impostazioni › Offerta al cliente
  (`S.azienda.cgvV.privato` / `.cantiere`, `CGV_TIPI`, testi solo nei dati, mai nel codice): **privato senza cantiere** (impresa/artigiani scelti dal
  cliente) e **privato in un cantiere** (tre parti: Proprietà che vende l'unità e incarica l'Impresa del Cantiere, Impresa del Cantiere, cliente che
  compra gli arredi; scadenze varianti della proprietà, accesso prima delle chiavi solo con autorizzazione della proprietà, contestazioni sull'unità verso
  la proprietà). Base: CGV v5 con le correzioni del 17/12. Il gestionale sceglie da solo (`cgvAuto`: modello "cantiere", cantiere collegato o cliente di
  cantiere → cantiere; altrimenti privato); in "Prepara l'offerta" si può cambiare (`p.cgvTipo`). Testi da far rileggere al titolare (ed eventualmente al legale).
  **Firma e timbro BTWN stampati** (titolare 30/12/2026, `S.azienda.firmaImg`, `timbroOk`): nell'offerta accanto alla firma del cliente e nelle condizioni
  ("Il fornitore"); si caricano in Impostazioni, si tolgono offerta per offerta (`p.noFirma`).
- **Fattura SMART** (risposta di Wolters Kluwer, dicembre 2026): Fattura SMART **non ha API** né export automatici. Due strade:
  **Genya Smart Hub** (servizio aggiuntivo: carica XML FatturaPA prodotti da altri programmi, li firma e li manda allo SdI
  **mantenendo la nostra numerazione**, gestisce gli esiti, riceve le passive, download locale; caricamento a mano dal portale, niente API)
  oppure **Arca Evolution** (ERP con API pubbliche: elenco fatture con XML, stati SdI, creazione fatture). Decisione del titolare in sospeso.

- Gestione e configurazione della **nuova commessa B2B / cantiere**: Design Pack per appartamento fatto (26/11/2026);
  rate per acquirente fatte. Da capire con l'uso come gestire le revisioni della personalizzazione (rev. 2).
- File messi a mano su OneDrive: fatti "Metti in ordine", lettura del contenuto e controllo dalla Panoramica (15/12/2026): da provare con le cartelle vere.
- Pagamenti "una riga per rata": far validare al titolare dopo qualche settimana d'uso.
- Varianti in cantiere (situazione C): prima versione fatta come cantiere con accordo quadro varianti (03/12/2026); to-do nel cruscotto per le unità da fare.
- Ricaricare nel Team le skill (profilo BTWN, prontuari Lema/Flou/Gervasoni) se non ancora fatto.
- Più avanti, sgancio da Claude
  (vedi `gestionale/SGANCIO-DA-CLAUDE.md`).
