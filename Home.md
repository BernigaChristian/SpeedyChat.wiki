Benvenuto nella wiki di 
# SpeedyChat 💬

Il progetto è composto da 5 sezioni principali,  alcune delle quali rappresentano elementi essenziali per la realizzazione di un App in un contesto Android:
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

Le Activities in Android, come suggerisce il nome stesso, rappresentano delle "attività"; a livello pratico si può trovare una relazione 1:1 tra singola Activity e una Finestra dell'applicazione; infatti, se strutturata in maniera corretta e ragionata, **ogni Activity dovrebbe avere un singolo compito** (un po' come le funzioni per linguaggi come Java, C, C++ ...).

Ogni Activity, durante il funzionamento dell'applicazione, passa attraverso diversi stati (il più iconico è il passaggio da "Activity Launched" a "Activity Running" in seguito all'invocazione del metodo onCreate()) che costituiscono il suo _life cycle_.

Per l'implementazione delle Activities possono essere usati diversi linguaggi di programmazione, ma solitamente si predilige Kotlin o Java (Kotline, come Java, consente l' OOP ed ha come punti forti il fatto di essere il linguaggio ufficiale Android e la maggiore semplicità nell'imparare la sintassi del linguaggio).

In SpeedyChat ho realizzato 6 Activities diverse, di cui lascio il loro la loro Task:

* **SplashActivity** : schermata di caricamento dell'App (la Launcher Activity che ho citato prima)
* **SignInActivity** : schermata di Log In (per chi dispone già di un account registrato)
* **SignUpActivity** : schermata di creazione di un nuovo account
* **MainActivity** : schermata delle chat recenti (ancora non funzionante)
* **ChatActivity** : schermata effettiva in cui si può chattare

***
Design delle Activities:
![ff](https://user-images.githubusercontent.com/91618180/170713956-12e8e4dc-9375-4db8-b669-48a5868bb8c5.png)


