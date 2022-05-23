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


