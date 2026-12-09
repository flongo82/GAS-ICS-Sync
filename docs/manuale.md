# Manuale di bordo

Appunti per installare, far ripartire e capire questo fork di GAS-ICS-Sync senza dover ricostruire tutto da capo. Il progetto originale è di Derek Antrican e dei suoi collaboratori: vedi la sezione *About this fork* nel [README](../README.md).

Lo script legge un calendario pubblicato in formato `.ics` (nel mio caso quello di Outlook dell'università) e ne copia gli eventi in un calendario Google, ogni pochi minuti.

> **Regola d'oro:** URL del feed e ID dei calendari stanno solo nel progetto Apps Script, mai in questo repository, che è pubblico.

---

## 1. Installazione da zero

### 1.1 Prepara il calendario di destinazione

1. In Google Calendar crea un calendario dedicato (*Altri calendari → + → Crea nuovo calendario*). Deve stare sotto **I miei calendari**: quelli sotto *Altri calendari* sono iscrizioni in sola lettura e lo script non può scriverci.
2. Apri *Impostazioni → (il calendario) → Integra calendario* (*Integrate calendar*) e copia l'**ID calendario**. Ha la forma `…@group.calendar.google.com`.

### 1.2 Crea il progetto Apps Script

1. Vai su [script.google.com](https://script.google.com) → **New project** e dagli un nome (per esempio `sync calendar`).
2. **Project Settings** (l'ingranaggio a sinistra) → spunta **Show "appsscript.json" manifest file in editor**.
3. Torna nell'editor e copia i file da questo repository. Su GitHub, in ogni file, il pulsante *Copy raw file* copia tutto il contenuto in un colpo.

   | File nel repository | Nell'editor Apps Script |
   |---|---|
   | `appsscript.json` | sostituisci il contenuto del file già presente |
   | `Code.gs` | sostituisci il contenuto del file `Code.gs` già presente |
   | `Helpers.gs` | **+** accanto a *Files* → *Script* → nome `Helpers` |
   | `filters.gs` | **+** → *Script* → nome `filters` |
   | `ical.js.gs` | **+** → *Script* → nome `ical.js` |
   | `tzid.gs` | **+** → *Script* → nome `tzid` |

   Il nome va scritto senza `.gs`: lo aggiunge l'editor. Il manifest `appsscript.json` attiva da solo i servizi avanzati *Calendar* e *Tasks*, quindi non serve aggiungerli a mano.

4. Salva (icona del dischetto o Ctrl+S).

### 1.3 Impostazioni

Nella sezione **SETTINGS** di `Code.gs`:

```js
var sourceCalendars = [
  ["https://outlook.office365.com/owa/calendar/…/calendar.ics", "…@group.calendar.google.com"]
];

var howFrequent = 15;
```

- Come destinazione usa **l'ID del calendario**, non il nome: è la ragione d'essere di questo fork (vedi §3.1).
- `howFrequent = 15` basta e avanza. Valori più bassi vengono comunque arrotondati a 5 minuti e consumano la quota giornaliera (vedi §3.3).
- Il resto può restare com'è.

### 1.4 Installa e autorizza

1. Nel menu a tendina accanto a *Debug* scegli **install** e premi **Run**.
2. Al primo avvio Google chiede l'autorizzazione: *Review permissions* → scegli l'account → *Advanced* → *Go to (nome del progetto) (unsafe)* → concedi tutti i permessi richiesti. L'avviso "unsafe" compare perché lo script non è verificato da Google: è il tuo.
3. `install` crea gli attivatori e lancia subito una prima sincronizzazione.

### 1.5 Verifica

- **Triggers** (icona della sveglia): devono esserci `startSync` ogni N minuti e `checkForUpdate` una volta al giorno. Un secondo `startSync` segnato *Disabled* è normale: è quello usato una sola volta per la prima sincronizzazione.
- **Executions** (icona con le righe e il triangolino): le esecuzioni di `startSync` devono risultare *Completed*.
- Nel calendario Google compaiono gli eventi.

---

## 2. Quando qualcosa non va

### 2.1 I tre controlli, in quest'ordine

1. **Triggers**: c'è ancora `startSync`? Quando ha girato l'ultima volta (*Last run*)?
2. **Executions**: le esecuzioni ci sono? Con che stato e che durata?
3. **Prova a mano**: nell'editor scegli **startSync** nel menu a tendina e premi **Run**, poi leggi l'*Execution log*.

### 2.2 Come leggere il log

| Riga | Cosa significa |
|---|---|
| `Syncing 1 calendars to …` | il feed è stato scaricato. Con **0** il feed **non** è arrivato: vedi §3.2 |
| `Working on calendar: …` | il calendario in cui scrive. **Deve essere l'ID che ti aspetti** |
| `[WARNING] N calendars are named …` | più calendari hanno quel nome: passa all'ID |
| `Fetched X existing events` | eventi già presenti nel calendario Google, creati dallo script |
| `Parsed Y events from ical sources` | eventi trovati nel feed |
| `Skipping unchanged Event …` | evento già presente e identico: niente da fare |
| `Adding new event …` / `Updating existing event …` / `Deleting old event …` | lo script sta lavorando davvero |
| `Another iteration is currently running! Exiting...` | la tua esecuzione si è sovrapposta a quella automatica: aspetta un minuto e riprova |

Se `Parsed` e `Fetched` coincidono e tutto è *Skipping unchanged*, lo script è allineato al feed. Se un evento manca su Google, controlla allora **in quale calendario** stai guardando (§3.1) e **se l'evento è davvero nel feed**: apri l'URL del feed nel browser e cercalo con Ctrl+F.

---

## 3. Insidie note

### 3.1 Calendari omonimi nascosti

*Il caso del 9 dicembre 2026.* Gli eventi nuovi "non arrivavano", senza errori. In realtà lo script li scriveva regolarmente, ma in uno dei tanti calendari **nascosti** chiamati "UniMe Calendar", non in quello visibile. Lo script originale cerca il calendario per nome, prende il primo che trova (nascosti compresi) e, se non ne trova nessuno, ne crea uno nuovo: così i doppioni si moltiplicano.

**Rimedio:** usare l'ID del calendario come destinazione. Questo fork cerca prima l'ID, poi il nome, e se l'ID non esiste si ferma con un errore invece di creare un altro calendario. I calendari nascosti in più si possono eliminare da *Impostazioni*, dopo aver controllato l'ID di ciascuno: l'eliminazione non si annulla.

### 3.2 Se il feed non arriva, il calendario si svuota

Se il download del feed fallisce, lo script prosegue come se il feed fosse vuoto e, con `removeEventsFromCalendar = true`, **cancella dal calendario Google tutti gli eventi che aveva creato**. Gli eventi tornano alla prima sincronizzazione riuscita. Non sempre l'esecuzione viene segnata come non riuscita: il segnale sicuro è `Syncing 0 calendars` nel log.

Se il feed di Outlook smette di funzionare stabilmente, la cura di solito è rigenerare il link di pubblicazione in Outlook Web (*Impostazioni → Calendario → Calendari condivisi → Pubblica un calendario*) e aggiornare l'URL nelle impostazioni.

### 3.3 Quota giornaliera

Con un account Gmail personale gli attivatori hanno a disposizione **90 minuti di esecuzione al giorno** in totale; con un account Google Workspace 6 ore. Ogni 5 minuti fanno 288 esecuzioni al giorno: basta che ciascuna duri in media più di una ventina di secondi per esaurire la quota, e da lì gli attivatori si fermano fino al giorno dopo. Con `howFrequent = 15` il margine è ampio.

### 3.4 Modificare `howFrequent` non basta

Cambiare `howFrequent` nel codice non tocca l'attivatore già esistente. Dopo averlo cambiato, rilancia **install**: cancella gli attivatori vecchi e li ricrea con la nuova frequenza.

---

## 4. Manutenzione

### 4.1 Aggiornare il fork dal progetto originale

Sulla pagina del fork, **Sync fork** porta dentro le novità del progetto originale. Se l'originale modifica `setupTargetCalendar` in `Helpers.gs`, GitHub segnala un conflitto: in quel caso va riapplicata a mano la ricerca per ID.

### 4.2 Portare un progetto Apps Script esistente alla versione del fork

1. Copia da parte le tue impostazioni (la sezione SETTINGS di `Code.gs`).
2. Sostituisci `Code.gs`, `Helpers.gs`, `ical.js` e `tzid` con le versioni del fork, aggiungi `filters` e sostituisci `appsscript.json` (§1.2).
3. Rimetti le tue impostazioni in `Code.gs`, salva e lancia **startSync** a mano.

Rispetto alla 5.8 cambia il modo in cui lo script calcola l'impronta degli eventi: la prima esecuzione può aggiornare una volta parte degli eventi, o tutti. È normale, e dalla volta dopo si torna a *Skipping unchanged*.
