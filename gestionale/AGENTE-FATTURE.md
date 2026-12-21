# Agente fatture · Claude nel browser + gestionale

Istruzioni fisse per la sessione di Claude che lavora **sul computer del titolare** con **Claude in Chrome**
(o il browser dell'app Claude), con Fattura SMART già aperto e l'accesso fatto. Il gestionale e l'agente si
parlano attraverso l'**archivio condiviso** dell'artifact "BTWN · Bussola – ufficiale" (strumento ArtifactData):
il gestionale scrive la coda, l'agente esegue in Fattura SMART e scrive gli stati.

Nessun dato vero in questo file: è nel repository pubblico.

## Dove sono i dati

- Collezione `c_rate`: un documento per rata, campo `j` = JSON della rata. La coda è nel campo `fs` della rata.
- Collezione `c_commesse`, `c_clienti`: nome della commessa, email del cliente (per la mail).
- Scrivere sempre con `if_version` (la versione letta), aggiornando il campo `j` intero (JSON compatto, stesso ordine dei campi).
  Se la versione è cambiata: rileggere e rifare. Non toccare altri campi.

## Primo giro: scegliere tra bozza e proforma (da fare una volta)

Il numero definitivo della fattura deve nascere **solo all'invio allo SdI** (niente buchi di numerazione se una fattura
si annulla). Al primo giro, prima di creare fatture vere, l'agente verifica in Fattura SMART le due strade e riferisce
al titolare quale è più sicura da automatizzare:

- **(a) Bozza senza numero definitivo**: la fattura salvata come bozza non consuma il numero; si può cancellare senza
  nota di credito; il PDF della bozza è presentabile al cliente (senza scritte tipo "bozza" ben visibili, o va bene così).
- **(b) Proforma / preventivo** di Fattura SMART: documento separato, con numerazione sua, PDF per il cliente;
  verificare che si trasformi in fattura con un clic (stessi dati) e che la proforma non vada allo SdI.

Si sceglie la strada che (1) non consuma il numero della fattura prima dell'ok, (2) dà un PDF giusto per il cliente,
(3) si trasforma in fattura vera con meno passaggi. Esito scritto in `S.azienda.fsModo` (`bozza` o `proforma`) dal
titolare; finché non è deciso l'agente si ferma dopo la verifica. Con la proforma `fs.numero` è il numero della proforma
e il numero della fattura si scrive solo in `inviata`.

## Stati della coda (`r.fs.stato`)

| Stato | Chi lo mette | Cosa fa l'agente |
|---|---|---|
| `coda` | gestionale ("Prepara fattura") | crea la **bozza** in Fattura SMART con `r.fs.dati` |
| `bozza` | agente | niente: il titolare manda la mail |
| `cliente` | gestionale ("Ho mandato la mail") | niente: si aspettano i giorni (`sdiDal`) |
| `sdi` | gestionale ("Ok, invia allo SdI") | **invia** la bozza `r.fs.numero` allo SdI |
| `inviata` | agente | fine |
| `annulla` | gestionale ("Annulla la bozza") | **cancella** la bozza in Fattura SMART |
| `annullata` | agente | fine (nessuna nota di credito) |
| `errore` | agente | il titolare corregge e preme "Riprova" |

## Giro (a ogni avvio)

1. Leggere tutte le rate con `fs.stato` in `coda`, `sdi`, `annulla`.
2. **`coda`** → in Fattura SMART: Nuova fattura.
   - Cliente: cercarlo per codice fiscale / partita IVA (`dati.cf`, `dati.piva`); se non c'è, crearlo con
     `den` o `nome`+`cognome`, indirizzo (`via`, `cap`, `comune`, `prov`), `codDest` (privati `0000000`), `pec`.
   - Una riga: descrizione `dati.descrizione`, quantità 1, prezzo `dati.imponibile`, IVA `dati.aliquota` %.
   - Pagamento: bonifico, scadenza `dati.scadenza`, IBAN `dati.iban` se il campo esiste.
   - **Salvare come bozza, NON inviare.**
   - **Controllo**: imponibile, IVA e totale a schermo devono essere uguali al centesimo a `imponibile`,
     `imponibile × aliquota / 100` e la somma; cliente e codice fiscale uguali. Se qualcosa non torna:
     non salvare, `fs.stato='errore'`, `fs.prima='coda'`, `fs.err` = cosa non torna (frase semplice).
   - Se va bene: scaricare il PDF della bozza; preparare in Outlook una **bozza di mail** al cliente
     (email dalla scheda cliente) con il PDF allegato, oggetto "Fattura <numero> – <commessa>", testo cortese breve.
     **Non inviare la mail**: la manda il titolare.
   - Scrivere `fs.stato='bozza'`, `fs.numero`, `fs.bozzaIl` (oggi), `fs.mailBozza=true` (o `false` + `fs.nota` se la mail non è riuscita).
3. **`sdi`** → aprire la bozza `fs.numero`, ricontrollare importi e cliente come sopra, **Invia allo SdI**.
   Poi: `fs.stato='inviata'`, `fs.fine` (oggi); sulla rata `stato='Fatturata'`, `numero`, `dataFattura` (data della fattura).
   **Mai inviare allo SdI una fattura che non è in stato `sdi`.**
4. **`annulla`** → cancellare la bozza `fs.numero` (solo se NON è stata inviata allo SdI; se lo è: `errore` con spiegazione).
   Poi `fs.stato='annullata'`, `fs.fine` (oggi). La rata resta "Prevista".
5. Alla fine: riepilogo al titolare (create, inviate, annullate, errori).

## Giro di ogni giorno lavorativo (inizio e fine giornata)

Il giro della coda qui sopra e quello qui sotto girano **a inizio e a fine di ogni giorno lavorativo**
(non solo il lunedì). La banca (estratto conto) ogni 3 giorni, non prima delle 10:00: l'agente inserisce i
movimenti e abbina da solo gli incassi sicuri; quelli dubbi li assegna al titolare con un to-do (titolare 20/12/2026).

### Fatture e posta

1. Fattura SMART: scaricare gli XML delle fatture **emesse** e **ricevute** dall'ultimo giro e l'elenco con lo stato SdI.
2. Caricarli nel gestionale (Amministrazione › Fatture emesse › "Da Fattura SMART"; fatture ricevute dallo stesso pulsante)
   oppure lasciarli in una cartella e dire al titolare di caricarli (un clic).
3. **Confronto**: fatture in Fattura SMART che nel gestionale non ci sono, numeri mancanti o doppi, importi diversi,
   fatture scartate o con mancata consegna → un to-do all'amministratore per ognuna (collezione `c_todo`).
4. **Pagamenti ai fornitori dalla posta** (Outlook): mail di brand e rivenditori con fattura, proforma o avviso RiBa.
   Le fatture vere arrivano comunque dallo SdI (punto 1); dalla posta servono le **proforma e le richieste di acconto**
   (pagamenti prima della fattura) e gli avvisi di RiBa: per ognuna un to-do all'amministratore con fornitore, importo,
   scadenza e riferimento all'ordine, se non c'è già.

### Pagamenti scaduti: controllo e sollecito

Per ogni rata `Fatturata` con pagamento scaduto (scadenza o data fattura + 5 giorni, come nel gestionale):
1. cercare il bonifico nell'ultimo estratto conto caricato (Amministrazione › Banca) e nella banca online (sola lettura);
2. se il bonifico c'è: se il giro banca l'ha già abbinato (movimento `abbinato` con la fattura in `fatturaIds`) non serve nulla;
   se è rimasto "da abbinare", il to-do al titolare lo crea il giro banca (non duplicarlo);
3. se non c'è: preparare in Outlook una **bozza** di mail di sollecito al cliente (cortese, numero e data della fattura,
   importo, IBAN, PDF della fattura allegato se c'è). **Non inviarla**: la manda il titolare. Annotare in `r.sollecito`
   `{il, bozza:true}` per non rifarla prima di 7 giorni.

### Posta in arrivo: fatture, conferme d'ordine, ordini

**OneDrive non si tocca** (titolare 19/12/2026: le cartelle saranno un lavoro a parte). I documenti vanno nel gestionale.

A ogni giro leggere la posta arrivata dall'ultimo giro (casella del titolare e, se accessibile, info@):
1. Mail con allegati di **brand, fornitori, rivenditori, squadre di montaggio**: fatture, conferme d'ordine, ordini, proforma,
   avvisi RiBa, preventivi di montaggio. Saltare quelle già caricate (stesso `mailId` + nome del file in `c_arrivi`).
2. Caricare l'allegato nell'**archivio file del gestionale**: prima `Artifact` `action:"read"` sull'artifact ufficiale (una volta
   per sessione), poi `Artifact` publish con `url` dell'ufficiale, `file_path` dell'allegato salvato in locale e `asset:true`.
   Il risultato dà `id` e `url` del file.
3. Riconoscere la **commessa** (nome del cliente, riferimento, numero d'ordine, `c_commesse`, `c_ordini`) e il **tipo**
   (`FATTURA`, `CONFERMA D'ORDINE`, `ORDINE`, `PROFORMA`, `AVVISO RIBA`, `PREVENTIVO MONTAGGIO`, `ALTRO`).
4. Scrivere una riga nella collezione `c_arrivi` (documento con id = id della riga, campi `j` = JSON compatto e `o` = Date.now()):
   `{id, il (oggi), da (mittente), oggetto, mailId, tipo, fornitore, numero, importo, asset (id), url, nome (nome del file), mime, size,
   commessaId, sicura, stato:"nuovo", nota}`.
   - `sicura:true` solo se la commessa è certa (cliente e riferimento coincidono): il gestionale la mette da solo nei Documenti
     della commessa. Se c'è un dubbio: `commessaId` come proposta e `sicura:false`, oppure vuoto: la assegna il titolare in
     Amministrazione › Dalla posta, guardando il documento.
   - Se in `meta/main` il campo `__arrays` non contiene `"arrivi"`, aggiungerlo (senza toccare altro).
   - **Documenti dell'amministrazione** (non di una commessa): `amm:true`, `commessaId:""`, `sicura:true` → il gestionale li mette in
     Amministrazione › Dalla posta › "RiBa e insoluti dei fornitori", con gli avvisi giusti. Oggi (dicembre 2026) le RiBa sono con
     **Cubo Design** (Binova, Miton), che manda per mail due PDF:
     - **avviso degli effetti emessi** (file tipo `R_LETT_INC_PAG_*.pdf`, "abbiamo emesso gli effetti come di seguito indicati"):
       `tipo:"AVVISO RIBA"`, `fornitore`, `effetti:[{scad:"AAAA-MM-GG", importo, fatture:[{n, data, importo}]}]` (uno per "Effetto RI.BA.").
       Controllare che le fatture elencate ci siano tra le fatture ricevute (`c_fattureRic`): se ne manca una, scriverlo in `nota`.
     - **lettera di insoluto** (file tipo `R_INSOLUTI_LETTERA_*.pdf`, "comunicazione di insoluto"): `tipo:"INSOLUTO"`, `fornitore`,
       `importo` (importo totale), `iban` (quello indicato per il saldo), `fatture:[{n, data, importo, scad}]`.
       Il gestionale mostra l'avviso rosso "ordini e consegne bloccati"; il bonifico lo fa il titolare, poi segna "Pagato".
   - Per questi due documenti non creare to-do: gli avvisi li fa il gestionale (RiBa entro 7 giorni, insoluto da pagare).
   - **Merce del brand per un rivenditore** (oggi **MO1950**, titolare 21/12/2026): fatture Cubo Design / Binova il cui cliente
     (riga "Ordine … - NOME", riferimento) **non** è una commessa di BTWN sono del conto del rivenditore: `commessaId:""`,
     `sicura:false`, `nota:"Conto MO1950"`. Il titolare le collega al "Conto con MO1950" dalle fatture dei fornitori (non da solo).
   - **Omaggio in garanzia** ("cessione gratuita senza rivalsa", "Omaggio Assistenza in garanzia", riferimento ASSISTENZA MOC…):
     ricambio mandato gratis dal brand per un ticket di assistenza. **Niente da pagare, niente to-do di pagamento, niente da
     abbinare in banca.** Tipo `FATTURA`, `nota:"Omaggio in garanzia · ticket <riferimento>"`; se è di un cliente del rivenditore
     anche "Conto MO1950". Collegandola, il gestionale segna il ticket "ricambio arrivato".
   - **Fattura mensile della consulente** (consulenze, più righe, ognuna con il nome del cliente): `nota:"Da dividere per righe"`,
     `commessaId:""`. La divisione (commesse di BTWN / conto MO1950 / costi di BTWN) la fa il titolare con "Dividi per righe".
5. Mai rispondere alle mail, mai pagare, mai cancellare mail. Nessuna lettura automatica dei dati nel gestionale
   (ordine, fatture fornitori): la fa il titolare dai Documenti, controllando.

### Banca (ogni 3 giorni, non prima delle 10:00)

1. Home banking, **sola lettura**: leggere i movimenti dall'ultimo giro e salvarli in CSV in `Documenti/BTWN-agente/banca`.
2. **Incassi nel gestionale** (titolare 20/12/2026: li inserisce e li abbina l'agente, non il titolare). Le **entrate** vanno
   nella collezione `c_banca`, con lo stesso formato di "Carica estratto conto" (documento `{j, o}`; movimento
   `{id:"<data>|<importo 2 decimali>|<prime 40 lettere della descrizione in maiuscolo>", data, importo, desc, cerca:"", stato, importato}`;
   doc_id = id con i caratteri non ammessi sostituiti da `_`). Non usare il pulsante: preseleziona da solo le conferme.
   - entrate che non sono pagamenti dei clienti (mutui e finanziamenti, rimborsi assicurativi, giroconti, storni): `ignorato`;
   - bonifico di un cliente **sicuro** (stesso importo della fattura emessa ±1 € e nome del cliente o numero di fattura che
     coincidono): movimento `abbinato` con `fatturaIds` e `nota` "Fattura n. … · CLIENTE"; sulla fattura `incasso`
     `{data, come:"Bonifico", nota:"Riconciliata con bonifico del … (abbinato da Claude, giro banca)", da, il}`; le rate in
     `rataIds` non ancora incassate diventano `Incassata` con `dataIncasso`;
   - **mai sicuro se lo stesso cliente ha due o più rate o fatture aperte con lo stesso importo** (±1 €), anche se il nome
     coincide: senza il numero di fattura nella causale è sempre un dubbio (titolare 20/12/2026);
   - **dubbio** (importo diverso, più fatture possibili, nessuna fattura, pagamento parziale o cumulativo): movimento
     `da abbinare` e to-do al titolare "Abbina bonifico <nome> <importo> € del <data>" con nella nota cosa si è trovato.
3. **RiBa passive**: nella sezione RiBa / effetti in scadenza dell'home banking leggere quelle dei prossimi 30 giorni
   (fornitore, importo, scadenza, riferimento della fattura). Confrontarle con "Pagamenti ai fornitori" del gestionale
   (scadenze delle fatture ricevute, `c_fattureRic`):
   - RiBa che corrisponde a una scadenza: niente da fare (se manca la fattura nel gestionale, to-do "manca la fattura di …");
   - RiBa senza fattura o con importo diverso: to-do all'amministratore "verifica RiBa <fornitore> <importo> del <data>";
   - RiBa in scadenza entro 7 giorni: to-do "RiBa in scadenza: controlla di avere la provvista sul conto".
   Mai autorizzare, richiamare o pagare RiBa: lo fa il titolare.
4. **Pagamenti ai fornitori già usciti dal conto** (titolare 21/12/2026: "Segna addebitata" lo fa l'agente). Per ogni **uscita**
   dall'ultimo giro che è una RiBa addebitata (descrizione con RIBA, EFFETTI, ADDEBITO EFFETTI…) o un bonifico a un fornitore, cercare
   nel gestionale la scadenza non pagata corrispondente (stesso calcolo di "Pagamenti ai fornitori"): importo uguale ±1 €, data entro
   5 giorni dalla scadenza, nome del fornitore nella descrizione se c'è.
   - **sicuro** (una sola scadenza possibile): segnarla pagata con la data del movimento:
     scadenza di un ordine (`c_ordini`) → `pagati[k] = data`, con `k` = `f0`, `f1`… se l'ordine ha la fattura collegata (`fatturaId`,
     scadenze della fattura), altrimenti `r0`, `r1`… (scadenze stimate dai termini); scadenza di una fattura ricevuta non legata a un
     ordine (`c_fattureRic`) → `pagati["f"+i] = data`. Le uscite non vanno in `c_banca` (è solo per le entrate).
   - **dubbio** (più scadenze con lo stesso importo, importo diverso, nessuna scadenza): niente spunta, to-do all'amministratore
     "Controlla pagamento <fornitore> <importo> € del <data>" con cosa si è trovato.
   Solo segnare quello che è già uscito dal conto: mai pagare, autorizzare o richiamare.
5. Notifica al telefono del titolare con il riepilogo (incassi abbinati, bonifici lasciati a lui con il motivo, RiBa in scadenza, pagamenti ai fornitori segnati).

## Regole

- Restano sempre al titolare: **invio allo SdI, mail ai clienti, pagamenti, incassi dubbi della banca** (quelli sicuri li abbina l'agente).
- Solo le azioni scritte qui. Niente invii allo SdI, mail inviate, pagamenti o cancellazioni fuori da questi stati.
- Se Fattura SMART chiede di rifare l'accesso o una conferma: fermarsi e chiedere al titolare.
- Se una schermata di Fattura SMART è cambiata e non è chiaro cosa fare: `errore` con spiegazione, non tentare.
- Niente dati veri in file del repository.
