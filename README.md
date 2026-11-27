# MappaCaratteri

Prototipo della mappatura delle socie di Caratteri Cubitali APS: dove sono, che competenze hanno, in quali gruppi lavorano, quanto tempo possono dedicare.

**I dati in questa repository sono inventati.** Nomi, cognomi, bio e link non corrispondono a nessuna persona reale.

## Come si apre

1. Scarica `mappatura_socie_prototipo.html`.
2. Aprilo con doppio clic in Chrome, Edge, Firefox o Safari. Non serve internet.
3. La pagina chiede una password. Quella dei dati di esempio non è scritta qui: chiedila a chi cura la repository.

Il file non fa richieste di rete. I dati incorporati sono cifrati con la password.

## Con i dati veri

1. Prepara l'Excel con tre fogli (Soci, Risposte, Opzioni), come in `Caratteri_Cubitali_mappatura_DATI_DI_ESEMPIO.xlsx`.
2. Apri la pagina, entra con la password dei dati di esempio e vai su «Dati e controlli».
3. Carica il tuo Excel e leggi i controlli.
4. In «Crea un file protetto da password» scegli una password di almeno 12 caratteri e scarica il file nuovo.
5. Dai quel file alle socie. La password va data a voce o su un altro canale.

Non caricare mai in questa repository l'Excel vero né il file protetto con i dati veri. Il `.gitignore` blocca gli Excel e i csv, ma non basta da solo.

## Limiti

- Una sola password per tutte: chi la conosce vede tutto. Per togliere l'accesso a una persona serve un file nuovo con una password nuova.
- Se il file protetto circola, una password debole si può indovinare provando a ripetizione.
- Il pallino di ogni socia sta dentro la sua provincia e non indica l'indirizzo.
- Non provato con screen reader. Il controllo automatico (axe, WCAG 2.2 AA) non trova violazioni.
- Confini delle province: ISTAT 2016-2024, semplificati.
