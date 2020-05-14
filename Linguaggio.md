# **Grammatica: Comandi**
Questa sezione descrive come bisogna utilizzare la grammatica e quali problemi potrebbe dare se usata non correttamente.

## Priorità

**Cosa fa:** Da una priorità al messaggio a seconda del numero la notifica avrà un colore diverso. La priorità va da 1 a 5.

**Come si usa:** Bisogna scrivere la parola chiave Priorità seguita da un numero che indica l’effettiva priorità del messaggio (priorità diversa colore diversi).

**Esempio:** `Priorità 3`

## Messaggio
In questo capitolo verranno descritte tutte le funzionalità che può avere un messaggio.

### Messaggio a:

**Cosa fa:** Serve per inizializzare i destinatari del messaggio che verrà scritto poi.

**Come si usa:** Bisogna scrivere la parola chiave “Mesaggio a” seguito dal nome del o dei destinatari, seguiti poi dai due punti. Se i destinatari non esistono o hanno disinstallato l’app ci sarà un errore.

**Esempio:** `Messaggio a “Nome Destinatario” :`

### Titolo:

**Cosa fa:** Serve per dare un titolo al messaggio.

**Come si usa:** Bisogna scrivere la parola chiave “Titolo” seguito dal titolo, tra virgolette, del messaggio, se non verrà scritto verrà dato errore poiché questo campo è obbligatorio.

**Esempio:** `Titolo “Titolo messaggio”`

### Corpo:

**Cosa fa:** Serve per scrivere il corpo del messaggio.

**Come si usa:** Bisogna scrivere la parola chiave “Corpo” seguito dal corpo del messaggio, tra virgolette, se non verrà scritto verrà dato errore poiché questo campo è obbligatorio.

**Esempio:** `Corpo “Qui scrivo il corpo del mesaggio”`

### Img:

**Cosa fa:** Serve per aggiungere al messaggio un’immagine.

**Come si usa:** Bisogna scrivere la parola chiave “Img” seguito dall’url dell’immagine tra virgolette. Questo deve essere scritto dopo il corpo del messaggio.

**Esempio:** `Img “url dell’immagine che si desidera”`

### CC:

**Cosa fa:** Si utlizza nei messaggi di gruppo, da errore invece se il destinatario è singolo.

**Come si usa:** Basta scrivere CC dopo il corpo del messaggio.

**Esempio:** `CC`

### Formattazione:

**Cosa fa:** Serve per cambiare la formattazione del messaggio.Ci sono diversi tipi di formattazione: può essere tutto maiuscolo “ALL CAPS” , maiuscole dopo i due punti “CAPITALIZATION”, tutto minuscolo “LOWERCASE”, nel caso in cui non venga specificata il testo rimarrà così come è.

**Come si usa:** Bisogna scrivere la parola chiave “Formattazione” seguito ddal tipo di formattazione desiderata. Questo deve essere scritto dopo il corpo del messaggio.

**Esempio:** `Formattazione "formattazione desiderata"`

## Invia

**Cosa fa:** Invia i messaggi.

**Come si usa:** Bisogna scrivere la parola chiave “Invia”. Questo deve essere scritto dopo le opzioni del messaggio(Img, CC, Formattazione).

**Esempio:** `Invia`


## Stats

**Cosa fa:** Mostra le statistiche di uno o tutti gli utenti.

**Come si usa:** Bisogna scrivere la parola chiave “Stats”seguita dal nome di un utente si usa per vedere tutte le statistiche di esso; se non si aggiunge nessun nome sarranno stampate le statistiche relative a tutti gli utenti.

**Esempio:** `Stats “nome utente”`

## Exit

**Cosa fa:** Conclude la ricerca di messaggi da parte del programma.

**Come si usa:** Bisogna scrivere la parola chiave “Exit”. Questo deve essere scritto dopo aver scritto e concluso tutti i messaggi.

**Esempio:** `Exit`

## Commenti

**Cosa fa:** Permette di scrivere dei commenti.

**Come si usa:** Prima di aggiungono le doppie sbarra, poi qualsiasi parola scritta dopo di esse sarà interpretata dal linguaggio come commento.

**Esempio:** `// commento di prova`


***
## Esempio

`Priorità 5`

`Messaggio a "Edoardo" :`

`Titolo "Messaggio singolo con immagine"`

`Corpo "Boh userò sempre la pizzetta come immagine"`

`CC -> errore`

`Img "https://www.bfpr.it/writable/products/images-v2/184.jpg"`

`Formattazione "all caps"`

`//messaggio per Edoardo in CAPS`

`Invia`

`Stats "Angelo"`

`Exit`

***