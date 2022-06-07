## SEZIONE INTRODUTTIVA

### Team Members
Leonardo Lazzarin		211293		LazzaFisio		leonardo.lazzarin@studenti.unitn.it

Marco Baricchio		        208967	        MarcoBaricchio	        marco.baricchio@studenti.unitn.it

Jacopo Prescianotto 		209461	        JacopoPrescia12	        jacopo.prescianotto@studenti.unitn.it


### Project idea
Un’applicazione che consente di tenere allenata la memoria nella forma di un gioco simile al Memory, tramite la memorizzazione di parole. 
Ad ogni livello viene proposta all’utente una lista di parole, visibili a schermo per un tempo limitato. Lui deve tentare di memorizzarne il più possibile e successivamente riscriverle. Se scrive correttamente tutte le parole passa al livello successivo. La lunghezza della lista di parole e il tempo a disposizione dell’utente per la memorizzazione aumentano progressivamente con l’avanzamento dei livelli. Ogni parola memorizzata e inserita correttamente corrisponde a un punteggio proporzionale al numero di caratteri da cui è composta. Quando si fallisce il superamento di un livello la partita termina e il punteggio finale corrisponde alla somma progressiva dei punteggi ottenuti nei livelli superati, e in aggiunta il punteggio dato dalle eventuali parole corrette inserite nel livello non superato.


### Github repository 
https://github.com/FisioBari-Enterprise/Gamery_js.git

### Documentazione 
https://web-gamery.herokuapp.com/api-docs/

### Documentazione Apiary
https://gamery.docs.apiary.io/


### Heroku
https://web-gamery.herokuapp.com/


## SEZIONE GENERALE

### Organizzazione Repository 
Repository organizzata in 5 cartelle principali:
classes: contiene le classi del backend relative alla gestione degli schemi presenti all’interno del database;
client: versione pubblica del frontend;
database: contiene tutti gli schemi presenti nel database;
frontend: progetto Angular relativo alla parte frontend, suddiviso in sottocartelle. La cartella principale è src/app, dove è contenuto il progetto. L’organizzazione di base è strutturata in modo che ogni pagina abbia la propria cartella con i relativi modelli, componenti e servizi;
routes: cartella contenente le rotte con gli endpoint.  

### Strategia di Branching 
Gitflow Worfklow: branch Main solo per il deployment, branch Develop dove caricare i commits gradualmente

### Product backlog 
https://docs.google.com/document/d/1ZAJY0papB6ITMnjgudJUHMCrmhGlS7ZzsaW6rzcp7Ow/edit?usp=sharing


### Definizione di “Done” 
* codice senza errori
* codice documentato
* codice commentato
* codice testato in ogni sua funzione
* codice revisionato dagli altri membri del gruppo
* codice merged e committed


## SEZIONE SPRINT #1

### Goal
Implementare i servizi principali delle API, in modo da fornire una versione base della web app, fruibile anche se ancora incompleta. Il nostro obiettivo era implementare degli endpoint per gioco, home, login e registrazione, con le relative pagine nella web app, dando la possibilità all’utente di giocare sia in modalità anonima che loggandosi al proprio profilo.

### Sprint Planning 
Nel meeting abbiamo concordato facilmente quali fossero le funzionalità principali che era necessario implementare in questo Sprint. Abbiamo inoltre stimato in modo più specifico lo sforzo necessario per portare a termine i task che compongono ognuna di queste funzionalità.

### Sprint #1 Backlog
https://docs.google.com/spreadsheets/d/1gPPTeq6Gx3HKm4mnAwcAl2VFIzOqLgQp/edit?usp=sharing&ouid=109443687433953989983&rtpof=true&sd=true

### Sprint review
La demo del progetto relativa al primo sprint consiste in una versione semplificata dell’app finale. Comprende una schermata di home dalla quale è possibile vedere quale utente è connesso e avviare una nuova partita, una schermata di login e registrazione per poter salvare o recuperare il profilo e una schermata di gioco dalla quale sarà possibile giocare una partita. 

### Product backlog refinement 
Per il product backlog non sono state applicate variazioni rispetto a quanto previsto nel progetto iniziale, che si è rivelato adeguatamente definito e approfondito nell’analisi delle funzionalità richieste.

### Sprint retrospective 
Nel complesso lo sprint è stato svolto in maniera scorrevole senza particolari incidenti di percorso per quanto riguarda il lavoro in gruppo. Le funzionalità previste nello Sprint Backlog sono state completate interamente ad eccezione del punto relativo al recupero della password, che abbiamo preferito rinviare allo sprint successivo. Il calcolo iniziale delle tempistiche e dello sforzo richiesto per ogni punto si è rivelato abbastanza coerente rispetto al tempo effettivo impiegato per l’implementazione. 

## SEZIONE SPRINT #2

### Goal
Implementare i servizi delle API che erano rimasti esclusi dallo Sprint #1 per motivi di tempo, con l’obiettivo di ottenere una versione completa e funzionante dell’applicazione. Sono stati inclusi gli ultimi servizi strettamente funzionali al gioco:
* Aggiunta di un bottone per saltare il tempo rimanente nella fase di memorizzazione e nella fase di inserimento delle parole
* Possibilità di resettare la password tramite l’indirizzo email collegato all’account;
e servizi ulteriori che rendono l’applicazione più godibile e interessante:
* Selezione di una nazione di origine collegata al proprio account
* Salvataggio delle statistiche totali e relative alle singole partite precedenti dell’utente: partite terminate, punti realizzati e singoli round giocati con le rispettive parole inserite correttamente e parole sbagliate
* Salvataggio e visualizzazione delle classifiche, disponibili in modalità locale (classifica relativa alla nazione di origine selezionata) e in modalità globale (classifica comprendente i giocatori di tutte le nazioni)
* Possibilità di modificare alcune impostazioni: dimensione del font con cui compaiono le parole da memorizzare a schermo, volume del gioco e sound on/off
Il nostro obiettivo era completare gli endpoint per il gioco e il servizio di recupero password e successivamente implementare le funzionalità aggiuntive compatibilmente con il tempo disponibile.

### Sprint Planning
Nel meeting abbiamo stabilito che avremmo cominciato dai servizi più strettamente funzionali all’applicazione, in particolare dalla creazione del servizio per il recupero password, che avevamo incluso nel Backlog dello Sprint #1 ma non eravamo riusciti a implementare. Successivamente ci saremmo dedicati ai dati di gioco, ossia classifica e statistiche, e infine a servizi di personalizzazione dell’esperienza di gioco per l’utente, ossia impostazioni e preferenze.
 
### Test cases
https://docs.google.com/spreadsheets/d/1-YtDYYSRMbYqHEl5qYCedAKT5pkc6Nvmq_PbQyTqbaY/edit?usp=sharing

### Sprint #2 Backlog
https://docs.google.com/spreadsheets/d/1easNI34B0Gx_yf3Ysq9AqJ5HnV3WtNNaw1YUMK-ZgUs/edit?usp=sharing

### Sprint review
La versione finale dell’applicazione comprende la quasi totalità delle features che ci eravamo prefigurati. Oltre agli aspetti di gioco presenti nella demo consegnata al termine dello Sprint #1, abbiamo implementato con successo il salvataggio e la visualizzazione dei dati delle partite giocate, delle statistiche complessive di gioco e della classifica globale e locale dei migliori punteggi. Negli ultimi giorni disponibili siamo riusciti a implementare il dialog per la visualizzazione e modifica delle impostazioni e quello per la modifica della nazione di origine dell’utente, con la visualizzazione di tutte le nazioni disponibili con la relativa bandiera.
Abbiamo poi implementato i test per verificare il corretto funzionamento degli endpoint senza riscontrare particolari problemi. Abbiamo infine controllato e terminato di integrare la documentazione relativa alle API.

### Product backlog refinement
Per il product backlog non sono state applicate variazioni rispetto a quanto previsto nel progetto iniziale, che si è rivelato adeguatamente definito e approfondito nell’analisi delle funzionalità richieste.

### Sprint retrospective
Lo sprint è stato svolto in maniera efficiente e coerente rispetto alle aspettative per quanto riguarda il prodotto finale e la divisione del lavoro. La stima dei tempi e del carico di lavoro richiesto dai singoli task si è dimostrata attendibile nella maggior parte dei casi; alcuni dei task relativi alle funzionalità accessorie, come classifica e impostazioni, hanno richiesto più tempo di quello previsto. Questo sfasamento ci ha costretti a “sprintare” negli ultimi giorni per concludere tutto e a tralasciare l’implementazione delle preferenze per l’utente, fatta eccezione per la possibilità di cambiare la nazione di origine.
 
## SEZIONE FINALE

### Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato
https://drive.google.com/file/d/1zplF4FrA6d7N8L7KLSeiD-fWMjwENre5/view?usp=sharing

### Conclusioni
Il prodotto finale ha soddisfatto le nostre aspettative e previsioni. Il gruppo ha lavorato in maniera coesa e collaborativa e tutti hanno contribuito a ogni parte del progetto. Si è lavorato in modo individuale, in chiamata a distanza e, quando possibile, insieme in presenza. Quest’ultimo metodo di lavoro è stato il più fruttuoso: lavorare in compresenza stimola la produttività e permette di complementare l’uno le conoscenze dell’altro. L’esperienza è stata utile per comprendere le dinamiche di lavoro di un progetto, oltre che per fare pratica con gli aspetti tecnici dei linguaggi e dei framework utilizzati.



