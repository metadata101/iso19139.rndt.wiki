# Modifiche RNDT2011 → RNDT 2.0

Principali modifiche apportate allo standard RNDT dalla versione 2011 alla 2.0, con le note per la migrazione dei metadati. Fa parte di [RNDT 3.12.x](RNDT-3.12.x); il foglio di calcolo originale è [qui](https://docs.google.com/spreadsheets/d/1tnabaCaYXNx2VgC5pkETP_-pIZKo9jk8JcINMt32AUM/edit).

| § | scope | Nome elemento | RNDT2011 | RNDT 2.0 | Note aggiuntive | Problemi rilevati | Note di migrazione |
|---|---|---|---|---|---|---|---|
| 2.2.4 | common | Id file precedente | [1] | [0..1] |  |  | - |
| 2.2.5 | common | Responsabile dei metadati | Obbligatorio telefono o sito web |  |  |  | - |
| 2.2.6 | common | Data dei metadati | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
| 2.2.7 | common | Nome dello standard | DM - Regole tecniche RNDT | Linee Guida RNDT |  |  | XSL, fixed |
| 2.2.8 | common | Versione dello standard | 10 novembre 2011 | 2.0 |  |  | XSL, fixed |
| 2.3.2 | common | Data dei metadati | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg \|\| data ora |  | Formato data ora non specificato | XSL, test |
| 2.3.3 | common | Responsabile | Obbligatorio telefono o sito web |  |  |  | - |
|  |  |  |  | Req RC.9: Owner obbligatorio |  |  | XSL, fixed? |
| 2.3.4 | common | Identificatore |  |  | Req RC.11: codice ipa come prefisso |  |  |
|  |  |  |  |  | Racc RC.8: l'identificatore dovrebbe essere risolvibile | Conflitto RC.8 RC.11 |  |
|  |  |  |  |  | Racc: l'identificatore dovrebbe essere persistente |  |  |
| 2.3.6 | common | Parole chiave | Data thesaurus: aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
|  |  |  |  |  | Racc C.8: usare Anchor per keyword |  |  |
|  |  |  |  |  | Racc C.9: usare Anchor per thesauri |  |  |
| 2.4.1 | common | Limitazione d'uso | [1] | [0..1] |  |  | - |
| 2.4.2 | common | Vincoli d'accesso | restrictionCode qualsiasi | - restrictionCode="other"<br>- otherConstraints da lista INSPIRE |  | Non si capisce se tutti gli accessConstraints debbano essere other+lista inspire, o ne basta almeno uno | XSL |
| 2.4.3 | common | Vincoli di fruibilità | restrictionCode qualsiasi | - restrictionCode="other"<br>- otherConstraints da lista INSPIRE |  | Se si usa accessConstraints non si capisce se è un vincolo di fruibilità o vincolo d'accesso. | XSL |
|  |  |  |  |  | Racc RC.14: link a licenze conosciute |  | Manuale |
| 2.5.2 | common | Estensione temporale | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
| 2.6.1 | common | Conformità: specifiche | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
| 3.1.1 | isdss | Livello gerarchico | Era previsto anche "tile" |  |  |  |  |
| 3.2 | isdss | Identificazione dei dati |  |  | Racc 1.1: attributo id in MD_DataIdentification | Il suggerimento chiede di usare l'id come riferimento esterno anche per eventuale servizio CSW<br>l'AP ISO CSW però richiede che l'id sia il fileIdentifier<br>Se il fileIdentifier cambia ad ogni update (vedi racc RC.2) il link è rotto. |  |
| 3.2.1 | isdss | Formato di presentazione | [1..*] | [0..*] |  |  | - |
| 3.2.4.2 | isdss | Parole chiave: dataset prioritari | - | [0..*] | Req R1.2: keyword da thesaurus INSPIRE |  | Manuale |
| 3.2.4.3 | isdss | Parole chiave: appl territoriale | - | [0..*] | Req R1.3: keyword da thesaurus INSPIRE |  | Manuale |
| 3.2.4.4 | isdss | Parole chiave: opendata | - | [0..1] | Req R1.4: keyword "opendata" |  | Potrebbe essere dedotto dal req42 di rndt2.0 vincoli di fruibilità, dato pubblico |
| 3.2.4.5 | isdss | Parole chiave: RNDT | - | [0..*] | Req R1.5: keyword di interesse generale |  | Manuale |
| 3.4.3 | isdss | Coerenza topologica | - | [0..*] |  |  |  |
| 3.4.5 | isdss | Conformità: specifiche | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
| 3.5.1 | isdss | Sistema di riferimento spaziale |  | Elenco codici aggiornato |  | impossibile stabilire una differenzazione sintattica tra SR spaziali e temporali |  |
| 3.5.2 | isdss | Sistema di riferimento temporale |  | [0..*] |  | impossibile stabilire una differenzazione sintattica tra SR spaziali e temporali |  |
| 3.6.1 | isdss | Formato di presentazione |  |  | Racc R1.9 usare il registro INSPIRE |  |  |
| 3.6.2 | isdss | Distributore | Obbligatorio telefono o sito web |  |  |  |  |
| 3.6.3 | isdss | Risorsa on-line | [0..*] | [1..*] | Req 1.8: deve essere fornito una URL di accesso o di info |  | Manuale |
|  |  |  |  |  | Req R1.10: vanno inclusi anche protocol, applicationprofile, description - tutti da registri INSPIRE |  | Manuale |
| 4.1.2.2 | sds | Tipo di servizio |  |  | Racc R3.1 usare valore da registro INSPIRE |  |  |
| 4.1.3.1 | sds | Risorsa on-line | [0..*] | [0..*] | Per i dati è [1..*] | Req 3.7 sembra che il locator debba esistere sempre, ma la cardinalità minima indicata è 1 |  |
| 4.2.2.1 | sds | Conformità: specifiche | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
| 4.3.3.1 | sdsinv | Conformità: specifiche | aaaa-mm-gg \|\| aaaammgg | aaaa-mm-gg |  |  | XSL, test |
| 4.3.3.2 | sdsinv | Categoria | - | [0..1] |  |  |  |
| 4.4.1.1 | sdsint | Punto di contatto | Obbligatorio telefono o sito web |  |  |  |  |
| 4.4.1.2 | sdsint | Vincoli di fruibilità |  |  | Vedi 2.4.1, 2.4.2, 2.4.3 |  |  |
| 4.4.1.2 | sdsint | Qualità del servizio |  | [3..N] | Valori per disponibilità, prestazione, capacità |  | (vedere implementazione SDS INSPIRE) |
