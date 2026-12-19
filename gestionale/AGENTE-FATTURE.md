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

## Giro settimanale (lunedì)

1. Fattura SMART: scaricare gli XML delle fatture **emesse** e **ricevute** dall'ultimo giro e l'elenco con lo stato SdI.
2. Caricarli nel gestionale (Amministrazione › Fatture emesse › "Da Fattura SMART"; fatture ricevute dallo stesso pulsante)
   oppure lasciarli in una cartella e dire al titolare di caricarli (un clic).
3. **Confronto**: fatture in Fattura SMART che nel gestionale non ci sono, numeri mancanti o doppi, importi diversi,
   fatture scartate o con mancata consegna → un to-do all'amministratore per ognuna (collezione `c_todo`).
4. **Pagamenti ai fornitori dalla posta** (Outlook): mail di brand e rivenditori con fattura, proforma o avviso RiBa.
   Le fatture vere arrivano comunque dallo SdI (punto 1); dalla posta servono le **proforma e le richieste di acconto**
   (pagamenti prima della fattura) e gli avvisi di RiBa: per ognuna un to-do all'amministratore con fornitore, importo,
   scadenza e riferimento all'ordine, se non c'è già.

## Regole

- Solo le azioni scritte qui. Niente invii allo SdI, mail inviate, pagamenti o cancellazioni fuori da questi stati.
- Se Fattura SMART chiede di rifare l'accesso o una conferma: fermarsi e chiedere al titolare.
- Se una schermata di Fattura SMART è cambiata e non è chiaro cosa fare: `errore` con spiegazione, non tentare.
- Niente dati veri in file del repository.
