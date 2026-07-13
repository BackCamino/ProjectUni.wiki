Il progetto è stato diviso in diversi package cercando di suddividere le responsabilità e seguendo il modello MVC.
# Controller 
Il controller contiene la classe  `GameEngine`, la classe ha la responsabilità di gestire la logica del programma, fa da connettore tra il model e la rappresentazione dei dati e la parte di View.
# Model
Il model è diviso in più sotto-package per migliorare la lettura del codice, le classi sono raggruppate insieme a simili o implementazioni.
## Career 
Ci sono classi per la gestioni di una carriera universitaria di uno studente, nel progetto viene poco gestita in quanto si tratta di un alpha e si svolge un solo esame. Le classi saranno più utili per nuove introduzioni di funzionalità.
## Consequences
Contiene la classi e le interfacce che servono per gestire e creare delle conseguenze. Le conseguenze sono qualcosa che vengono generate dopo una particolare azione e che modificano gli stati di altre. Sono state ideate due interfacce  `ConsequenceGenerator`, `ConsequencesApplier`, che offrono la capacità a chi le implementa di generare e applicare le conseguenze.


 `