Il progetto è stato diviso in diversi package cercando di suddividere le responsabilità e seguendo il modello MVC.
# Controller 
Il controller contiene la classe  `GameEngine`, la classe ha la responsabilità di gestire la logica del programma, fa da connettore tra il model e la rappresentazione dei dati e la parte di View.
# Model
Il model è diviso in più sotto-package per migliorare la lettura del codice, le classi sono raggruppate insieme a simili o implementazioni.
## Career 
Ci sono classi per la gestioni di una carriera universitaria di uno studente, nel progetto viene poco gestita in quanto si tratta di un alpha e si svolge un solo esame. Le classi saranno più utili per nuove introduzioni di funzionalità.
## Consequences
Contiene la classi e le interfacce che servono per gestire e creare delle conseguenze. Le conseguenze sono qualcosa che vengono generate dopo una particolare azione e che modificano gli stati di altre. Sono state ideate due interfacce  `ConsequenceGenerator`, `ConsequencesApplier`, che offrono la capacità a chi le implementa di generare e applicare le conseguenze.
## Exam 
Contiene un interfaccia e una implementazione generica che raffigurano un esame, in questo stato dell'applicativo servono solo per indicare se l'esame può essere superato o meno. La capacità di dire se un esame è superato è stata affidata all'esame stesso in quanto lui sa le modalità e caratteristiche che servono per superarlo.
## Resource
Contiene degli oggetti che rappresentano risorse e valori che si sanno incrementare o decrementare per un determinato valore.
L'interfaccia `Resource` serve per non dipendere dalle astrazioni, essa dipende e implementa un `ValueAdjustable` un interfaccia che offre i comportamenti per incrementare un determinato valore. L'idea è che ci sono diverse risorse e hanno comportamenti diversi, utilizzando e implementando queste classi si potrà pensare a nuove risorse non previste al momento.
## Statistics
Per le statistiche dei valori prepostati che offrono dei privilegi futuri ai giocatori studenti. Per rispettare i principi soprattuto SOLID soprattutto l'OCP è stato ideato un factory per la creazione delle statistiche in base alla classe. In questo modo si potranno ideare e creare nuove classi future
## student 
Contiene le classi per la creazione di studenti e per la rappresentazioni degli studenti, son state pensate come interfacce per permettere in futuro di esserci diversi tipi di studenti, per esempio  `BotStudent`. Le implementazioni di queste interfacce attualmente rappresentato uno studente giocatore utilizzato nel gioco.
## Task 
Contiene tutto ciò che per il momento può rappresentare un task, ci sono più implementazioni.  `TaskUniversity` rappresenta un task collegato all'ambito accademico. L'interfaccia `Task` estende l'interfaccia 'ConsequenceGenerator' possedendo cosi la capacità di creare delle conseguenze in base ai propri dati. 
## Game
La classe `Game` rappresenta il gioco in corso, ha uno studente e possiede il tempo. Ha il compito e la responsabilità di rappresentare lo stato della partita.
#View 
Il package view contiene le classi controller dei file `FXML`. Oltre alle classi generiche per la gestione delle scene sono state ideate delle interfacce `Navigator` offre la possibilità di navigare all'interno delle diverse scene, `HasNavigator` indica che il controllerView che implementerà questa interfaccia è dotata di un Navigator. Allo stesso modo l'interfaccia `HasGameEngine` indica che il controllerView è dotato della classe `GameEngine`
# Persistence 
Il package persistence contiene attualmente un ulteriore sotto-package DOM dove sono inserire le due classi per la gestione della lettura e il caricamento di Course e Task nell'applicativo da file.