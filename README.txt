Tracciatore Spese – v4.5.2 | Fast Launch & Data Protection

INSTALLAZIONE
1. Esporta un backup completo JSON e salvalo in File/iCloud Drive prima dell'aggiornamento.
2. Carica tutti i file del pacchetto nella radice dello stesso repository GitHub Pages.
3. Apri online l'app dal link con ?v=4.5.2; poi chiudila e riaprila dalla sua icona Home.
4. In Impostazioni > Dati e report controlla i due archivi e la modalità offline.
Non cancellare i dati dei siti web, non disinstallare la PWA e non pubblicare mai i backup personali su GitHub.

NOVITÀ
- La Home viene preparata per prima, le altre sezioni al momento dell'accesso. Le analisi intelligenti vengono elaborate dopo il primo rendering della Home.
- Cache versionata: HTML verificato prima dell'attivazione, apertura dalla cache della versione corrente, aggiornamenti tramite service worker senza ricaricamento forzato.
- LocalStorage mantiene la chiave storica. IndexedDB conserva la copia più recente e una precedente; checksum e revisione permettono di verificare e recuperare un archivio valido. La copia è asincrona: la voce di diagnostica indica se è aggiornata.
- In caso di archivio mancante/danneggiato, recupero automatico dalla copia valida se ancora disponibile; nessuna sovrascrittura automatica con archivio vuoto se il controllo fallisce. La cancellazione totale intenzionale azzera anche la copia di sicurezza.
- Richiesta di persistenza a iOS/browser, se supportata; non è una garanzia contro cancellazione o ripristino del dispositivo.
- Pulsante Salva backup JSON su File, con condivisione nativa quando disponibile e download come alternativa. Il salvataggio su iCloud Drive richiede una scelta dell'utente.

CONSERVATE
Design e animazioni Liquid Glass, inserimento nella Home, ricorrenze con fine opzionale, accredito dicembre personalizzabile, separatore decimale a punto, categorie fuori budget in alto, PDF A4 locale con selezione mese/anno e condivisione/download. Compatibilità con JSON precedenti. Nessuna trasmissione dei dati finanziari al server.

LIMITI
LocalStorage e IndexedDB appartengono allo stesso ambiente web: la cancellazione completa può eliminarli entrambi. Conservare un JSON esterno. Usare un'unica istanza dell'app per evitare modifiche contemporanee da più schede. L'anteprima HTML è per verifica locale e non sostituisce la PWA installata via HTTPS.
