
# **Installazione**

## **App Android**

L'applicazione è installabile attraverso il file *.apk* ([releases](https://github.com/EdoCrippaOfficial/smartmessaging/releases/latest)).

### **Requisiti**

#### **Android 7 (Nougat) e precedenti**

Consentire l'installazione da origini sconosciute sul proprio dispositivo 
```
Impostazioni > Sicurezza > Origini sconosciute
```

#### **Android 8 (Oreo) e successivi**

Concedere l'auorizzazione a installare app sconosciute all'applicazione con la quale si scarica il file *.apk*
```
Impostazioni > Applicazioni > [Applicazione scelta] > Installa app sconosciute > Consenti da questa fonte
```

### **Funzionamento**
Avviata l'applicazione è necessario effettuare il login o la registrazione al sistema specificando un username non ancora in uso e un indirizzo email.\
Nella schermata principale sono visualizzati i messaggi indirizzati al proprio account, ordinabili per data di ricezione o priorità. Cliccando su un messaggio è possibile visualizzarne i dettagli ed eliminarlo attraverso il tasto apposito.\
È inoltre possibile filtrare la lista per priorità o per messaggi singoli/di gruppo.

<p align="center">
    <img src="filter.jpg" width="200">
</p>

## **Programma PC**

L'applicazione è utilizzabile attraverso un *.jar* eseguibile ([releases](https://github.com/EdoCrippaOfficial/smartmessaging/releases/latest))


### **Requisiti**

Il programma necessita di un Java Runtime Environment (JRE) installato sul sistema per poter funzionare. Al seguente [link](https://www.java.com/en/download/) è possibile scaricare il JRE di Oracle, in alternativa il [link](https://openjdk.java.net/install/) quello di OpenJDK.

### **Funzionamento**

L'applicazione ha un'interfaccia a terminale, è eseguibile attraverso il comando
```
java -jar SmartMessaging.jar <-f|-s>
```
Per eseguire il programma è necessario specificare una sola opzione tra -f (file) o -s (stringa). L'argomento dell'opzione stringa rappresenta il testo che verrà utilizzato come input dall'applicazione. L'argomento file deve contenere un path assoluto o relativo di un file contenente il testo da utilizzare come input (o il nome del file stesso se questo si trova nella stessa cartella del *.jar*).

#### Comandi
```
usage: java -jar SmartMessaging.jar <-f|-s>
 -f,--file <file>       input file/path to file
 -h,--help              prints this help
 -s,--string <string>   input string
```

#### Esempi
```
java -jar SmartMessaging.jar -f /absolute/path/to/file
```
```
java -jar SmartMessaging.jar -f relative/path/to/file
```
```
java -jar SmartMessaging.jar -f input.sms
```
```
java -jar SmartMessaging.jar -s "Stats Exit"