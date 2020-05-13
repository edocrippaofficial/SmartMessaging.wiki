# **Errori**

## **Errori in compilazione**
Questi tipi di errore che involgono la grammatica del programma non permettono la compilazione, quindi nessun messaggio sarà inviato se esiste uno solo di questi errori. 

Il programma si fermerà prima indicando la posizione dell'errore nel file di input.

Il messaggio di errore sarà il seguente:
```
ParseCancellationException: posizione x:y | descrizione errore
```
In cui:
* x: indica la riga in cui è stato trovato l'errore
* y: indica la posizione sulla riga in cui è stato trovato l'errore
* descrizione errore: il messaggio di errore, diverso per ogni caso  

#### **Comando errato**
Questo errore si verifica quando si commette un erorre nello scrivere una delle parole chiave (vedere sezione Linguaggio).

Il messaggio di errore sarà il seguente:
```
| token recognition error at: 'key_world'
```
In cui:
* key_world: indica la parola chiave con un errore


#### **Token inaspettato**
Questo errore si verifica quando non ci sono errori grammaticali, ma la sequenza di parole chiave non è riconosciuta dal sistema. Questo, oltre a segnalare l'errore, fornirà la lista delle parole che si aspetta nella posizione dell'errore.

Il messaggio di errore sarà il seguente:
```
| extraneous input 'token_errato' expecting {"token_atteso1", "token_atteso2", ...}
```
In cui:
* token_errato: indica la parola inaspettata
* token_atteso: la lista delle parole che potrebbero essere usate in quella posizione

#### **Uso dell'opzione CC con singolo destinatario**
Questo errore si verifica quando uno dei messaggi ha un destinatario singolo ma presenta l'opzione "CC" (valida solo per messaggi di gruppo).

Il messaggio di errore sarà il seguente:
```
| Non è possibile usare CC se c'è un singolo destinatario
```


## **Errori a runtime**
Questi errori vengono segnalati se la grammatica è corretta, ma il sistema non riconosce gli utenti che vengono specificati. Non potendo inviare o ricevere informazioni il programma genera un'eccezione.

A differenza degli errori in compilazione, se il file di input presenta più messaggi, e solo uno di loro ha un errore a runtime, gli altri verranno inviati correttamente.

Durante la fase di creazione ad ogni messaggio viene assegnato un ID. In questo modo si riesce a capire quali messaggi sono stati trasmessi correttamente e quali no.

#### **Destinatario non esiste (messaggio)**
Questo errore si verifica quando uno dei messaggi ha un destinatario che non esiste nel database del sistema (cioè non si è mai registrato con l'app per smartphone). In questo caso l'intero messaggio verrà cancellato e verrà invocata un'eccezione.

Il messaggio di errore sarà il seguente:
```
RuntimeException: Nel sistema non è presente l'utente: nome_utente
```
In cui:
* nome_utente: indica il nome del destinatario che ha causato l'errore


#### **Utente non esiste (statistiche)**
Questo errore si verifica quando il comando *stats* ha un destinatario che non esiste nel database del sistema (cioè non si è mai registrato con l'app per smartphone). In questo caso l'intero messaggio verrà cancellato e verrà invocata un'eccezione.

Il messaggio di errore sarà il seguente:
```
RuntimeException: Nessun utente nome_utente è presente nel sistema.
```
In cui:
* nome_utente: indica il nome dell'utente che ha causato l'errore

#### **Nessun destinatario valido (messaggio)**
Questo errore si verifica quando nessuno dei destinatari è valido (cioè ha un dispositivo associato). In questo caso l'intero messaggio verrà cancellato e verrà invocata un'eccezione.

Il messaggio di errore sarà il seguente:
```
RuntimeException: Nessun utente valido per l'invio
```


## **Warnings**
I warnings sono errori lievi che non influenzano la correttezza del programma e possono essere ignorati in fase di compilazione.

#### **Uno dei destinatari non valido**
Questo warning si verifica quando uno o più dei destinatari è valido (cioè ha un dispositivo associato). Se esiste almeno uno dei destinatari validi il programma lo considera come warning, se nessuno dei destinatari è valido verrà considerato un errore.

Il messaggio di warning sarà il seguente:
```
WARNING: L'utente nome_utente non è correntemente collegato al sistema
```
In cui:
* nome_utente: indica il nome dell'utente che ha causato il warning
  

#### **Destinatario duplicato**
Questo warning si verifica quando uno o più dei destinatari è ripetuto, e verrà ignorato.

Il messaggio di warning sarà il seguente:
```
WARNING: nome_utente è già presente nella lista dei destinatari e verrà ignorato
```
In cui:
* nome_utente: indica il nome dell'utente che ha causato il warning