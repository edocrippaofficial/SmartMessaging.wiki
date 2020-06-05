## Priorità

**Uso:**  
```Priorità [1,2,3,4,5]```

**Definizione:**  
Assegna una priorità ai messaggi successivi al comando a seconda del valore. Dopo che viene impostata vale per tutti i messaggi seguenti finché non viene cambiata di nuovo. I valori ammessi vanno da 1 a 5, la priorità di default, se non viene impostata, è 1.  
La notifica sui dispositivi avrà un colore diverso che va dal bianco al rosso al crescere del valore specificato.



## Messaggio
La sintassi per generare un nuovo messaggio completo è la seguente:  
```
Messaggio a "destinatario1" "destinatario2" :
Titolo "titolo"
Corpo "corpo"
Img "url_immagine"
CC
Formattazione "formattazione"

```
Di questi comandi, solo titolo e corpo sono obbligatori.  
In ogni caso, anche i comandi opzionali devono essere inseriti in quest'ordine.


### Messaggio a:

**Uso:**  
```Messaggio a "destinatario1" "destinatario2" :```

**Definizione:**  
Inizializza un nuovo messaggio nel sistema, e salva il destinatario (o i destinatari). Questi devono essere inseriti tra virgolette, e dopo l'ultimo deve essere inserito il carattere dei due punti.

Se i destinatari non esistono ci sarà un errore.  
Se i destinatari hanno disinstallato l’app ci sarà un warning.  
Consultare la sezione [Errori](https://github.com/EdoCrippaOfficial/smartmessaging/wiki/Errori) per ulteriori dettagli.


### Titolo:

**Uso:**  
```Titolo "titolo"```

**Definizione:**  
Serve per dare un titolo al messaggio. Quest'ultimo deve essere scritto tra virgolette.  
Questo campo è obbligatorio.


### Corpo:

**Uso:**  
```Corpo "corpo"```

**Definizione:**  
Serve per scrivere il corpo del messaggio. Quest'ultimo deve essere scritto tra virgolette.  
Questo campo è obbligatorio.

### Img:

**Uso:**  
```Img "url_immagine"```

**Definizione:** Serve per aggiungere al messaggio un’immagine. Deve essere passato, tra virgolette, l'url ben formato di qualsiasi immagine in formato *jpg*, *webp* o *png*.  
Questo campo è opzionale.

### CC:

**Uso:**  
```CC```

**Definizione:** La parola chiave CC si può usare solo nei messaggi di gruppo, e serve ad indicare ai destinatari i nomi degli altri. Se CC non è impostato, ogni destinatario non saprà a chi altri è arrivato il messaggio.  
Questa funzionalità non può essere usata per un messaggio a singolo destinatario, in tal caso verrà sollevato un errore in compilazione.  
Questo campo è opzionale.

### Formattazione:

**Uso:**  
```Formattazione "formattazione"```

**Definizione:** Serve per formattare il corpo del messaggio. Ci sono diversi tipi di formattazione:

    "ALL CAPS": tutto maiuscolo
    "CAPITALIZATION": maiuscole dopo i punti
    "LOWERCASE: tutto minuscolo
    "NONE": testo invariato

Se la formattazzione non è specificata, viene applicato di default il tipo "NONE".
Questo campo è opzionale.

## Invia

**Uso:**  
```Invia```

**Definizione:** Invia i messaggi precedentemente inizializzati. Ad ogni messaggio viene assegnato un ID, e in fase di invio viene segnalato quale messaggio è stato inviato e quale è stato cancellato per un errore di Runtime.  
Se non viene eseguito questo comando i messaggi già creati non verranno inviati.  
I messaggi inviati in seguito a questo comando verranno cancellati dalla memoria del sistema.

## Stats

**Uso:**  
```
Stats
Stats "utente"
```

**Definizione:** Mostra le statistiche di un utente, se specificato. Altrimenti vengono mostrate le statistiche di tutti gli utenti registrati al sistema

## Exit

**Uso:**  
```Exit```

**Definizione:** Comando finale obbligatorio del file di input. Quando viene eseguito, termina il programma.  
Qualsiasi comando scritto dopo il comando di Exit verrà ignorato.

## Commenti

**Uso:**  
```// Commento```

**Definizione:** Per ogni riga del file di input, ogni carattere dopo le doppie sbarre sarà interpretato dal linguaggio come commento.


***
## Esempio
```
Priorità 5

Messaggio a "Edoardo" "Simone" :
Titolo "Messaggio di gruppo con immagine"
Corpo "Testo del messaggio"
CC
Img "https://www.bfpr.it/writable/products/images-v2/184.jpg"
Formattazione "all caps"

Invia

Stats "Andrea"

Exit
```

***