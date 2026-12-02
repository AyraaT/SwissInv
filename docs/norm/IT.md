# Introduzione

## Scopo e obiettivi

Swiss Inv è uno standard di dati per il rilevamento e la descrizione armonizzati di componenti edilizi con potenziale di riuso e per lo scambio delle relative informazioni. L'obiettivo è creare una base di dati comune per i diversi attori e attrici del processo di riuso. Le informazioni sui componenti devono così poter essere rilevate, trasmesse e utilizzate più facilmente in diverse applicazioni digitali.

## Campo di applicazione e destinatari

Lo Swiss Inv tratta in particolare il rilevamento di componenti di riuso nell'ambito dell'audit di riuso e i requisiti per lo scambio delle informazioni così raccolte. Le altre fasi del processo di riuso, in particolare collocamento, logistica, progettazione e documentazione, sono considerate tramite singoli campi di dati armonizzati, ma non sono regolate in modo metodico ed esaustivo.

Il documento si rivolge a tutti gli attori che raccolgono, elaborano, verificano, gestiscono o trasmettono informazioni su componenti di riuso. Tra questi figurano in particolare committenti, auditor di riuso, progettisti, borse dei componenti edilizi nonché sviluppatori e gestori di piattaforme di collocamento e di altre applicazioni digitali.

## Struttura e utilizzo del documento

Il documento comprende la definizione della prestazione «audit di riuso», i requisiti per le interfacce digitali e un repertorio dei campi di dati. Il formato comune a questi ambiti di applicazione è il passaporto del componente.

## Sviluppo

Con Swiss Inv 2.0 viene sviluppata la struttura di dati pubblicata nel 2024. La revisione attuale riguarda soprattutto l'armonizzazione dell'audit di riuso, la rielaborazione del repertorio dei campi di dati e i requisiti per le applicazioni digitali.

I termini e le definizioni utilizzati nel presente documento corrispondono all'attuale stato delle conoscenze tecniche e possono essere adeguati nel corso dello sviluppo di Swiss Inv nonché in seguito a futuri requisiti normativi e regolamentari.

# Passaporto del componente e continuità dei dati

Nel contesto di Swiss Inv, un **passaporto del componente** è un insieme di dati strutturato relativo a un componente o a più componenti raggruppati. Le informazioni possono comprendere dati, foto e allegati rilevanti per il processo di riuso: dal rilevamento negli edifici di origine al collocamento e alla logistica, fino alla progettazione, alla valutazione e alla documentazione negli edifici di destinazione. Le informazioni dei passaporti dei componenti devono poter essere riprese e adeguate dai responsabili delle singole fasi del processo di riuso.

La strutturazione e il livello di osservazione dei componenti raggruppati in un passaporto del componente non sono finora prescritti in modo uniforme dallo Swiss Inv. Vanno scelti in funzione della fase del processo nonché della complessità e dell'entità dei componenti considerati. Le informazioni possono così essere raggruppate ad esempio per singoli componenti, per gruppi di componenti identici o secondo una strutturazione più grossolana. Una modifica della strutturazione o del livello di osservazione può essere opportuna nel corso del processo di riuso.

Finora Swiss Inv pone l'accento sull'armonizzazione del rilevamento dei componenti tramite l'audit di riuso e l'insieme di dati di base del repertorio dei campi di dati. Le altre fasi del processo sono finora considerate solo puntualmente da campi di dati armonizzati. La trasmissione e l'accessibilità il più possibile durevole delle informazioni nonché la paternità condivisa degli attori coinvolti devono favorire l'utilizzo dei passaporti dei componenti lungo l'intero processo di riuso. Swiss Inv non regola né l'obbligo di fornire dati o la loro confidenzialità, né le questioni di sovranità dei dati e di responsabilità.

Mentre il Digital Product Passport (DPP) fissa requisiti precisi per l'entità e la qualità delle informazioni, si concentra sul livello del prodotto da costruzione e prescrive diritti di accesso, nel passaporto del componente gli attori coinvolti possono definire in modo flessibile strutturazione, livello di osservazione, entità, qualità e accessibilità delle informazioni sui componenti, in funzione dell'avanzamento, delle risorse e della complessità del processo di riuso.

La definizione del termine «passaporto del componente» può essere adeguata nel corso dello sviluppo dello Swiss Inv, in particolare in seguito a futuri requisiti regolamentari, ad esempio della SIA.

# Audit di riuso

<!-- Le tabelle tra GENERIERT:START e GENERIERT:ENDE sono generate da tools/build.py a partire da data/core/audits/. Modificarle lì, non qui. Il resto del testo è redatto a mano. -->
## Scopo ed estensione

L'audit di riuso serve a rilevare i componenti edilizi esistenti interessati da una trasformazione o da una decostruzione e il cui riuso deve essere esaminato.

A tale scopo un rapporto raccoglie i dati del progetto, degli edifici e dei componenti. Questi dati devono servire da base per scegliere i componenti per i quali puntare a un collocamento presso acquirenti interni o esterni.

Se necessario, il rilevamento può essere svolto in due livelli. Il livello I è una stima sommaria volta a stabilire se la sostanza edilizia considerata si presta a un riuso e quindi a un rilievo approfondito nel livello II. Delimita inoltre i gruppi di componenti per i quali si raccomanda un rilievo approfondito nel livello II.

Il livello II è un rilievo approfondito dei componenti. Può essere scelto sulla base della raccomandazione del livello I o senza verifica preliminare. Il livello II ha lo scopo di selezionare i componenti idonei a un collocamento presso acquirenti.

## Livello di osservazione e strutturazione

Per strutturare l'audit di riuso occorre stabilire come l'intervento viene suddiviso in progetti, edifici e inventari dei componenti.

Occorre dapprima comunicare il più precisamente possibile il perimetro della sostanza edilizia interessata, compresi gli spazi esterni circostanti ed eventualmente le tappe di costruzione.

Raggruppare più edifici in un progetto è ad esempio opportuno quando gli edifici vengono decostruiti o trasformati nello stesso periodo e un inventario dei componenti comune può essere considerato per tutti gli oggetti.

Per ogni progetto i dati del progetto e i partecipanti vanno rilevati una sola volta secondo i [campi di dati Progetto](../dictionary/IT.md#campi-di-dati-progetto).

Per tutti gli edifici di un progetto i dati degli edifici vanno rilevati secondo i [campi di dati Edifici di origine](../dictionary/IT.md#campi-di-dati-edifici-di-origine). Per edifici ad esempio identici o collegati, possono essere raggruppati e indicati una sola volta. Le coordinate non sono obbligatorie.

L'estensione del rilevamento dei dati dei componenti differisce tra i livelli I e II dell'audit di riuso e risulta dalle sezioni seguenti. La strutturazione e i livelli di osservazione dei componenti non sono prescritti dallo Swiss Inv. Ulteriori informazioni si trovano nel capitolo «Passaporto del componente e continuità dei dati».

## Audit di riuso livello I: obiettivo e procedura

L'audit di riuso livello I serve a stimare in modo sommario il potenziale di riuso dell'inventario dei componenti di un edificio di origine. Consente una prima valutazione dell'opportunità e dell'entità di un esame approfondito. Si tratta in particolare di delimitare i gruppi di componenti rilevanti per un esame approfondito. Per un rilievo adeguato alle esigenze, gli obiettivi del committente e il perimetro della sostanza edilizia interessata dalla decostruzione dovrebbero essere comunicati al mandatario prima del sopralluogo.

Al termine dell'audit il committente riceve un rapporto che funge da base decisionale per le seguenti domande:

- Occorre svolgere un audit di riuso livello II per l'edificio di origine esaminato?
- Quali gruppi di componenti vanno rilevati e valutati in modo approfondito nell'ambito dell'audit di riuso livello II?

Al termine del rapporto, i risultati dovrebbero essere confrontati con gli obiettivi e le risorse del committente per decidere come procedere.

## Audit di riuso livello I: formato ed estensione

L'audit di riuso livello I comprende le seguenti sezioni:

- Dati del progetto: indicazioni sul progetto e sui partecipanti
- Introduzione: descrizione del progetto, obiettivi, scadenze, perimetro, basi (ad es. piani / rapporto sulle sostanze nocive) e procedura del mandatario
- Dati degli edifici: indicazioni sugli edifici di origine considerati
- Inventario dei componenti: rilievo sommario dei componenti in gruppi di componenti, compresa la raccomandazione a favore o contro un rilievo approfondito per ogni gruppo di componenti
- Conclusione: raccomandazione a favore o contro un audit di riuso livello II degli edifici di origine considerati, con motivazione

Il formato di consegna va concordato tra committente e mandatario. Si raccomanda di consegnare l'intero rapporto in formato PDF.

I dati del progetto e degli edifici vanno rilevati secondo la sezione «Livello di osservazione e strutturazione». Per il progetto e gli edifici di origine vanno rilevate almeno le informazioni della tabella seguente.

<!-- GENERIERT:START profil=stage-1 bereich=projekt -->
**Tabella: informazioni da rilevare su progetto ed edifici di origine nell'Audit di riuso livello I**

| Informazione | Obbligo | Campo | Chiave | Formato |
| --- | --- | --- | --- | --- |
| Nome del progetto | Obbligatorio | Nome del progetto | `projectName` | Testo libero (una riga) |
| Proprietario, committente e mandatario | Obbligatorio | Proprietario | `projectOwner` | Contatto |
|  |  | Committente | `projectAuditClient` | Contatto |
|  |  | Mandatario | `projectAuditor` | Contatto |
| Indirizzo dell'edificio di origine | Obbligatorio | Via | `donorBuildingStreet` | Testo libero (una riga) |
|  |  | Numero civico | `donorBuildingHouseNumber` | Testo libero (una riga) |
|  |  | Codice postale | `donorBuildingPostalCode` | Codice postale |
|  |  | Località | `donorBuildingCity` | Testo libero (una riga) |
| Paese dell'edificio di origine | Raccomandato | Paese | `donorBuildingCountry` | Codice paese secondo ISO 3166 |
| Dati dell'edificio secondo il REA e tipo di costruzione | Raccomandato | Classe d'opera | `donorBuildingGklas` | Elenco di selezione |
|  |  | Tipo di utilizzo | `donorBuildingGkat` | Elenco di selezione |
|  |  | Epoca di costruzione | `donorBuildingGbaup` | Elenco di selezione |
|  |  | Tipo di costruzione | `donorBuildingConstructionType` | Elenco di selezione |
|  |  | Anno di costruzione | `donorBuildingGbauj` | AAAA |
|  |  | Volume dell'edificio | `donorBuildingGvol` | Valore numerico [m³] |
|  |  | Superficie di piano | `donorBuildingGarea` | Valore numerico [m²] |
|  |  | Numero di piani interi | `donorBuildingGastw` | Valore numerico |
<!-- GENERIERT:ENDE -->

Poiché nell'audit di riuso livello I la strutturazione e le informazioni rilevate nell'inventario dei componenti sono sommarie, gli insiemi di dati dei componenti raggruppati sono denominati di seguito **gruppo di componenti** anziché passaporto del componente.

Per ogni gruppo di componenti vanno rilevate almeno le informazioni indicate come «Obbligatorio» nella colonna «Obbligo» della tabella seguente. Nella colonna «Campo» sono raccomandati campi idonei tra i [campi di dati Componenti di riuso](../dictionary/IT.md#campi-di-dati-componenti-di-riuso), da utilizzare per indicare tali informazioni.

L'**indicazione della quantità** dei gruppi di componenti può essere fornita in modo approssimativo come intervallo. Per garantire la leggibilità automatica dei limiti inferiore e superiore, i campi «Quantità (min)» e «Quantità (max)» devono essere indicati come valori numerici. Una quantità verificata può essere segnalata inserendo la stessa quantità in entrambi i campi.

Una **valutazione della contaminazione** in vista del riuso non fa parte dei requisiti minimi degli audit di riuso livello I. Il mandatario deve indicare nel campo «Perizia sulle sostanze nocive» se per l'edificio di origine del gruppo di componenti è disponibile una perizia sulle sostanze nocive. Le indicazioni supplementari sull'autore e sulla data della perizia nonché sul tipo e sul grado di contaminazione sono facoltative. Le conseguenze di una perizia sulle sostanze nocive per il riuso di un componente possono essere interpretate solo da specialisti delle sostanze nocive.

Le **altre caratteristiche** dei gruppi di componenti vanno rilevate come testo nel campo «Ulteriori informazioni» o in altri campi idonei. Per uno scambio di dati ottimale vanno privilegiati i campi standardizzati del repertorio dei campi di dati.

<!-- GENERIERT:START profil=stage-1 bereich=bauteile -->
**Tabella: informazioni da rilevare per gruppo di componenti nell'Audit di riuso livello I**

| Informazione | Obbligo | Campo | Chiave | Formato |
| --- | --- | --- | --- | --- |
| Denominazione breve | Obbligatorio | Denominazione | `name` | Testo libero (una riga) |
| eCCC-E | Obbligatorio | Codice eCCC-E | `ebkphCode` | Elenco di selezione |
|  |  | Denominazione eCCC-E | `ebkphLabel` | Testo libero (una riga) |
| Quantità, eventualmente approssimativa, con indicazione dell'imprecisione | Obbligatorio | Quantità (min) | `quantityMin` | Valore numerico |
|  |  | Quantità (max) | `quantityMax` | Valore numerico |
|  |  | Unità | `unit` | Elenco di selezione |
| Almeno una categoria di materiale | Obbligatorio | Categoria di materiale | `material` | Elenco di selezione (scelta multipla) |
| Ulteriori informazioni | Raccomandato | Ulteriori informazioni | `details` | Testo libero (più righe) |
| È disponibile una perizia sulle sostanze nocive? | Obbligatorio | Perizia sulle sostanze nocive | `pollutantReport` | Elenco di selezione |
| Raccomandazione a favore o contro un rilievo approfondito | Obbligatorio | Raccomandazione rilievo dettagliato | `recommendationDetailedAssessment` | Elenco di selezione |
<!-- GENERIERT:ENDE -->

Le definizioni e i formati dei campi di dati si trovano nel [repertorio dei campi di dati](../dictionary/IT.md).

## Audit di riuso livello II: obiettivo e procedura

L'audit di riuso livello II serve a preparare il collocamento dei componenti presso acquirenti interni o esterni. Per un rilievo adeguato alle esigenze, gli obiettivi del committente e il perimetro della sostanza edilizia interessata dovrebbero essere comunicati al mandatario prima del sopralluogo.

Al termine dell'audit il committente riceve un rapporto con un inventario dei componenti, sulla base del quale può scegliere quali componenti rendere visibili per il collocamento. Le informazioni rilevate devono poter essere riutilizzate almeno per un chiarimento informale delle esigenze presso potenziali acquirenti. A seconda delle strategie e dei canali di collocamento possono rendersi necessari chiarimenti di dettaglio supplementari sui componenti.

L'elaborazione delle strategie di collocamento, la gestione dei canali di collocamento e i chiarimenti supplementari per il collocamento non fanno parte dell'audit di riuso livello II. Queste prestazioni successive non sono standardizzate dallo Swiss Inv.

Al termine del rapporto, i risultati dovrebbero essere confrontati con gli obiettivi e le risorse del committente per decidere come procedere.

## Audit di riuso livello II: formato ed estensione

L'audit di riuso livello II comprende le seguenti sezioni:

- Dati del progetto: indicazioni sul progetto e sui partecipanti
- Introduzione: descrizione del progetto, obiettivi, scadenze, perimetro, basi (ad es. piani / rapporto sulle sostanze nocive) e procedura del mandatario
- Dati degli edifici: indicazioni sugli edifici di origine considerati
- Inventario dei componenti: rilievo approfondito di tutti i componenti in passaporti dei componenti, compresa la raccomandazione a favore o contro un collocamento per ogni passaporto del componente
- Conclusione: sintesi dei risultati

Il formato di consegna va concordato tra committente e mandatario. Si raccomanda di consegnare l'intero rapporto in formato PDF, l'inventario dei componenti rilevati in un formato di dati tabellare e i file immagine degli edifici e dei componenti.

I dati del progetto e degli edifici vanno rilevati secondo la sezione «Livello di osservazione e strutturazione». Per il progetto e gli edifici di origine vanno rilevate almeno le informazioni della tabella seguente.

<!-- GENERIERT:START profil=stage-2 bereich=projekt -->
**Tabella: informazioni da rilevare su progetto ed edifici di origine nell'Audit di riuso livello II**

| Informazione | Obbligo | Campo | Chiave | Formato |
| --- | --- | --- | --- | --- |
| Nome del progetto | Obbligatorio | Nome del progetto | `projectName` | Testo libero (una riga) |
| Proprietario, committente e mandatario | Obbligatorio | Proprietario | `projectOwner` | Contatto |
|  |  | Committente | `projectAuditClient` | Contatto |
|  |  | Mandatario | `projectAuditor` | Contatto |
| Indirizzo dell'edificio di origine | Obbligatorio | Via | `donorBuildingStreet` | Testo libero (una riga) |
|  |  | Numero civico | `donorBuildingHouseNumber` | Testo libero (una riga) |
|  |  | Codice postale | `donorBuildingPostalCode` | Codice postale |
|  |  | Località | `donorBuildingCity` | Testo libero (una riga) |
| Paese dell'edificio di origine | Raccomandato | Paese | `donorBuildingCountry` | Codice paese secondo ISO 3166 |
| Dati dell'edificio secondo il REA e tipo di costruzione | Raccomandato | Classe d'opera | `donorBuildingGklas` | Elenco di selezione |
|  |  | Tipo di utilizzo | `donorBuildingGkat` | Elenco di selezione |
|  |  | Epoca di costruzione | `donorBuildingGbaup` | Elenco di selezione |
|  |  | Tipo di costruzione | `donorBuildingConstructionType` | Elenco di selezione |
|  |  | Anno di costruzione | `donorBuildingGbauj` | AAAA |
|  |  | Volume dell'edificio | `donorBuildingGvol` | Valore numerico [m³] |
|  |  | Superficie di piano | `donorBuildingGarea` | Valore numerico [m²] |
|  |  | Numero di piani interi | `donorBuildingGastw` | Valore numerico |
| EGID e EGRID | Obbligatorio | EGID | `donorBuildingEgid` | Testo libero (una riga) |
|  |  | EGRID | `donorBuildingEgrid` | Testo libero (una riga) |
| Accesso | Obbligatorio | Accesso | `donorBuildingAccess` | Testo libero (più righe) |
<!-- GENERIERT:ENDE -->

Per ogni passaporto del componente vanno rilevate almeno le informazioni indicate come «Obbligatorio» nella colonna «Obbligo» della tabella seguente. Nella colonna «Campo» sono raccomandati campi idonei tra i [campi di dati Componenti di riuso](../dictionary/IT.md#campi-di-dati-componenti-di-riuso), da utilizzare per indicare tali informazioni.

La **quantità** dei componenti va indicata in modo preciso. Una quantità verificata può essere segnalata inserendo lo stesso valore in «Quantità (min)» e «Quantità (max)».

Una **valutazione della contaminazione** in vista del riuso dei componenti non fa parte dei requisiti minimi degli audit di riuso livello II. Il mandatario deve indicare in ogni passaporto del componente, nel campo «Perizia sulle sostanze nocive», se per i componenti interessati è disponibile una valutazione della contaminazione mediante perizia sulle sostanze nocive. Le indicazioni supplementari sull'autore e sulla data della perizia nonché sul tipo e sul grado di contaminazione sono facoltative. Le conseguenze di una perizia sulle sostanze nocive per il riuso di un componente possono essere interpretate solo da specialisti delle sostanze nocive.

Per ogni passaporto del componente deve essere fornita almeno una **foto principale**. Inoltre dovrebbero essere scattate almeno altre due foto che aggiungano informazioni utili su dettagli o viste d'insieme. L'attribuzione delle foto o degli altri allegati ai rispettivi passaporti dei componenti dovrebbe essere garantita da una denominazione adeguata dei file.

Oltre ai campi obbligatori, **altre caratteristiche** possono essere rilevate in campi supplementari idonei. Per uno scambio di dati ottimale vanno privilegiati i campi standardizzati del repertorio dei campi di dati.

<!-- GENERIERT:START profil=stage-2 bereich=bauteile -->
**Tabella: informazioni da rilevare per passaporto del componente nell'Audit di riuso livello II**

| Informazione | Obbligo | Campo | Chiave | Formato |
| --- | --- | --- | --- | --- |
| Denominazione breve | Obbligatorio | Denominazione | `name` | Testo libero (una riga) |
| ID del componente | Obbligatorio | ID del componente | `componentId` | Testo libero (una riga) |
| eCCC-E | Obbligatorio | Codice eCCC-E | `ebkphCode` | Elenco di selezione |
|  |  | Denominazione eCCC-E | `ebkphLabel` | Testo libero (una riga) |
| Ubicazione nell'edificio di origine | Raccomandato | Ubicazione nell'edificio di origine | `positionInDonorBuilding` | Testo libero (più righe) |
| Indicazione precisa della quantità | Obbligatorio | Quantità (min) | `quantityMin` | Valore numerico |
|  |  | Quantità (max) | `quantityMax` | Valore numerico |
|  |  | Unità | `unit` | Elenco di selezione |
| Dimensioni esterne del componente o dimensioni rilevanti specifiche della categoria | Obbligatorio | Dimensione esterna altezza | `dimensionZ` | Valore numerico [cm] |
|  |  | Dimensione esterna larghezza | `dimensionY` | Valore numerico [cm] |
|  |  | Dimensione esterna profondità / lunghezza | `dimensionX` | Valore numerico [cm] |
|  |  | Indicazioni libere sulle dimensioni | `dimensionNotes` | Testo libero (più righe) |
| Almeno una categoria di materiale | Obbligatorio | Categoria di materiale | `material` | Elenco di selezione (scelta multipla) |
| Ulteriori indicazioni sul materiale | Obbligatorio | Informazioni supplementari sul materiale | `materialNotes` | Testo libero (più righe) |
| Ulteriori informazioni | Raccomandato | Ulteriori informazioni | `details` | Testo libero (più righe) |
| È disponibile una perizia sulle sostanze nocive? | Obbligatorio | Perizia sulle sostanze nocive | `pollutantReport` | Elenco di selezione |
| Valutazione dello stato | Obbligatorio | Stato visivo | `visualCondition` | Elenco di selezione |
|  |  | Stato funzionale | `functionalCondition` | Elenco di selezione |
| Stima dell'onere di smontaggio | Obbligatorio | Onere di smontaggio | `demountability` | Elenco di selezione |
| Raccomandazione a favore o contro il collocamento | Obbligatorio | Raccomandazione collocamento | `recommendationDistribution` | Elenco di selezione |
| Motivazione della raccomandazione | Raccomandato | Spiegazione della raccomandazione | `recommendationNotes` | Testo libero (più righe) |
| Foto principale del componente | Obbligatorio | I file immagine e gli altri allegati non sono contenuti nel formato di dati tabellare; vanno consegnati separatamente |  |  |
| Almeno altre due foto d'insieme o di dettaglio | Raccomandato | I file immagine e gli altri allegati non sono contenuti nel formato di dati tabellare; vanno consegnati separatamente |  |  |
<!-- GENERIERT:ENDE -->

Le definizioni e i formati dei campi di dati si trovano nel [repertorio dei campi di dati](../dictionary/IT.md).

# Requisiti per le interfacce digitali

## Scopo e campo di applicazione

I requisiti per le interfacce digitali descrivono le condizioni per uno scambio di dati standardizzato tra diverse applicazioni digitali e tra gli attori coinvolti nel processo di riuso.

L'obiettivo è un flusso di dati continuo lungo l'intero processo di riuso: dal rilevamento dei componenti di riuso negli edifici di origine al collocamento e alla logistica, fino alla progettazione e alla documentazione negli edifici di destinazione.

Finora lo Swiss Inv pone l'accento sull'armonizzazione del rilevamento dei componenti di riuso tramite l'audit di riuso e il relativo insieme di dati di base. Le altre fasi del processo, come collocamento, logistica e documentazione, sono finora considerate solo in parte da campi di dati armonizzati nel repertorio.

I requisiti possono essere adeguati nel corso dello sviluppo dello Swiss Inv e degli standard digitali nonché in seguito a requisiti regolamentari. Ciò riguarda in particolare lo sviluppo dei Digital Product Passports (DPP) e l'integrazione nel BIM.

## Requisiti minimi e raccomandazioni complementari

Un'applicazione digitale può definire un'interfaccia di dati «compatibile Swiss Inv» se soddisfa i requisiti minimi della tabella seguente. Si raccomanda inoltre un elenco non esaustivo di misure per una compatibilità estesa.

**Tabella: confronto tra requisiti minimi ed estesi per le interfacce digitali**

| Tema | Requisiti minimi | Compatibilità estesa |
| --- | --- | --- |
| Estensione dei dati | Importazione ed esportazione di tutti i campi dell'insieme di dati di base dello Swiss Inv relativi ai componenti di riuso | Supporto di ulteriori campi standardizzati del [repertorio dei campi di dati](../dictionary/IT.md) dello Swiss Inv |
| Struttura dei dati | L'importazione e l'esportazione devono essere possibili almeno sotto forma di tabella piatta in formato CSV secondo RFC 4180 (virgola come separatore), che supporti i caratteri accentati tedeschi e francesi (ad es. codifica UTF-8); i campi che contengono virgole, virgolette o a capo sono racchiusi tra virgolette doppie; la prima riga contiene i titoli univoci dei campi (chiavi); l'estensione dei campi esportati dell'insieme di dati di base può essere ridotta fino all'identificazione del passaporto del componente (ID del componente o denominazione); l'ordine delle colonne è libero; ogni riga successiva corrisponde a un passaporto del componente | Per un flusso di dati continuo può essere opportuna un'interfaccia diretta con Excel o IFC; per garantire un'identificazione univoca tra sistemi si raccomanda di assegnare un UUID a ogni passaporto del componente; i campi relativi a edifici o contatti possono essere indicati per ogni passaporto del componente |
| Lingua | Le chiavi definite nel repertorio dei campi di dati devono essere supportate in importazione ed esportazione; il supporto delle traduzioni non è richiesto | Le traduzioni tedesche e francesi dei campi e dei valori degli elenchi di selezione possono essere lette e scritte in importazione ed esportazione; oltre all'elaborazione automatica, ciò migliora la leggibilità umana dei dati scambiati |
| Campi liberi | Non fanno parte dei requisiti minimi | Possono essere aggiunti campi supplementari non standardizzati; dovrebbero seguire il più possibile le convenzioni di denominazione delle chiavi; per evitare perdite di dati quando una struttura di dati estesa viene ridotta all'insieme di dati di base, può essere supportato un mapping delle informazioni di altri campi verso campi idonei dell'insieme di dati di base; ad esempio le informazioni dei campi «Colore» o «Peso» possono essere riunite nel campo «Ulteriori informazioni» |

# Repertorio dei campi di dati

## Scopo ed estensione

Il repertorio dei campi di dati definisce i campi armonizzati in Swiss Inv per la descrizione dei componenti di riuso nei passaporti dei componenti. Stabilisce per ogni campo una chiave tecnica univoca (key), una traduzione tedesca e francese, una definizione nonché il formato ed eventualmente gli elenchi di selezione ammessi.

Il repertorio dei campi di dati costituisce la base per un rilevamento uniforme e per uno scambio standardizzato di informazioni tra diversi attori e applicazioni digitali.

Comprende campi relativi ai componenti e ad altri oggetti di riferimento, ad esempio edifici di origine o partecipanti al progetto. Il repertorio comprende un insieme di dati di base e ulteriori campi. L'insieme di dati di base deve rimanere il più possibile costante nello sviluppo dello Swiss Inv, mentre gli ulteriori campi possono eventualmente essere rielaborati ed estesi a piccoli passi.

I campi e le definizioni del repertorio servono all'armonizzazione. Non stabiliscono in ogni caso quando o da chi un'informazione debba essere raccolta nel corso del processo di riuso. Il carattere vincolante e il campo di applicazione dei singoli campi risultano dai rispettivi requisiti e profili di applicazione di Swiss Inv.

Il [repertorio dei campi di dati](../dictionary/IT.md) completo, con tutti i campi e gli elenchi di selezione, è generato a partire dai dati di questo repository. I campi dell'insieme di dati di base vi sono indicati come «Nucleo», gli altri campi come «Estensione».

## Tipi di formato

I tipi di formato indicati nel repertorio dei campi di dati sono spiegati nella sezione [Formati](../dictionary/IT.md#formati) del repertorio.

## Convenzioni di denominazione delle chiavi

La struttura del repertorio dei campi di dati segue regole che dovrebbero essere riprese per l'estensione futura dei campi e per l'aggiunta libera di attributi non standardizzati.

- Ogni campo e ogni valore di un elenco di selezione è identificato da una chiave univoca. La chiave è in inglese e formattata in camel case.
- Per ogni campo esiste una traduzione tedesca e francese. Le traduzioni iniziano con una lettera maiuscola, ad eccezione di nomi propri come «eBKP-H», di unità come «m²» e simili.
- La chiave di un campo che aggiunge informazioni o spiegazioni a un altro campo e che ammette testo libero su più righe è formata dalla chiave del campo interessato e dal suffisso «Notes».
- L'attribuzione di un campo a un'entità è indicata da un prefisso. In assenza di prefisso il campo si riferisce al componente.

Esempi:

| Campo | Chiave |
| --- | --- |
| Categoria di materiale | `material` |
| Informazioni supplementari sul materiale | `materialNotes` |
| Nome del componente | `name` |
| Nome del progetto | `projectName` |
| Nome del proprietario del progetto | `projectOwnerName` |
| Nome del proprietario dell'edificio di destinazione | `receivingBuildingOwnerName` |

Elenco non esaustivo di prefissi possibili:

| Entità | Prefisso |
| --- | --- |
| Progetto | `project` |
| Edificio di origine | `donorBuilding` |
| Edificio di destinazione | `receivingBuilding` |
| Magazzino | `location` |
| Proprietario | `owner` |
| Progettista | `planner` |
| Committente dell'audit di riuso | `projectAuditClient` |
| Mandatario dell'audit di riuso | `projectAuditor` |
| Posizione principale di un componente | `parent` |
