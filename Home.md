Benvenuto nella wiki di
![sign_in_logo2 copia](https://user-images.githubusercontent.com/91618180/170785279-808b8ad5-edf3-438a-bccf-d5556cff0c51.png)
## Concept di SpeedyChat e breve presentazione sui fondamentali dell'AppDevelopment 


SpeedyChat è un'applicazione che implementa un servizio di messaggistica remota: a livello pratico e di funzionamento è un "ibrido" tra alcune delle App/Social di casa Meta:  WhatsApp, Instagram e Facebook; infatti, SpeedyChat permette una comunicazione simile a quella offerta da WhatsApp (ovviamente molto più basic), ma senza basarsi su un numero di telefono/rubrica. E' quindi a tutti gli effetti un'App di messaggistica che assume però le sembianze di un social (Instagram/Facebook) in quanto è possibile messaggiare con qualsiasi utente, purchè disponga di un account registrato.

Il progetto è composto da 5 elementi principali,  alcuni dei quali risultano essenziali per la realizzazione di un App in un contesto Android:
1. AndroidManifest
2. Activities
3. Layouts
4. File Gradle
5. Firebase Database

## AndroidManifest
[vai a "AndroidManifest" nella repository](https://github.com/BernigaChristian/SpeedyChat/blob/master/app/src/main/AndroidManifest.xml)

**Linguaggio utilizzato: XML**

Il Manifest in un AndroidApp rappresenta una sorta di "riepilogo" riguardo una serie di caratteristiche/proprietà dell'App ad esso correlata; per esempio sono contenute le informazioni relative all'icona da usare per l'APK, oppure il nome (Label) che l'App avrà una volta installata su un dispositivo.
Inoltre, la caratteristica più importante, è che contiene l'elenco di tutte le Activities (che verranno spiegate in seguito) che compongono l'applicazione, oltre a specificare quale di queste dovra essere "eseguita" al lancio dell'App (**Launcher Activity**)
Non da ultimo, vengono riportati anche i permessi di cui l'App ha bisogno per poter funzionare correttamente (es. l'uso di Internet)

## Activities

[vai a "Activities" nella repository](https://github.com/BernigaChristian/SpeedyChat/tree/master/app/src/main/java/com/example/speedychat/activities)

**Linguaggio utilizzato: Java**

Le Activities in Android, come suggerisce il nome stesso, rappresentano delle "attività"; a livello pratico si può trovare una relazione 1:1 tra singola Activity e una Finestra dell'applicazione
> Se strutturata in maniera corretta e ragionata, **ogni Activity dovrebbe avere un singolo compito** (un po' come le funzioni per linguaggi come Java, C, C++ ...).

Ogni Activity, durante il funzionamento dell'applicazione, passa attraverso diversi stati (il più iconico è il passaggio da "Activity Launched" a "Activity Running" in seguito all'invocazione del metodo onCreate()) che costituiscono il suo _life cycle_.

Per l'implementazione delle Activities possono essere usati diversi linguaggi di programmazione, ma solitamente si predilige Kotlin o Java (Kotline, come Java, consente l' OOP ed ha come punti forti il fatto di essere il linguaggio ufficiale Android e la maggiore semplicità nell'imparare la sintassi del linguaggio).

In SpeedyChat ho realizzato 6 Activities diverse, di cui lascio la loro Task:

* **SplashActivity** : schermata di caricamento dell'App (la Launcher Activity che ho citato prima)
* **SignInActivity** : schermata di Log In (per chi dispone già di un account registrato)
* **SignUpActivity** : schermata di creazione di un nuovo account
* **MainActivity** : schermata delle chat recenti (ancora non funzionante)
* **ChatActivity** : schermata effettiva in cui si può chattare

***
UI Design delle Activities:
![2225](https://user-images.githubusercontent.com/91618180/170778349-7ae0c3af-cfbd-4e8a-89ba-032361e22a30.png)



## Layouts

[vai a "Layouts" nella repository](https://github.com/BernigaChristian/SpeedyChat/tree/master/app/src/main/res/layout)

**Linguaggio utilizzato: XML**

I Layouts sono strettamente legati al concetto di Activity appena spiegato, e hanno lo scopo di creare la UI (User Interface), ossia l'interfaccia grafica, quindi sostanzialmente rappresenta quell'elemento con cui l'utente si troverà a dover interagire. Di conseguenza un _tip_ da ricordare è:
> Più la UI è semplice, pulita e intuitiva, più la UX sarà piacevole

Il linguaggio usato per la realizzazione dei Layouts è principalmente XML, ossia un linguaggio di MarkUp, che ha molte caratteristiche simili a HTML (come ad esempio l'entità TAG e gli attributi), grazie alla quale possono essere inseriti _widgets_ oppure _LayoutManagers_ per creare un'applicazione gradevole.

Inoltre, al giorno d'oggi, grazie allo sviluppo degli IDE e di software di terze parti, è possibile rendere il processo di creazione della UI molto più semplice: per esempio esistono webApplication come Figma che permettono di realizzare il design della app trascinando elementi grafici, per poi esportare il progetto convertito in XML; oppure lo stesso AndroidStudio (IDE che ho usato per lo sviluppo dell'App) ha questo tool, che però ho preferito non utilizzare perchè mi incuriosiva capire, a livello di codice, la struttura della UI e il funzionamento di widget e layoutManager.

## File Gradle

I file Gradle, che non sono stati riportati nella repository, vengono usati solo in fase di compilazione e sono per certi versi simili al Manifest (_**N.B ciò non significa che hanno lo stesso compito o contenuto**_); costituiscono un tool per l'automazione della compilazione del codice sorgente sfruttando la JVM (Java Virtual Machine).

In un progetto Android i file Gradle sono 2 distinti, i quali contengono una serie di informazioni legate alla configurazione dell'applicazione, come per esempio i servizi implementati nel progetto, le dipendenze, l'SDK per la compilazione ecc.
Per esempio nel progetto SpeedyChat nei file Gradle sono stati inseriti le seguenti dipendenze/servizi:

* servizio Firebase
* tool per ottimizzare le dimensione di testi e elementi grafici in base al device

## Firebase Database

Firebase è una piattaforma open-source acquistata da Google nel 2014 per facilitare la realizzazione di WebApp e MobileApp; fornisce infatti una serie di strumenti/servizi per implementare funzione che altrimenti richiederebbero un lungo lavoro di scrittura e progettazione. Alcuni di questi servizi offerti sono:
* Cloud Firestore
* Cloud Messaging
* Machine Learnig
* Analytics
* Monetizzazione
* Authentication

Per la realizzazione di SpeedyChat, per esempio, è stato usato il servizio CloudFirestore e CloudMessaging, rispettivamente per salvare dati degli utenti loggati e per iscrivere ogni utente al servizio di messaggistica.

CloudFirestore si tratta di un database scalabile che permette di inserire e richiedere dati senza effettuare alcuna query tradizionale. Di fatto è un NoSQL database e si basa su processi che funzionano in background e offrono un servizio continuo.

Con il cloud messaging, invece, è possibile creare una linea di comunicazione tra chi ha i dispositivi connessi al servizio e chi li fornisce. L’amministratore può infatti decidere di inviare messaggi a tutti i device, a gruppi di device o a uno singolo; ha quindi una duplice funzione di analisi e iscrizione al servizio

> La gestione dei vari dati, analisi ed eventuali reports è possibile tramite una semplice console che viene messa a disposizione dell'amministratore

![aaaa](https://user-images.githubusercontent.com/91618180/170780743-5cb99589-d195-4662-843e-3cb231c0fd7a.png)


## Interazioni tra Activities


![saxsx](https://user-images.githubusercontent.com/91618180/170788484-86b7c24d-b9fd-4496-8799-5f90d22d0358.png)

## DOWNLOAD DELL'APP
![CDCSDC](https://user-images.githubusercontent.com/91618180/170784600-02a77eca-d9d7-43b4-b13a-2292fb14c066.png)



