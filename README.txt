v4.7.4 – Compact Liquid Glass
- Modulo movimento compatto; categoria e data affiancate, tutti i campi disponibili.
- Dopo inserimento il modulo rimane aperto, importo e descrizione si azzerano, tipo e categoria restano selezionati, data torna a oggi. Modifica esistente invariata.
- Separatore decimale punto, anche digitando virgola; controllo importi positivi con massimo due decimali.
- Versione del codice e verifica cache su richiesta nelle Impostazioni (messaggio al service worker).
- Database, chiavi storage, manifest, animazioni e percorso di avvio v4.7.3 invariati. Cache v474.
- Prima di aggiornare salvare backup JSON esterno. Non cancellare dati Safari.

TRACCIATORE SPESE REVAMPING – v4.7.3 Instant Launch

- Base v4.7.2. Archivio IndexedDB, schema, chiave e formato backup invariati.
- Avvio: lettura prioritaria del registro principale e metadati in una transazione coerente; Home mostrata solo con dati verificati. Interazioni sospese fino al completamento del controllo delle copie. Recupero completo in caso di anomalie.
- Copie identiche confrontate record per record con il registro verificato; le copie differenti sono validate come prima.
- Unica selezione dei movimenti nella Home; eliminato il round-trip JSON dei dati già decodificati. Importi iniziali subito visibili, animazioni nei cambi successivi invariate; neon e Analisi intelligente dopo l'avvio. Aggiornamento service worker differito.
- Cache v473, avvio cache-first invariato. Nessuna cancellazione dello storage finanziario.
- Test Chromium 393x852, archivi e service worker simulati per limiti dell'ambiente; download JSON/PDF e interfaccia effettivi. Recuperi e migrazione fallita verificati in simulazione. Resta necessario il collaudo sul dispositivo Safari/iOS.
- Prima di aggiornare salvare un backup JSON esterno. Caricare tutti i file estratti, non il backup personale. Non cancellare i dati dei siti web.

STORICO PRECEDENTE

AGGIORNAMENTO v4.7.2 — Adaptive Neon Glass
- Partenza dalla v4.7.1; dashboard invariata salvo bordo luminoso dinamico. Verde sotto l’80% del limite di spesa (entrate registrate meno target); arancione dall’80% fino a prima del 100%; rosso al 100% esatto o oltre, oppure se le entrate non bastano a coprire il target. Argento neutro se la privacy è attiva, il target non è impostato o il periodo non contiene entrate/uscite. Confronti in centesimi. Nessuna previsione di entrate future.
- Animazione CSS, luce lungo il perimetro in 8 secondi, sospesa fuori vista o quando la pagina è nascosta; rispetta la riduzione del movimento. Nessuna nuova impostazione, nessun accesso aggiuntivo al database in avvio; usa i totali già calcolati dalla Home. Apertura silenziosa della v4.7.1 conservata.
- Test Chromium 393 × 852 e 360 px, dati dimostrativi e I/O simulato: soglie esatte, modifica target, privacy, nuovo movimento, cambio periodo, navigazione, animazione fuori vista, riduzione movimento, tema scuro, download PDF e JSON. Nessun errore JavaScript nelle prove completate. Benchmark 7 avvii per versione con 4.000 movimenti: mediana lettura simulata → Home 32.9 ms (v4.7.1), 32.3 ms (v4.7.2); fase Home 9.0 e 9.2 ms. Non misura I/O reale né il tempo complessivo su iPhone. Da verificare Safari reale, cache e consumo batteria.
- Stesso database, schema, backup e funzioni. Cache v4.7.2. Prima di aggiornare salva il JSON esterno su iCloud Drive. Carica tutti i file nello stesso repository, apri ?v=4.7.2, chiudi e riapri la PWA. Non cancellare i dati web.

AGGIORNAMENTO v4.7.1 — Silent Fast Launch
- Verifica archivio silenziosa durante l’avvio normale; schermata di recupero visibile soltanto in caso di errore. Nessun dato mostrato o modificabile prima della validazione.
- Controlli delle tre copie mantenuti, con riuso della verifica solo per record identici; eliminazione delle scritture iniziali dovute esclusivamente alla navigazione; analisi intelligente differita dopo la Home.
- Stesso database, schema, backup e funzioni v4.7. Cache versionata v4.7.1.
- Test Chromium 393 × 852 con letture e scritture simulate: avvio normale, verifica invisibile, replica valida, tutte le copie danneggiate, navigazione e Bento Grid. Prova di esportazione aggiuntiva interrotta da timeout. Verificare su iPhone reale. Prima di aggiornare esportare un backup esterno.

AGGIORNAMENTO v4.7 — Financial Intelligence 2.0
- Analisi intelligente con sei schede Bento Grid espandibili una alla volta, Smart Advisor, disponibilità giornaliera e previsione finanziaria; calcoli locali e rispetto della privacy del saldo.
- Previsioni indicative, non garanzie; le ricorrenze non vengono registrate automaticamente come movimenti.
- Barra Liquid Glass sempre visibile durante lo scorrimento; lente e navigazione conservate.
- Stesso archivio IndexedDB della v4.6.1, nessuna nuova migrazione per chi proviene da tale versione.
- Test in Chromium a 393 × 852 px e 360 px di larghezza, con archivi simulati. Verificare su Safari reale. Prima di aggiornare salvare un JSON esterno.

AGGIORNAMENTO v4.6.1 — Silent Navigation
- Da v4.6: stesso database IndexedDB, schema, identificatori e copie di sicurezza. Nessuna nuova migrazione.
- Rimosso il banner temporaneo di salvataggio in corso. Il banner persistente compare solo in caso di errore, con Riprova salvataggio.
- Navigazione tra sezioni e mesi, apertura archivio e operazioni puramente grafiche non generano scritture finanziarie. Le preferenze reali, i movimenti e le ricorrenze continuano a essere salvati. Lo stato di navigazione resta in memoria durante la sessione; all'avvio resta la Home del periodo corrente.
- Conferma dei movimenti dopo la transazione invariata. Stato di avanzamento ancora disponibile nella diagnostica delle Impostazioni.
- Prima di aggiornare esportare un backup JSON esterno. Caricare il pacchetto completo senza cancellare i dati web.

Tracciatore Spese – v4.7 | Financial Intelligence 2.0

INSTALLAZIONE E MIGRAZIONE
1. Dalla versione attuale esporta il backup JSON completo e verifica che sia salvato in File/iCloud Drive.
2. Chiudi le altre schede e istanze dell'app. Carica tutti i file del pacchetto nella radice dello stesso repository GitHub Pages.
3. Apri online il link con ?v=4.7; poi chiudi e riapri dalla stessa icona Home. Al primo avvio può comparire una schermata di verifica mentre avviene la migrazione: non interromperla.
4. In Impostazioni > Dati e report verifica che l'archivio principale (IndexedDB) sia attivo, la copia locale aggiornata, e controlla i tuoi movimenti, budget, categorie e ricorrenze.
5. Esegui i test su iPhone: nuovo movimento, chiusura/riapertura, offline e download PDF. Effettua poi un backup JSON aggiornato.
Non cancellare i dati dei siti web, non disinstallare la PWA e non pubblicare mai i backup personali su GitHub. Non tornare direttamente a una vecchia versione: dopo la migrazione LocalStorage non contiene più l'archivio finanziario. Un eventuale ritorno richiede una procedura di ripristino da un JSON recente.

ARCHIVIAZIONE
- IndexedDB è l'archivio principale: movimenti conservati in record individuali, indice per data, metadati e impostazioni separati. Le scritture dei record sono incrementali: inserimenti, modifiche, eliminazioni. L'app confronta ancora i record in memoria e conserva l'ordine degli ID nei metadati; non tutte le analisi utilizzano ancora interrogazioni per indice.
- Migrazione dalla v4.5.2: verifica del vecchio LocalStorage e degli snapshot IndexedDB, scelta della copia valida secondo revisione, transazione unica per trasferire l'archivio. I vecchi snapshot sono rimossi nella stessa transazione; il vecchio LocalStorage viene rimosso solo dopo il completamento della transazione. Una piccola chiave di migrazione rimane nel LocalStorage.
- Replica dell'ultimo archivio e copia della revisione precedente, aggiornate nella stessa transazione. Richiesta di durabilità strict quando supportata; verifica di struttura, revisioni e checksum. In caso di errore di scrittura avviso persistente e pulsante Riprova. Il salvataggio dei movimenti viene confermato dopo la transazione. In caso di copie illeggibili, schermata di recupero senza sovrascrittura automatica. La cancellazione totale volontaria azzera anche la copia precedente.
- Richiesta di archiviazione persistente se supportata. Le tre copie appartengono allo stesso ambiente web: non sono un backup indipendente. Continua a salvare i JSON su iCloud Drive. Compatibilità del formato JSON mantenuta.

MODIFICHE RICHIESTE
- Esportazione PDF: Salva PDF esegue il download diretto del file A4; eliminato il pulsante duplicato Scarica direttamente e la condivisione PDF.
- Archivio Mesi: tutti gli anni chiusi all'apertura dell'app, espandibili manualmente. Le aperture sono conservate solo durante la sessione. Il Salvadanaio mantiene il comportamento precedente.
- Analisi intelligente / Prossime scadenze: elenco nominativo con data e importo, ordinato per scadenza, totale nei prossimi 7 giorni; nessuna modifica alle ricorrenze o ai movimenti.
- Design, Liquid Glass, periodo dicembre personalizzabile, backup, impostazioni e funzioni della v4.5.2 mantenuti. Cache versionata v4.7.

COLLAUDO E LIMITI
Test Chromium a 393 x 852 px: migrazione, recupero, errori di scrittura, apertura archivio mesi, scadenze, aggiunta movimenti, import/export JSON, PDF scaricato e verificato in formato A4. Prova con 60.000 movimenti dimostrativi e aggiunta del 60.001esimo: un solo record aggiunto nel registro principale, senza riscrivere gli altri. L'ambiente impedisce la navigazione su origini locali: per il collaudo sono stati simulati gli archivi e il service worker non è stato attivato. Non è un benchmark del dispositivo e non verifica il comportamento fisico di IndexedDB, la cache offline effettiva o il download nativo di Safari. Queste prove vanno confermate sul dispositivo. Usare una sola istanza dell'app per evitare conflitti; le scritture concorrenti vengono controllate tramite revisione.
L'anteprima HTML è il file dell'interfaccia, destinato a un'origine HTTP(S) idonea: il file aperto direttamente dal disco potrebbe non consentire IndexedDB.
