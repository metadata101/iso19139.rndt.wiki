# RNDT v2.0 — Implementazione in GeoNetwork 3.x

> **Nota sulla provenienza di questo documento.** Questo file è la trasposizione in Markdown del documento *“RNDT v2.0 — Implementazione in GeoNetwork 3.10.x”*, Ing. Emanuele Tajariol, GeoSolutions SAS, 18/09/2020, versione 1.00 ([PDF](https://raw.githubusercontent.com/wiki/metadata101/iso19139.rndt/docs/RNDT-2.0-Implementazione-GeoNetwork-3.10.x.pdf), [Google Doc](https://docs.google.com/document/d/1iYwASs_MbuLAmhsfEvuuh1yp0Q9NUZD3h0vM8Cdy8WI/edit)).
>
> Il contenuto è riportato fedelmente. Il documento originale fu scritto per la serie **3.10.x**; il plugin è stato successivamente allineato a **3.12.12** (`pom.xml` → parent `org.geonetwork-opensource.schemas:schemas:3.12.12`), e il nome di questo file riflette tale allineamento. Dove l’originale raccomanda esplicitamente la 3.10.6 la raccomandazione è lasciata com’era, con una nota.
>
> Per la versione 4.4.x fare riferimento a [RNDT 4.4.x](RNDT-4.4.x).

---

## Indice

- [Introduzione](#introduzione)
  - [Documenti correlati](#documenti-correlati)
  - [Nota sulle versioni](#nota-sulle-versioni)
  - [Tempistiche](#tempistiche)
- [Gestione codici](#gestione-codici)
  - [Invio file precedente](#invio-file-precedente)
  - [Codici usati](#codici-usati)
  - [Gestione dei codici alla creazione del metadato](#gestione-dei-codici-alla-creazione-del-metadato)
- [Migrazione dei metadati](#migrazione-dei-metadati)
  - [Migrazioni AgID](#migrazioni-agid)
  - [Adattamenti in GeoNetwork 2.10](#adattamenti-in-geonetwork-210)
  - [Migrazione da GeoNetwork 2.10](#migrazione-da-geonetwork-210)
  - [Caso d’uso: migrazione del catalogo Città Metropolitana di Firenze](#caso-duso-migrazione-del-catalogo-città-metropolitana-di-firenze)
  - [Alcuni esempi di risorse online](#alcuni-esempi-di-risorse-online)
- [Installazione e configurazione](#installazione-e-configurazione)
  - [Preparazione](#preparazione)
  - [Impostazioni](#impostazioni)
  - [Caricamento modelli](#caricamento-modelli)
  - [Caricamento thesauri](#caricamento-thesauri)
  - [Configurazione facets](#configurazione-facets)
  - [Impostazione iPA](#impostazione-ipa)
  - [Impostazione Logo](#impostazione-logo)
  - [Impostazione endpoint CSW per Ente](#impostazione-endpoint-csw-per-ente)
- [Note di implementazione](#note-di-implementazione)
  - [Sistema di riferimento](#sistema-di-riferimento)
- [Possibili errori riscontrati nella specifica](#possibili-errori-riscontrati-nella-specifica)
- [Note di sviluppo — Repositories](#note-di-sviluppo--repositories)

---

## Introduzione

Questo documento contiene alcune note relative all’implementazione di RNDT pubblicata nel 2020 come schema plugin in GeoNetwork 3.10.x.

### Documenti correlati

- Regole tecniche RNDT: <https://geodati.gov.it/geoportale/regole-tecniche-rndt> — in particolare le linee guida seguite in questa implementazione.
- Pagina dei documenti costituenti il Manuale RNDT: <https://geodati.gov.it/geoportale/manuale-rndt> — in particolare la *“Guida operativa alla compilazione dei metadati RNDT — v.3.0”*.
- Note sulle principali modifiche apportate allo standard RNDT dalla versione precedente alla 2.0: [Modifiche RNDT2011 → RNDT 2.0](Modifiche-RNDT2011-RNDT2.0) ([foglio originale](https://docs.google.com/spreadsheets/d/1tnabaCaYXNx2VgC5pkETP_-pIZKo9jk8JcINMt32AUM/edit))
- [Diagramma su come vengono gestiti i codici](images/312-diagramma-codici.png) ([originale](https://docs.google.com/drawings/d/1SSWctR-ThDTHnqcCWfXEGUzad-k6JvGXhkx7q7EIi2I))

### Nota sulle versioni

Il nuovo formato RNDT recepisce le modifiche apportate all’application profile INSPIRE dalla versione 1.3 alla versione 2.0.

Il documento *“Linee Guida recanti regole tecniche per la definizione e l’aggiornamento del contenuto del Repertorio Nazionale dei Dati Territoriali — Art. 59 c. 5 D.Lgs. n. 82/2005 e s.m.i.”*, “Versione bozza finale 12/05/2020”, non fa riferimento ad alcun numero di versione della specifica dei metadati.

Il documento *“Guida operativa per la compilazione dei metadati RNDT”* è passato dalla versione “v. 2.0” del 2014/07/25 alla versione “v. 3.0” del 2020/05/12.

Il documento “v. 2.0” riporta nella specifica dei metadati:

- `metadataStandardName` = “DM - Regole tecniche RNDT”
- `metadataVersionName` = “10 novembre 2011”

Il documento “v. 3.0” riporta nella specifica dei metadati:

- `metadataStandardName` = “Linee Guida RNDT”
- `metadataVersionName` = “2.0”

Nel testo la dicitura **RNDT2011** o **RNDTv1** è riferita alla prima versione, mentre **RNDT2.0** o **RNDTv2** è riferita alla seconda.

### Tempistiche

Il nuovo RNDT recepisce le modifiche alle Technical Guidelines INSPIRE dalla versione 1.3 alla versione 2.0. Nelle TG v2.0.1 del 2017-03-02 si nota:

> To facilitate a smooth transition from version 1.3 to version 2.0, a transitional period of 3 years has been defined, starting from 19 December 2016. During this period, the metadata records compliant with both version 1.3 and 2.0 implementations will be considered as “compliant with the INSPIRE Technical Guidelines for Metadata”. During the transitional period, the validator used in the INSPIRE geoportal will validate against and will provide validation reports for both versions 1.3 and 2.0. The better result will be used for the value of the compliance meter. After the transitional period, the geoportal will only validate against version 2.0.

Nei documenti citati (linee guida, guide operative) non c’è traccia di alcuna data limite per la messa in opera di cataloghi che seguano il nuovo standard RNDT2.0. Si suppone pertanto che i metadati pubblicati da cataloghi che implementino RNDT2011 siano ancora accettati dal Repertorio, ed eventualmente trasformati in automatico quando richiesto dal catalogo INSPIRE.

---

## Gestione codici

### Invio file precedente

Le nuove linee guida RNDT 2.0 rendono **opzionale** la gestione dell’“invio file precedente”.

La vecchia gestione (RNDT del 2011) prevedeva che le modifiche ad un metadato successive al suo invio al Repertorio dovessero essere applicate ad una copia del metadato stesso, creando un nuovo identificatore di file, e facendo puntare il `parentIdentifier` al `fileIdentifier` del metadato modificato. Questo genera diversi problemi:

- **la non persistenza del metadato**: se si ha come riferimento di un metadato il suo `fileIdentifier`, ma questo metadato è modificato secondo la procedura RNDT2011, si accederà sempre alla vecchia versione del metadato.
- **harvesting**: se il catalogo è harvestato da un ente esterno, saranno visibili tutte le versioni del metadato, cosa che potrebbe non essere desiderabile dall’ente esterno. Questo punto è risolvibile filtrando internamente al catalogo solo le versioni più recenti di ogni metadato, ma è comunque un workaround piuttosto invasivo.
- viene richiesto un **allineamento tra `fileIdentifier` e identificatore della risorsa**. Alla prima modifica del metadato (e assegnazione di un nuovo `fileIdentifier`) questo allineamento non sarà più vero, in quanto è richiesto che la risorsa mantenga il proprio id inalterato.
  - si potrebbe pensare di usare l’identificatore di risorsa come id da presentare all’esterno, dato che questo id deve essere persistente, ma le specifiche CSW AP ISO richiedono esplicitamente che l’id di un metadato sia il `fileIdentifier` (e non l’identificativo di risorsa).
- Come uso comune (GeoNetwork incluso) si usano i campi `fileIdentifier`/`parentIdentifier` per gestire la gerarchia di dataset e serie, benché questo uso non sia reso obbligatorio da alcuna specifica (infatti RNDT usa l’id di serie per creare questa gerarchia). Usare `fileIdentifier`/`parentIdentifier` come richiesto da RNDT porterebbe ad una errata rappresentazione della gerarchia all’interno dei cataloghi che usano questa convenzione.

Per questi problemi si ritiene più pratico e meno incline ad errori **non gestire la valorizzazione del `parentIdentifier`**.

### Codici usati

- **identificatore di metadato**
  - xpath: `gmd:MD_Metadata/gmd:fileIdentifier`
  - automaticamente generato alla creazione del metadato
  - contiene l’iPA dell’Ente responsabile del metadato come prefisso del codice
- **identificatore della risorsa**
  - xpath: `gmd:MD_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation/gmd:identifier/*/gmd:code`
  - alla creazione della risorsa è impostato uguale al file identifier
- **identificatore di serie**
  - xpath: `gmd:MD_Metadata/gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation/gmd:series/gmd:CI_Series/gmd:issueIdentification`
  - se è un metadato creato come figlio di un altro, impostato alla creazione
  - in output, se il campo non esiste, è impostato uguale all’identificatore della risorsa

### Gestione dei codici alla creazione del metadato

Si devono gestire i campi in tutti i path di creazione di un nuovo metadato:

- Importazione dei metadati di esempio
- Creazione di un metadato a partire da un metadato di esempio
- Creazione di un metadato a partire da un template
- Creazione di un metadato a partire da un metadato di catalogo
- Creazione di un metadato come child di un metadato esistente

---

## Migrazione dei metadati

### Migrazioni AgID

AgID ha reso disponibile una procedura per la migrazione di metadati dal formato RNDT2011 al formato 2.0. Oltre alla logica di funzionamento per il servizio web, è presente un XSL di trasformazione che, applicato ad un documento di metadato in versione RNDT2011, lo trasforma in un metadato compatibile RNDT2.0. Il file XSL è ricavabile a questo indirizzo: <https://github.com/AgID/rndt-md-converter/blob/master/function/__Transformation.xslt>

### Adattamenti in GeoNetwork 2.10

Lo schema plugin implementato per la versione 2.10 di GeoNetwork pubblica metadati nel formato RNDT nella versione 2011. GN2.10 gestisce i metadati RNDT mantenendo un formato interno non completamente compatibile RNDT; la piena compatibilità viene assicurata nel momento in cui il metadato viene estratto da GeoNetwork, sia tramite download manuale del file in formato XML, sia tramite CSW. La configurazione di GN2.10 con il plugin RNDT prevede infatti due servizi virtuali CSW, uno per la pubblicazione di metadati in formato ISO19139 (eliminando quindi particolari semantiche di RNDT, quali ad esempio la gestione dell’elemento `parentIdentifier`), e un altro per la pubblicazione di metadati in formato RNDT2011.

L’implementazione in GN2.10 dell’editing di metadati nel formato RNDT2.0 non è prevista, in quanto la 2.10 è ormai una versione totalmente obsoleta. Per ottenere da GN2.10 metadati compatibili con la nuova versione di RNDT, seppure non completi (vedi sotto), si può sfruttare il meccanismo di CSW virtuale, insieme al file XSL di trasformazione fornito da AgID. In questo modo, mantenendo l’editor esistente, si riesce ad esportare metadati compatibili con il nuovo formato; si potrà quindi posticipare ad un secondo momento la migrazione dell’infrastruttura a GeoNetwork 3.x e al nuovo plugin RNDT.

A completezza di informazione, si fa notare che la trasformazione del metadato nel nuovo formato RNDT2.0 può semplicemente esprimere in una nuova sintassi solo i dati che sono già stati compilati nell’editor di GeoNetwork. Ci sono tutta una serie di nuove informazioni, opzionali ma piuttosto importanti, che possono essere inserite nel metadato RNDT2.0 (es. dataset prioritari e territoriali) che non saranno popolate nei metadati trasformati in questo modo. Poiché queste nuove informazioni sono comunque espresse in ISO19139 seguendo il modello ISO19115, sarà sempre possibile aggiungerle al metadato usando i tab generici ISO19115, senza avere quindi le facilitazioni in editing presenti nel tab RNDT.

### Migrazione da GeoNetwork 2.10

Lo schema plugin implementato in GeoNetwork 2.10 era relativo allo standard RNDT2011. È servita quindi la compilazione del documento [Modifiche RNDT2011 → RNDT 2.0](Modifiche-RNDT2011-RNDT2.0) ([foglio originale](https://docs.google.com/spreadsheets/d/1tnabaCaYXNx2VgC5pkETP_-pIZKo9jk8JcINMt32AUM/edit)) per tracciare le modifiche principali tra le due versioni dello standard RNDT.

Nella colonna “note di migrazione” c’è una breve indicazione di come si intende migrare ogni campo in modo che aderisca alle nuove specifiche. In questa sezione si indicano ulteriori dettagli sulle modalità di migrazione.

#### id file precedente

Come indicato in una sezione precedente, in questa implementazione non si terrà conto della sequenzialità temporale degli invii dei file al Repertorio, essendo questa diventata opzionale. Nella migrazione il campo `parentIdentifier` del metadato sarà quindi **rimosso**.

#### ResponsibleParty

L’elemento “responsabile”, presente in vari punti del metadato, doveva fornire in RNDT2011 almeno uno tra telefono o sito web. Questo vincolo è stato rimosso. Siccome la nuova versione è meno restrittiva della precedente non verranno effettuate modifiche su questi campi.

#### Formato data

L’elemento “data”, presente in vari punti del metadato, in RNDT2011 poteva essere espresso sia nel formato `aaaa-mm-gg`, sia come `aaaammgg`. Nella versione RNDT2.0 è ammesso il solo formato `aaaa-mm-gg`. Questa migrazione di formato può essere implementata tramite trasformazione XSL.

> Nota: nella documentazione è rimasto un unico caso (data di pubblicazione del thesaurus) in cui è ammissibile il formato `aaaammgg`, ma è probabilmente un refuso.

### Caso d’uso: migrazione del catalogo Città Metropolitana di Firenze

#### Esportazione

Dal sito di origine <http://dati.cittametropolitana.fi.it/geonetwork> si effettua una ricerca senza filtri, premendo il bottone:

![Bottone Ricerca](images/312-cmf-ricerca.png)

Selezionare tutti i metadati pubblici, cliccando su “tutti”:

![Selezione di tutti i risultati](images/312-cmf-risultati.png)

Esportare quindi tutti i metadati tramite il bottone “azioni sulla selezione” → “Esporta (ZIP)”:

![Azioni sulla selezione](images/312-cmf-azioni-selezione.png)

#### Trasformazione

Una volta scaricato lo zip, decomprimerlo. Esplodendo lo zip, si ottiene una lista di directory, una per metadato:

```text
drwxrwxr-x 5 etj etj 4096 nov 20 17:23 cmfi:01db35f1-e189-4dbb-843e-e1f292487ed0/
drwxrwxr-x 5 etj etj 4096 nov 20 17:23 cmfi:0c9618bc-c477-4b5d-b463-bfe7b787a17b/
drwxrwxr-x 5 etj etj 4096 nov 20 17:23 cmfi:0ca823ec-6648-4ed2-adaf-14eb717e8281/
drwxrwxr-x 5 etj etj 4096 nov 20 17:23 cmfi:0e314a6b-b122-47d0-88e7-9aa67446fe8c/
...
```

Il contenuto di ogni singola directory contiene il metadato, il dato (se caricato in GeoNetwork) e alcune meta-meta informazioni, ossia di come il metadato è rappresentato internamente a GeoNetwork:

```text
$ tree cmfi:fff8e741-fc09-4260-bdca-7e7de03700c4/
cmfi:fff8e741-fc09-4260-bdca-7e7de03700c4/
├── info.xml
├── metadata
│   ├── metadata.iso19139.xml
│   └── metadata.xml
├── private
│   └── vulnerabilita_acquiferi.zip
└── public
```

La struttura della directory rappresenta un **MEF** (Metadata Exchange Format), ed è usata da GeoNetwork per trasportare dati e metadati. In pratica si potrebbero re-zippare le directory una per una, e chiedere a GeoNetwork di importare dato e metadato ivi contenuti; dovremo però eseguire alcune trasformazioni prima di poter usare tali metadati esportati.

Si potranno tranquillamente eliminare i file `metadata.iso19139.xml`, che rappresentano una versione ISO19139 del metadato, senza le specificità di RNDT1:

```bash
find -name metadata.iso19139.xml -exec rm -v {} \;
```

La procedura di importazione di GeoNetwork permette di specificare un file XSL di trasformazione prima di ingerire il file di metadati, ma questo verrà applicato **solo dopo** che GeoNetwork avrà tentato di stabilire a quale schema appartiene il metadato. Lo schema plugin `iso19139.rndt` dichiara di gestire i metadati che hanno uno specifico `metadataStandardName` e `metadataStandardVersion`, ma i valori usati da RNDTv1 e RNDTv2 sono diversi, per cui i metadati esportati e non “pre-trattati” saranno riconosciuti come file iso19115/19139 generici, e non saranno quindi applicate le customizzazioni specifiche del plugin rndt.

Si dovranno quindi trasformare manualmente i metadati prima di poterli ingerire in GeoNetwork. La trasformazione può essere effettuata tramite un file xsl. AgID ha messo a disposizione un file per questo scopo. Se ne può trovare una versione con alcuni fix applicati a questa URL: <https://raw.githubusercontent.com/geosolutions-it/C024-CMF/main/xsl/conversion/import/rndt1-to-rndt2.xsl>

Questo file può essere usato, su linea di comando, con motori xsl che supportino XSLT 2.0. Una di queste librerie è saxon. Su Ubuntu può essere installato con:

```bash
apt-get install libsaxonb-java
```

Per convertire tutti i metadati dal file zip decompresso, entrare nella directory dove si trovano tutte le directory dei metadati e lanciare il comando (tutto su una unica riga):

```bash
for file in $(find -name metadata.xml); do echo CONVERTING $file; java -cp /usr/share/java/saxonb.jar net.sf.saxon.Transform -xsl:PATH_AL_FILE_XSL/rndt1-to-rndt2.xsl -s:${file} -o:/tmp/metadata_xsl_temp ; mv /tmp/metadata_xsl_temp ${file} ; done
```

Una volta che i file xml sono stati convertiti a RNDTv2, creare gli zip per ogni singola directory:

```bash
for dir in cmfi\:* ; do zip -r ../mefs/${dir}.zip $dir ; done
```

In questo esempio è presente una directory `/mefs` dove sono stati creati gli zip file.

#### Importazione

I file andranno quindi trasferiti in una directory sul server dove gira GeoNetwork.

Su GeoNetwork loggarsi come amministratore ed andare su **“Contribuisci” → “Importa nuovi record”**. Selezionare la modalità **“Importa un insieme di file da una cartella sul server”**.

![Importa nuovi record](images/312-importa-record.png)

Inserire il percorso ai file zippati sul server, e selezionare il gruppo al quale i metadati appartengono. Dato che in questo passaggio non c’è un mapping automatico fra gli id/iPA del metadato ed i relativi gruppi, ma va selezionato esplicitamente il gruppo di appartenenza, se si stanno migrando metadati relativi a diversi Enti si dovrà **ripetere la procedura di importazione per ogni singolo Ente**, selezionando di volta in volta la directory contenente i soli dati dell’Ente da importare e il gruppo di assegnazione opportuno.

Premere il bottone “Importare” per lanciare la procedura di importazione.

#### Review dei metadati

Come riportato in una sezione precedente, si fa notare che la trasformazione del metadato nel nuovo formato RNDTv2 esprime semplicemente in una nuova sintassi le informazioni già presenti nel documento di metadati esistente. Ci sono tutta una serie di nuove informazioni, opzionali ma piuttosto importanti, che possono essere inserite nel metadato RNDTv2 (es. dataset prioritari e territoriali) che non saranno popolate nei metadati trasformati in questo modo. Rivedere a questo proposito il paragrafo §1.6 della Guida operativa.

Si fa presente che i thumbnail vanno rieditati, in quanto anche nell’istanza sorgente (<http://dati.cittametropolitana.fi.it/geonetwork/>) non sembrano correttamente impostati.

### Alcuni esempi di risorse online

Come riportato in altre sezioni di questo documento, applicando strettamente le attuali specifiche RNDT non ci sono abbastanza informazioni nel documento di metadato per capire come interrogare un servizio WMS per visualizzare all’interno di un client di mappe il layer documentato. Riportiamo quindi di seguito alcuni esempi di risorsa online che permettano al documento di metadato di essere sia conforme a RNDT e alle varie raccomandazioni, sia di riportare le informazioni utili ad un client di mappe.

Si fa notare che, laddove non indicato esplicitamente nelle note del singolo esempio, gli esempi **non hanno alcuna validità ufficiale** e vengono qui riportati solo per avere qualche valore di riferimento nei casi più comuni.

#### Layer WMS, getCapabilities

| | |
|---|---|
| URL | URL WMS completa della chiamata con `request=getCapabilities` |
| Protocollo | Web Map Service (WMS) |
| Profilo | Servizio di consultazione |
| Descrizione | access point (fisso per tutte le risorse online di dataset) |

*Esempio ufficiale.* Questo tipo di risorsa online è inutilizzabile ai map client (non dice qual è il layer) ma consente di rispettare la Raccomandazione 1.9. Risorsa da usare sia per vettoriali che raster. Questo elemento per essere conformi alla raccomandazione 1.9, ma non se ne vede un uso effettivo.

#### Layer WMS, getMap

| | |
|---|---|
| URL | URL WMS completa della chiamata con `request=getMap` e `layer=nomelayer` |
| Protocollo | Web Map Service (WMS) |
| Profilo | Servizio di consultazione |

Questo elemento è l’unico utilizzabile per poter visualizzare il layer in un client di mappe. Dalla URL di questa risorsa è possibile parsare il layer documentato in questo metadato. La URL non segue alcun requisito o raccomandazione, ma non va contro alcun requisito. Risorsa da usare sia per vettoriali che raster. Da aggiungere per poter visualizzare il layer nel map client.

#### Scaricamento tramite WFS

| | |
|---|---|
| URL | URL WFS completa della chiamata con `request=getFeature` e `featureType=nomelayer` |
| Protocollo | Web Feature Service (WFS) |
| Profilo | Servizio di scaricamento |

*Esempio ufficiale.*

#### Scaricamento file (es.: file ZIP)

| | |
|---|---|
| URL | link al file |
| Protocollo | `WWW:DOWNLOAD-1.0-http--download` |
| Profilo | Servizio di scaricamento |

Il protocollo indicato non è riconosciuto da INSPIRE, ma è introdotto informalmente da AgID (viene usato nell’XSL ufficiale di conversione da RNDT1 a RNDT2).

#### Link a KMZ

| | |
|---|---|
| URL | Link al file KMZ |
| Protocollo | `WWW:DOWNLOAD-1.0-http--download` |
| Profilo | Servizio di consultazione |

Il profilo è consultazione (view) e non scaricamento perché non è uno scaricamento del dato effettivo. Il KMZ è però un file scaricabile, e da qui il protocollo.

#### Link a pagina esterna con ulteriori informazioni

| | |
|---|---|
| URL | Link alla pagina |
| Protocollo | `WWW:LINK-1.0-http--link` |
| Profilo | Altri servizi |

Il protocollo indicato non è riconosciuto da INSPIRE, ma è introdotto informalmente da AgID.

#### Link a pagina esterna con client di visualizzazione

| | |
|---|---|
| URL | Link alla pagina |
| Protocollo | `WWW:LINK-1.0-http--link` |
| Profilo | Servizio di consultazione |

Il protocollo indicato non è riconosciuto da INSPIRE, ma è introdotto informalmente da AgID.

---

## Installazione e configurazione

### Preparazione

#### File .war preconfigurato

L’installazione di GeoNetwork con plugin RNDT può essere effettuata tramite l’uso del file `geonetwork.war` fornito, che è composto a partire da:

- un GeoNetwork 3.10.x con tutte le modifiche necessarie al plugin
- il plugin rndt, che comprende tutto ciò che si trova nella repository github, ossia
  - una parte di codice e configurazione spring (contenuti nel file `.jar`)
  - lo schema XSD, e diversi file XML e XSD
- alcuni file di configurazione non esternalizzabili (facet, XSL globali e relative localizzazioni) e che possono considerarsi customizzazioni. Per riferimento, tali file si possono trovare nella repository <https://github.com/geosolutions-it/C024-CMF>.

#### Installazione da GeoNetwork ufficiale

Se non si vuole usare il file preconfigurato, si può installare il plugin RNDT a partire da:

- file `geonetwork.war` ufficiale, reperibile sulla pagina SourceForge del progetto. **Si raccomanda di usare la versione 3.10.6**, in quanto le versioni precedenti mancano di alcune modifiche indispensabili. Le versioni successive (3.12.x) non sono state testate, mentre le versioni 4.x sono incompatibili.
  > *Nota (aggiornamento):* il plugin è stato successivamente allineato alla 3.12.12 — vedi il `pom.xml` sul branch `master`. Per le versioni 4.4.x, che richiedono un porting vero e proprio, vedere [RNDT 4.4.x](RNDT-4.4.x).
- il plugin rndt che si trova nella repository github. Si possono ottenere i due file già assemblati (`iso19139.rndt.tar.gz` e `schema-iso19139.rndt-3.7.jar`) nella pagina della release v1.0.

Una volta ottenuti i file, decomprimere il file `geonetwork.war` in una directory, a cui faremo riferimento come `WAR_ROOT`.

- Il file `schema-iso19139.rndt-3.7.jar` va copiato in `WAR_ROOT/WEB-INF/lib/`
- Il file `iso19139.rndt.tar.gz` va decompresso nella directory `WAR_ROOT/WEB-INF/data/config/schema_plugins/`

Una volta fatto, nella directory `schema_plugins` avremo:

```text
csw-record
dublin-core
iso19110
iso19115-3.2018
iso19139
iso19139.rndt
```

A questo punto potremo ricreare il file `geonetwork.war` a partire dalla directory `WAR_ROOT` o usare la directory stessa nel container java.

### Impostazioni

**Console di amministrazione → Impostazioni → Impostazioni:**

- Nel pannello **“Configurazione direttiva INSPIRE”**:
  - abilitare la casella di controllo “INSPIRE”
  - “URL esterno per la validazione INSPIRE”: premere il bottone “Use INSPIRE validator” in modo che venga impostata la URL del validatore esterno.
- Nel pannello **“XLink metadati”**:
  - nel campo “Elementi da ignorare durante la risoluzione XLink”, aggiungere `unitsSystem`, `verticalCRS` ai valori di default `operatesOn,featureCatalogueCitation,Anchor,source`

### Caricamento modelli

**Console di amministrazione → Metadati e modelli → Metadati e modelli:**

- Selezionare la casella di “RNDT v2.0 (Basato su iso19139:2007) (`iso19139.rndt`)”
- Selezionare altri eventuali standard di metadati se necessari
- Premere “Carica i modelli per gli standard selezionati”

### Caricamento thesauri

**Console di amministrazione → Sistemi di classificazione → Thesaurus:**

**Aggiungi thesaurus → Dal registro [INSPIRE].** Caricheremo i seguenti thesauri dal registro INSPIRE (si consiglia di selezionare almeno le lingue “it” e “en”):

- Registro delle categorie tematiche di INSPIRE
- INSPIRE metadata code list register → Ambito di applicazione territoriale
- INSPIRE metadata code list register → Classificazione dei servizi di dati territoriali
- INSPIRE metadata code list register → Tipo di servizio di dati territoriali

**Aggiungi thesaurus → Da URL.** I registri elencati qui di seguito, contrassegnati con `(*)`, sono richiesti da RNDT ma i corrispondenti file nel registro ufficiale INSPIRE (li si trova come “INSPIRE metadata code list register”) non hanno correntemente traduzioni per la lingua italiana. Nella pagina di rilascio del plugin in github ci sono i relativi file `.rdf` post elaborati come da descrizione nel seguito di questa sezione:

- Conditions Applying To Access and Use `(*)`
- INSPIRE priority data set `(*)`
- Limitations on public access `(*)`
- INSPIRE protocol values `(*)`
- Tipo di servizio di dati territoriali
- Online description code `(*)`
- Registro dei dati di interesse generale per il RNDT: `rndt-all1.rdf`
- INSPIRE metadata code list register — Altri: Classificazione dei servizi di dati territoriali (vedi sotto)

**Thesaurus da caricare manualmente:**

- iPA `amministrazioni.rdf` (vedi sotto)

**Thesaurus da rimpiazzare:**

- Come per altri thesauri caricati nei passi precedenti, anche il thesaurus `regions.rdf`, precaricato in GeoNetwork, manca delle voci in italiano. Per visualizzare le label delle regioni geografiche quando si seleziona la lingua italiana, si dovrà eliminare il thesaurus “Continent, countries, …” e caricare il file `regions.rdf` dalla repository github (ricordarsi di impostare la tipologia di thesaurus a “luogo”).

#### Manipolazione thesauri

Molti dei thesauri necessari citati precedentemente rendono disponibili solamente le voci in lingua inglese. GeoNetwork necessita che i thesauri forniscano le voci nella lingua selezionata dall’utente; in mancanza di ciò alcuni messaggi all’utente potrebbero essere fuorvianti a causa della mancanza di etichette, o alcune procedure interne potrebbero addirittura fallire in modi più o meno gravi.

Si è pertanto resa necessaria una procedura che, in mancanza di voci dei thesauri in una determinata lingua, ne creasse degli elementi fittizi a partire da una lingua con termini localizzati nel thesaurus. In pratica si andranno a generare voci con localizzazione fittizia italiana copiandole dalle voci inglesi, sempre presenti nei thesauri necessari ad RNDT.

GeoNetwork salva i file scaricati in una sua directory interna:

```bash
find /var/lib/tomcat/geonetwork/gn -name '*.rdf'
```

```text
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeutheme-theme.rdf
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeumetadatacodelistSpatialScope-SpatialScope.rdf
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeumetadatacodelistSpatialDataServiceCategory-SpatialDataServiceCategory.rdf
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeumetadatacodelistConditionsApplyingToAccessAndUse-ConditionsApplyingToAccessAndUse.rdf
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeumetadatacodelistPriorityDataset-PriorityDataset.rdf
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeumetadatacodelistLimitationsOnPublicAccess-LimitationsOnPublicAccess.rdf
.../data/config/codelist/external/thesauri/theme/httpinspireeceuropaeumetadatacodelistSpatialDataServiceType-SpatialDataServiceType.rdf
.../data/config/codelist/external/thesauri/place/regions.rdf
.../data/config/manual_backup_schema_plugins/iso19139/schema2007/gml/gml_32_geometries.rdf
.../data/config/schema_plugins/iso19139/schema2007/gml/gml_32_geometries.rdf
```

Useremo una trasformazione XSL per aggiungere le voci fittizie. Creare il file `add_ita.xsl` con questo contenuto:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.1"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns:skos="http://www.w3.org/2004/02/skos/core#"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    <xsl:template match="@*">
        <xsl:copy/>
    </xsl:template>

    <xsl:template match="node()">
        <xsl:copy>
            <xsl:apply-templates select="@*|node()"/>
        </xsl:copy>
        <xsl:variable name="elname" select="name()" />
        <xsl:if test='@xml:lang="en" and count(../*[name()=$elname and @xml:lang="it"])=0'>
            <xsl:text>&#xA;    </xsl:text>
            <xsl:element name="{name()}" namespace="{namespace-uri()}">
                <xsl:attribute name="xml:lang">it</xsl:attribute>
                <xsl:value-of select='text()'/>
            </xsl:element>
        </xsl:if>
    </xsl:template>

</xsl:stylesheet>
```

Fare il backup del file che si intende modificare:

```bash
cp .../thesauri/theme/httpinspireeceuropaeumetadatacodelistPriorityDataset-PriorityDataset.rdf \
   .../thesauri/theme/httpinspireeceuropaeumetadatacodelistPriorityDataset-PriorityDataset.rdf_ORIG
```

Applicare la trasformazione tramite il comando:

```bash
xsltproc add_ita.xsl FILE_INPUT > FILE_OUTPUT
```

Dopo aver modificato i file RDF si dovrà **riavviare GeoNetwork** per permettergli di leggere i nuovi contenuti.

#### Thesaurus: “Classificazione dei servizi di dati territoriali”

Da specifiche, questo thesaurus deve generare un elemento `descriptiveKeywords` che abbia thesaurus con titolo *“REGOLAMENTO (CE) N. 1205/2008 DELLA COMMISSIONE del 3 dicembre 2008 recante attuazione della direttiva 2007/2/CE del Parlamento europeo e del Consiglio per quanto riguarda i metadati”* (§4.1.2.1).

GeoNetwork imposta il titolo del thesaurus come indicato nel file rdf relativo, che, se scaricato da registro INSPIRE, assume il valore “Classificazione dei servizi di dati territoriali”. Si fornisce di conseguenza un file rdf alternativo a quello INSPIRE in modo che venga impostato nel metadato il valore indicato dalle specifiche RNDT.

Poiché questo thesaurus serve però anche per altri campi nella sua versione conforme a INSPIRE, si dovrà caricare **anche** il thesaurus ufficiale con titolo “Classificazione dei servizi di dati territoriali”.

#### Thesaurus: Indice della pubblica amministrazione

Si dovrebbe manutenere localmente il thesaurus degli iPA, con almeno gli Enti gestiti dal catalogo locale. Le etichette degli Enti lette da questo thesaurus sono usate per il faceting nella schermata di ricerca. Nel caso un Ente non sia compreso nel thesaurus locale, l’etichetta non verrà visualizzata, ma ne verrà mostrato l’iPA, come nel seguente esempio:

![Facet PA con codice iPA non risolto](images/312-facet-pa.png)

Si fa presente che, caricando il thesaurus da file esterno, **non sarà possibile modificarne gli elementi**; si consiglia pertanto di creare il thesaurus manualmente:

- Amministrazione → thesaurus → aggiungi thesaurus → Nuovo thesaurus
- Impostare:
  - **Titolo**: `Indice Pubblica Amministrazione`
  - **Identificatore**: `amministrazioni.rdf`
    - *È fondamentale mantenere questo identificatore*, altrimenti le procedure interne non sapranno come indicizzare i metadati.
  - **Tipo di thesaurus**: `Theme`
  - **Namespace**: `https://www.geosolutionsgroup.com/ipa`
- Creare qualche voce, ad esempio:
  - Etichetta `Comune di Firenze`, identificatore `https://www.geosolutionsgroup.com/ipa#c_d612`
  - Etichetta `Regione Toscana`, identificatore `https://www.geosolutionsgroup.com/ipa#r_toscan`

![Thesaurus Indice Pubblica Amministrazione](images/312-thesaurus-amministrazioni.png)

> In GeoNetwork 4.4 questo vincolo non vale più: un thesaurus caricato da file **è** editabile se caricato con `type=local`. Vedi [RNDT 4.4.x](RNDT-4.4.x).

### Configurazione facets

La configurazione della lista delle facets viene applicata automaticamente quando si usano i file dalla repository <https://github.com/geosolutions-it/C024-CMF>.

Le modifiche apportate sono nel file `WEB-INF/config-summary.xml`:

- creare due elementi `facet` dentro l’elemento `facets`, uno per l’iPA e uno per la PA:

  ```xml
  <facet name="pubblicaAmministrazione" indexKey="pa" label="pubblicaAmministrazione"/>
  <facet name="iPA" indexKey="ipa" label="iPA"/>
  ```

- aggiungere un elemento `item` per ciascuna facet dentro gli elementi `summaryTypes` di interesse:

  ```xml
  <item facet="pubblicaAmministrazione"/>
  ```

Serve poi ricreare l’indice Lucene (**Amministrazione → Strumenti → Ricostruisci indice**).

> In GeoNetwork 4.4 `config-summary.xml` non esiste più e le facet sono configurate in database via interfaccia di amministrazione. Vedi [RNDT 4.4.x § Configurazione facets](RNDT-4.4.x#configurazione-facets).

### Impostazione iPA

Il codice iPA deve essere definito nel campo **descrizione del Gruppo** cui è associato. GeoNetwork riconoscerà una descrizione del gruppo come identificativo iPA se inizia con `iPA:` e termina con `:`. Tra il prefisso `iPA:` e l’ultimo `:` è consentita la presenza di ulteriori `:`. Saranno dunque possibili i formati seguenti:

- `iPA:{codiceiPA}:`
- `iPA:{codiceiPA}:{codiceEnte}:`

Per editare i gruppi, andare in **Console di amministrazione → Utenti e Gruppi → Gestisci Gruppi**. Creare un nuovo gruppo o editarne uno esistente.

![Descrizione gruppo con codice iPA](images/312-gruppo-ipa.png)

### Impostazione Logo

Andare nella schermata **Console di amministrazione → Utenti e Gruppi → Gestisci Gruppi**. Selezionare il gruppo per il quale si desidera impostare il Logo. Nella schermata di aggiornamento del gruppo individuare la sezione logo:

![Sezione logo del gruppo](images/312-gruppo-logo.png)

e caricare un logo o selezionarlo dalla dropdown di quelli già presenti. Assicurarsi che nelle impostazioni sia spuntata la checkbox **“Preferisci il logo del gruppo”**:

![Preferisci il logo del gruppo](images/312-preferisci-logo-gruppo.png)

Il logo definito per il gruppo apparirà ora sia nella lista dei risultati di ricerca che nella scheda di dettaglio del metadato.

Se il gruppo in cui si è impostato il logo già contiene dei metadati, si dovrà **re-indicizzare il catalogo**.

### Impostazione endpoint CSW per Ente

> Si fa presente che i virtual CSW stanno per essere deprecati a favore della gestione a sotto-portali qui riportata.

#### Creazione metadato servizi CSW

Creare un metadato servizi per il CSW dell’Ente. I campi come Titolo, Descrizione, punto di contatto, parole chiave e vincoli saranno restituiti nella `GetCapabilities` del servizio CSW.

#### Creazione sotto-portale

- **Console di Amministrazione → Impostazioni → Fonti**
- Premere il bottone “+ Add portal”
- Inserire l’identificatore del sotto portale. Questo farà parte della URL del CSW:

  ![Identificatore del sotto-portale](images/312-subportale-identificatore.png)

- Inserire il filtro di ricerca nel formato `+ipa:IPA_DA_FILTRARE`:

  ![Filtro di ricerca del sotto-portale](images/312-subportale-filtro.png)

- Inserire il metadato di servizio: premere il bottone con la lente di ricerca, ricercare e selezionare il metadato precedentemente creato:

  ![Metadato di servizio del sotto-portale](images/312-subportale-metadato.png)

- Salvare.

L’entrypoint creato sarà alla URL:

```text
http://SERVER/geonetwork/IDENTIFICATORE_PORTALE/ita/csw
```

Un esempio di `GetCapabilities`:

```text
http://gn3-rndt.geo-solutions.it/geonetwork/regione-piemonte/ita/csw?SERVICE=CSW&REQUEST=GetCapabilities
```

---

## Note di implementazione

L’implementazione dell’interfaccia di editing è stata realizzata tenendo conto il più possibile delle specifiche contenute nel Manuale RNDT, non solo rispetto ai requisiti tecnici (formati, cardinalità, ecc.), ma anche seguendo la stessa struttura e sequenza degli elementi descritti. Si hanno quindi **4 diversi tab**, ognuno contenente gli elementi relativi alle diverse sezioni del documento: *“metadati comuni”*, *“dataset e serie”*, *“servizi”* e *“raster”*.

La sequenza degli elementi nell’editor segue piuttosto fedelmente le specifiche, anche in punti che a prima vista possono sembrare controintuitivi: le parole chiave, ad esempio, sono suddivise nei 3 tab “metadati comuni”, “dataset e serie”, “servizi”, in quanto nei metadati comuni avremo le keyword libere e quelle associate a thesauri generici, mentre in “dataset e serie” e “servizi” ci saranno le keyword di thesauri specifici richiesti nelle rispettive sezioni.

Nei vari tab sono riportati tutti gli elementi obbligatori e la maggior parte degli elementi citati o riportati nelle raccomandazioni.

L’obbligatorietà degli elementi è indicata, all’interno dell’editor, da un asterisco. Tale indicazione è automaticamente gestita da GeoNetwork, usando le cardinalità indicate negli schema XSD. Talvolta le indicazioni di obbligatorietà potrebbero non essere in linea con quanto indicato nelle specifiche, poiché gli XSD sono relativi a tutte le tipologie di metadato (servizi, dataset, serie), mentre le restrizioni descritte nel Manuale fanno riferimento a scope specifici (dataset, servizi). Questo significa che se un determinato elemento è, per esempio, obbligatorio per i dataset ma opzionale (o non necessario) per i servizi, la cardinalità minima riportata nello schema sarà 0, per permettere la validazione dell’elemento mancante nel caso di un metadato di servizi; questo valore farà sì che l’asterisco di obbligatorietà non sia visualizzato anche nel caso si stia editando un metadato per dataset.

I vincoli di validazione, come da architettura di GeoNetwork, sono suddivisi in:

1. vincoli espressi dallo schema XSD;
2. regole schematron, laddove ci siano vincoli a cavallo di più elementi.

### Sistema di riferimento

Le specifiche riguardanti il sistema di riferimento (§3.5) non differenziano sintatticamente i sistemi di riferimento spaziale (qui come **SRS**) e i sistemi di riferimento temporale (**SRT**). Per questo motivo non è possibile né differenziarli nell’editor, né se ne possono verificare i vincoli. Nello specifico l’elemento SRS ha cardinalità 1, SRT ha cardinalità 0..N.

Non potendo distinguere un SRS da un SRT, non si potrà:

- indicare l’errore di mancanza di un SRS nel caso ci sia un solo SR, e questo sia in realtà un SRT;
- indicare l’errore di SRS multipli, nel caso in cui siano presenti più SR, in quanto potrebbero essere tutti SRT.

---

## Possibili errori riscontrati nella specifica

I paragrafi indicati di seguito sono relativi alla *“Guida operativa per la compilazione dei metadati RNDT”*, v. 3.0 del 12/05/2020.

### §3.6.3 Risorsa online

**Protocol.** In R1.10, `gmd:Protocol`, viene citato il “registro Protocol disponibile nel Sistema di Registri INSPIRE Italia”, che non esiste in <https://registry.geodati.gov.it/registry>.

**Lista INSPIRE ProtocolValue.** La lista di codici INSPIRE di valori possibili per il protocollo citata nel paragrafo (<http://inspire.ec.europa.eu/metadata-codelist/ProtocolValue>) contiene etichette del tipo:

- “OGC Catalogue Service for the Web”
- “OGC Web Feature Service”
- “OGC Web Map Service”

mentre l’esempio 60 riporta come etichette:

- “Web Feature Service (WFS)”
- “Web Map Service (WMS)”

Questo potrebbe essere un errore della specifica RNDT, ma tali etichette si trovano anche nell’XSL di trasformazione RNDT1→RNDT2 fornito da AgID.

Poiché GeoNetwork ha delle euristiche interne basate sugli acronimi dei servizi, useremo le etichette usate negli esempi delle specifiche RNDT. Questo permetterà anche di editare più agevolmente i metadati migrati, in quanto ci sarà un matching fra il valore migrato e il valore nella lista interna.

Non esiste un file rdf ufficiale contenente la lista dei valori indicati da AgID, ma ne useremo uno creato a partire dalla lista di valori e URI usati nell’XSL. È possibile trovare tale rdf all’indirizzo <https://github.com/geosolutions-it/iso19139.rndt/releases/download/v1.0-RC1/httpinspireeceuropaeumetadatacodelistProtocolValue-ProtocolValue.rdf>.

**Nome del livello.** Nel caso di servizi OGC WMS, WFS e WCS, è importante che sia specificato il nome del livello documentato. Tale elemento non è menzionato in alcun requisito o raccomandazione della sezione riguardante la Risorsa Online. Per quanto per WFS e WCS sia possibile indicare una `gmd:URL` che punti ad una `getFeature` o `getCoverage` che ritorni l’intero dataset, sarebbe opportuno documentare/raccomandare un campo normalizzato dove riportare il nome del livello. Si fa presente l’esistenza dell’elemento `gmd:name`, che non è attualmente indicato per nessun altro contenuto specifico e che potrebbe essere utilizzato per questo scopo.

### §4.1.2.4 Risorsa accoppiata

Il requisito 3.6 recita:

> L’attributo `xlink:href` dell’elemento `srv:operatesOn` deve contenere un URI che punti all’elemento `gmd:MD_DataIdentification` del record di metadati del dataset o della serie di dataset resi disponibili dal servizio.

Come si implementa una URI che punta ad un elemento interno del metadato? Se si intende che l’`href` deve assumere come valore quello indicato dall’identificatore (§2.3.4)…

### §4.1.2.1 Identificazione dei servizi / Parole chiave

È richiesto un thesaurus con titolo *“REGOLAMENTO (CE) N. 1205/2008 DELLA COMMISSIONE del 3 dicembre 2008 recante attuazione della direttiva 2007/2/CE del Parlamento europeo e del Consiglio per quanto riguarda i metadati”*.

Il titolo del thesaurus ufficiale INSPIRE è “Classificazione dei servizi di dati territoriali”, e questo è l’unico caso in cui viene richiesto un titolo diverso da quello ufficiale.

Il titolo include “per quanto riguarda i metadati”, mentre il thesaurus è esplicitamente un insieme di voci riguardanti i servizi. Il titolo sembra più il testo di una specifica di conformità che non un titolo di thesaurus, per cui può trattarsi di un copia-incolla nell’elemento sbagliato.

### §4.3.1.1 Tipo di servizio

Il Requisito 5.1 richiede di utilizzare, per i servizi invocabili, il tipo di servizio `other`. Si fa presente che la lista `SpatialDataServiceType` include anche lo specifico valore `invoke` (<https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceType/invoke>).

### §4.4.2.1 Qualità del servizio

Nel Requisito 6.5 è riportato il campo `gmd:measureDescription`, che però è mancante nelle “Istruzioni di implementazione”.

### §4.4.3.1 Sistema di riferimento spaziale

Da Requisito 6.1 il sistema di riferimento spaziale ha cardinalità [1..N] solo per i servizi interoperabili. La validazione INSPIRE però fallisce se un servizio in generale non ha sistema di riferimento spaziale. Nell’editor GeoNetwork viene gestito quindi il sistema di riferimento spaziale nel tab servizi, anche se tale elemento non è richiesto nella documentazione.

### Allegato A §A.3 — tipi per integer e double

In tabella vengono indicati tipi `xsi:double` e `xsi:integer`, mentre il prefisso standard è `xs`, per cui dovrebbe leggersi `xs:double` e `xs:integer`.

### Thesaurus rndt-all1

C’è una duplicazione agli id 48 e 49 con label identica “Frame campionamento griglie” e identica descrizione:

- <https://registry.geodati.gov.it/rndt-all1/rndt-all1-48>
- <https://registry.geodati.gov.it/rndt-all1/rndt-all1-49>

### Thesaurus SpatialDataServiceCategory

In questo thesaurus INSPIRE c’è una duplicazione di label, sia italiane che inglesi.

Nei concept dei servizi di generalizzazione:

- `…/SpatialDataServiceCategory/spatialFeatureGeneralizationService`
- `…/SpatialDataServiceCategory/thematicFeatureGeneralizationService`

Nei concept dei servizi di subsetting:

- `…/SpatialDataServiceCategory/thematicSubsettingService`
- `…/SpatialDataServiceCategory/temporalSubsettingService`
- `…/SpatialDataServiceCategory/spatialSubsettingService`

Nei concept dei servizi di campionamento:

- `…/SpatialDataServiceCategory/spatialSamplingService`
- `…/SpatialDataServiceCategory/temporalSamplingService`

---

## Note di sviluppo — Repositories

Si vuole un deploy a partire da un GeoNetwork “vanilla” e dal plugin `iso19139.rndt`.

### Repository di lavoro

**core-geonetwork.** Lavoriamo su un GN forkato sulla repo <https://github.com/geosolutions-it/core-geonetwork>.

Si è constatato che servono alcune migliorie all’interno di GN per poter gestire alcune funzionalità necessarie nel plugin RNDT. Tali funzionalità saranno implementate in modo da rendere GN più flessibile, e saranno quindi **proposte alla community sulla repo ufficiale**. Per ogni funzionalità aggiuntiva sarà creato un branch a parte, che verrà poi proposto come PR alla community. Tutti i branch con le funzionalità aggiuntive richieste saranno mergiati sulla repo forkata sul branch `3.10.x-rndt3`.

**Schema plugin (`iso19139.rndt`).** Lato schema-plugin, lavoriamo sulla repository <https://github.com/geosolutions-it/iso19139.rndt> sul branch `rndt2`. Per ogni issue creeremo una PR sulla repo forkata, che man mano saranno mergiate in `rndt3`. Alla fine del lavoro, o a step in cui il plugin si dimostrerà stabile, si pusherà il nuovo codice sulla repo rndt ufficiale.

**Customizzazioni.** Alcuni task richiedono la modifica di file che non possono essere esternalizzati in GeoNetwork. I file originali sono nella repository `core-geonetwork`, ma **non si vuole creare un fork customizzato di GN** per tutti i problemi di manutenzione ed allineamento che si verrebbero a creare. Poiché le modifiche sono minime, si è deciso di intervenire direttamente sui file nella struttura della webapp finale.

Usiamo la repository <https://github.com/geosolutions-it/C024-CMF>, che contiene solo file che dovremo modificare all’interno del file war. La struttura delle directory nella repo è identica alla webapp GeoNetwork, per cui, per ottenere la webapp customizzata, basterà copiare i file dalla repository nella directory del file war espanso.

### Procedure di commit/merge

**Modifiche a core-geonetwork.** Bug o enhancement in GeoNetwork:

1. creare issue in `core-geonetwork` ufficiale;
2. creare branch a partire da `master` su `core-geonetwork` forkato, inserendo il numero issue nel nome del branch (es.: `5051_metadatamanager_beans`);
   1. dal branch creare PR su `master` ufficiale;
3. creare branch a partire da `3.10.x` su `core-geonetwork` forkato (es.: `5051_3.10.x_metadatamanager_beans`);
   1. dal branch creare PR su `3.10.x-rndt3`;
   2. review e merge della PR;
   3. dal branch creare PR di backport su `3.10.x` ufficiale;
4. appena la PR su `3.10.x` ufficiale è mergiata, mergiare `3.10.x` su `3.10.x-rndt3`.

**Modifiche allo schema plugin.** Creare branch a partire dal branch `rndt2`.

### Setup del CI/CD

Servono le build su:

- <https://github.com/geosolutions-it/core-geonetwork> → branch `3.10.x-rndt3`
- <https://github.com/geosolutions-it/iso19139.rndt> → branch `rndt2`

Lo schema plugin va installato in GN in questo modo:

- la build di `iso19139.rndt` produce un jar che va normalmente installato nella directory `WEB-INF/lib/`;
- i file in <https://github.com/geosolutions-it/iso19139.rndt/tree/master/src/main/plugin/iso19139.rndt> vanno copiati in `WEB-INF/data/config/schema_plugins`, così che esista la directory `WEB-INF/data/config/schema_plugins/iso19139.rndt`.

Vanno poi applicate le customizzazioni da <https://github.com/geosolutions-it/C024-CMF>.
