# 1. Scelta di un menu di navigazione
Si potrà scegliere tra tre diverse opzioni:
- nuova partita
- carica partita (non ancora disponibile)
- guida (non ancora disponibile)
# 2. Creazione del personaggio 
La creazione del personaggio non è solo un semplice inserisci nome del giocatore, ma si potrà scegliere tra genere, che ruolo interpretare (irrilevante ai fini del gioco) e quale classe giocare
# 3. Scelta delle classi 
La scelta delle classi creano le statistiche che il giocatore possederà
# 4. Gui del gioco 
La gui è formata in tre macro aree
## Area di sinistra 
Offre la possibilità di visionare le risorse e le caratteristiche del giocatore
## Area al centro 
In alto offre la possibilità di visionare lo stato del giorno corrente e i giorni rimanente all'esame. Al centro la lista dei task che il giocatore sceglie di svolgere durante il giorno, da ricordarsi che giornalmente si ha 24h. 
In basso i due pulsanti per avviare la giornata e per tentare l'esame, quest'ultimo si abiliterà il giorno dell'esame
## Area di destra
Offere la scelta tra diversi Task
# 5. Persistenza
Per quanto riguarda la persistenza si è optato per la tecnologia XML con il parser DOM, la si utilizza per il caricamento dei corsi che lo studente può seguire, al momento il gioco è un alpha e quindi si prende in automatico un solo corso pre-impostato. E per il caricamento dei Task. La scelta di utilizzare XML è avvenuta per la possibilità di controllare la qualità dei file tramite la tecnologia DTD.
Per il futuro si potrà salvare anche lo stato della partita utilizzando il json dato che si dovrà salvare solo i dati dello studente e il giorno della partita odierno e giorno all'esame.
