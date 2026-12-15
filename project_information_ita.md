# 💻 Informazioni sul Progetto - Intelligent Internet of Things (ITA)

**A.A. 2025/2026** - Prof. Marco Picone

Questo documento descrive **come definire, sviluppare e presentare il progetto d'esame**.
La struttura generale dell'esame e il calcolo del voto sono descritti in [Informazioni sull'Esame](exam_information_ita.md).

## 📑 Indice

- [🎯 Il Progetto in Breve](#-il-progetto-in-breve)
- [🔄 Percorso del Progetto](#-percorso-del-progetto)
- [📨 Proposta di Progetto](#-proposta-di-progetto)
- [📋 Requisiti del Progetto](#-requisiti-del-progetto)
- [📂 Template ed Esempi](#-template-ed-esempi)
- [🏆 Consegna, Presentazione e Valutazione](#-consegna-presentazione-e-valutazione)
- [💡 Scenari Applicativi di Ispirazione](#-scenari-applicativi-di-ispirazione)
- [🤖 Uso dell'Intelligenza Artificiale Generativa](#-uso-dellintelligenza-artificiale-generativa)
- [🎓 Tesi & Tirocini](#-tesi--tirocini)

---

## 🎯 Il Progetto in Breve

- 👥 **Individuale o in gruppo** (massimo **3 studenti**).
- 💡 **L'argomento lo propone lo studente**, che lo invia al docente per l'approvazione.
- ⛔ **Non è possibile presentare un progetto senza l'approvazione delle specifiche da parte del docente.**

Nel progetto lo studente dovrà:

1. **Identificare lo scenario applicativo** (es. Smart Home, Smart City, Industrial, ...).
2. **Scegliere i device** da modellare/emulare, dalla [lista di device di esempio](projects-files/example_device_specs.pdf) (PDF) oppure definendone di nuovi.
3. **Realizzare uno o più Smart Object IoT (emulati)** con risorse multiple, modellate in base al contesto e allo use case.
4. **Utilizzare almeno 2 protocolli visti a lezione** tra **MQTT**, **CoAP** e **HTTP** (si vedano i [Requisiti del Progetto](#-requisiti-del-progetto)).
5. **Realizzare il Data Collector & Manager**: un componente indipendente che legge i dati dai sensori, modifica l'ambiente interagendo con gli attuatori e implementa le funzionalità "avanzate" del progetto (es. calcolo dei consumi in una Smart Home).
6. *(Opzionale)* Adottare soluzioni o framework visti a lezione, ad esempio **Digital Twin, Edge Computing, Cloud Computing e Analisi Dati**.

> 💡 **Device emulati:** tutti i device possono essere emulati come visto a lezione. **Per ottenere il massimo dei voti non è necessario** realizzarli fisicamente con Arduino o altre board.
> Gli studenti che intendono realizzare fisicamente uno o più device devono indicarlo nella proposta: sarà valutato come un **plus**.

---

## 🔄 Percorso del Progetto

```mermaid
flowchart LR
    P["📝 Definizione Progetto<br/>Documento DOCX/PDF<br/>(Studente/i)"] --> G["🐙 Creazione Repository GitHub pubblico<br/>(Studente/i)"]
    G --> A["📨 Invio Proposta + Link Repository<br/>via Google Form (Studente/i)"]
    A --> B["✅ Valutazione & Accettazione Proposta<br/>(Docente, comunicazione via e-mail)"]
    B --> C["🛠️ Progettazione & Sviluppo<br/>(Studente/i)"]
    C --> D["Presentazione Progetto<br/>(Docente & Studente/i)"]
```

---

## 📨 Proposta di Progetto

La proposta si invia tramite un unico **[Google Form](https://forms.gle/gsYtQ5SKsfPhbn9a9)**, che serve a condividere **sia il documento della proposta sia il link al repository GitHub** del progetto. Il form deve essere compilato **accedendo con l'account e-mail universitario**.

**📄 Documento della proposta:** compilato a partire dal [template ufficiale](projects-files/int_iot_template_proposta_progetto.docx), in formato **DOCX o PDF**, con nome `cognome_nome_int_iot.docx` (oppure `.pdf`). Nei **progetti di gruppo** il nome del file deve contenere `cognome_nome` di **tutti i partecipanti** (es. `rossi_mario_bianchi_luca_int_iot.pdf`).

**🐙 Repository GitHub:** il repository GitHub del progetto deve essere **creato prima di compilare il form** e deve essere **pubblico e accessibile** al momento dell'invio della proposta.

- Nei **progetti di gruppo** il form viene compilato da **un solo studente**, indicando nome, cognome ed e-mail degli altri componenti.
- **Tutti i partecipanti** devono essere aggiunti come **membri (collaborator)** del repository GitHub.

**📧 Esito:** il docente comunicherà via **e-mail** agli studenti l'**accettazione** della proposta e/o le eventuali **modifiche** da apportare. La valutazione serve a garantire che il progetto sia **bilanciato**: né troppo semplice, né troppo complesso (in questo caso il progetto dovrà essere semplificato).

**Contenuto richiesto del documento della proposta:**

- 👥 Lista dei partecipanti (Nome, Cognome, Mail, Matricola)
- 🏷️ Titolo del progetto
- 🌍 Descrizione dello scenario applicativo
- 📡 Descrizione e funzionalità degli **Smart Object IoT** (emulati) e dei relativi sensori/attuatori (es. sensore di presenza, sirena d'allarme)
- 🧠 Descrizione e funzionalità del **Data Collector & Manager**

> ⚠️ **La proposta descrive _cosa_ si vuole realizzare, non _come_.**
> Il "come" riguarda la fase di progettazione e sviluppo e verrà documentato nel repository GitHub del progetto.

### 🏗️ Struttura ad Alto Livello del Progetto

Il progetto segue la struttura di riferimento riportata di seguito, da tenere presente già in fase di proposta.

```mermaid
flowchart LR
    %% Subgraphs are declared right-to-left: Mermaid lays them out in reverse
    %% declaration order, so this keeps IoT Devices on the left
    subgraph APPS["👁️ Apps & Observers"]
        direction TB
        A1["App ad hoc / Postman / MQTT Explorer / UI"]
    end

    subgraph DEV["📱 IoT Devices (emulati/simulati)"]
        direction TB
        D1["Device 1"]
        D2["Device 2"]
        DN["Device N"]
    end

    DCM["🖥️ Data Collector & Manager"]

    DEV -- "📤 Telemetry" --> DCM
    DCM -- "📥 Action" --> DEV
    DCM -- "🔍 Read" --> APPS
    APPS -- "⚙️ Configure" --> DCM
    DEV -- "📤 Telemetry" --> APPS
    APPS -- "📥 Action" --> DEV
```

#### 🧱 Componenti

- 📱 **IoT Devices (emulati/simulati)**
  - Software, come visto a lezione, che **emula il comportamento dei dispositivi**, sia nell'invio della **telemetria** sia nella ricezione di **comandi e configurazioni**: non serve hardware fisico.
  - Ogni device ha un **ID univoco**, un **tipo** e delle **capability dichiarate** (sensori/attuatori).
- 🖥️ **Data Collector & Manager** (servizio backend)
  - Servizio centrale che **riceve la telemetria**, valida e memorizza **stato e storico**, valuta le **regole**, calcola i **KPI** e invia **azioni** ai device.
  - Mantiene il **registro dei device** e la loro **configurazione**.
  - Espone **API northbound** verso Apps & Observers e **interfacce southbound** verso i device.
- 👁️ **Apps & Observers** (client)
  - Client usati per **verificare il corretto funzionamento** del sistema: leggono stato e metriche e modificano la configurazione **tramite il Manager**.
  - Possono anche comunicare **direttamente con i device**, ricevendone la **telemetria** e inviando **azioni**.
  - Possono essere:
    - **applicazioni sviluppate ad hoc** per il testing;
    - **strumenti esistenti** come **Postman** o **MQTT Explorer**;
    - un'**interfaccia grafica** sviluppata dallo studente (facoltativa).
  - ⚠️ **La UI non è oggetto di valutazione**: la valutazione riguarda le **scelte architetturali e di sviluppo della parte IoT**.

#### 🔄 Flussi di Dati

| Flusso | Direzione | Descrizione |
|--------|-----------|-------------|
| 📤 **Telemetry** | Device → Manager | I device pubblicano misure/eventi periodicamente o al verificarsi di un evento (includendo `deviceId`, `timestamp` e `payload`) |
| 📥 **Action** | Manager → Device | Il Manager invia comandi e aggiornamenti di configurazione (es. setpoint, on/off, frequenza di campionamento), opzionalmente con un correlation ID |
| 🔍 **Read** (Query/Subscribe) | Apps → Manager | I client interrogano stato attuale, storico e KPI, oppure si sottoscrivono ad aggiornamenti e allarmi |
| ⚙️ **Configure** | Apps → Manager | I client gestiscono regole, soglie, registro dei device e parametri tramite il Manager |
| 📤 **Telemetry** (diretta) | Device → Apps | Le applicazioni possono ricevere la telemetria direttamente dai device (es. sottoscrivendosi a un topic MQTT o osservando una risorsa CoAP) |
| 📥 **Action** (diretta) | Apps → Device | Le applicazioni possono inviare comandi direttamente ai device, ad esempio per testarne il funzionamento |

---

## 📋 Requisiti del Progetto

Requisiti che ogni progetto deve rispettare. Tra parentesi sono indicate le lezioni di riferimento.

1. **Protocolli:** il progetto deve utilizzare **almeno 2 protocolli diversi** tra quelli visti a lezione: **MQTT**, **CoAP** e **HTTP** (lezioni [HTTP](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/communication-protocols-and-patterns/http-protocol-and-rest/http_protocol_and_rest.md), [MQTT](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/communication-protocols-and-patterns/pubsub-mqtt-protocol/pubsub_mqtt_protocol.md), [CoAP](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/communication-protocols-and-patterns/coap-protocol/coap_protocol.md)).
2. **Progetto individuale:** deve includere:
   - **da 1 a 3 Smart Object** che utilizzino **MQTT oppure CoAP** e che, nel complesso, implementino sia **telemetria** sia **attuazione** (lezione [IoT Smart Object Design](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/communication-protocols-and-patterns/iot-smart-object-design/iot_smart_object_design.md)). Sono possibili due approcci:
     - **uno Smart Object complesso** che implementa sia telemetria sia attuazione;
     - **più Smart Object semplici**, alcuni dedicati solo alla telemetria e altri solo all'attuazione.

     Il numero dipende dalla **complessità** degli oggetti e viene valutato dal docente in fase di **valutazione della proposta** (es. un singolo sensore di temperatura non è sufficiente, mentre due sensori elementari e un attuatore, anche semplice, sono adeguati). La valutazione della proposta serve sia a evitare progetti **troppo semplici o non bilanciati**, sia a individuare progetti **troppo complessi**, che dovranno essere semplificati;
   - **un Data Collector & Manager** che utilizzi **un protocollo diverso** da quello del device.

   Tra i device deve esserci almeno un device **MQTT** o **CoAP**, mentre il Data Collector & Manager può usare qualsiasi altro protocollo, purché in totale i protocolli siano **2 e diversi**. Esempi validi:
   - device **MQTT** + Data Collector & Manager **HTTP**;
   - device **CoAP** + Data Collector & Manager **MQTT**;
   - device **CoAP** + Data Collector & Manager **HTTP**.
3. **Funzionalità del Data Collector & Manager (progetto individuale):** devono essere identificate **almeno 3 funzionalità semplici** rispetto agli oggetti, ad esempio:
   - calcolare statistiche sui dati ricevuti;
   - modificare la configurazione dei device;
   - inviare azioni al superamento di una soglia;
   - supportare l'interazione con il dispositivo.
4. **Progetti di gruppo:** il **numero di Smart Object** sviluppati e le **funzionalità del Data Collector & Manager** devono crescere in proporzione al numero di partecipanti.
5. **Resource Discovery (CoAP):** se si utilizza CoAP, i device devono supportare la **resource discovery** come mostrato a lezione (lezione [Resource & Service Discovery](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/communication-protocols-and-patterns/resource-and-service-discovery/resource_and_service_discovery.md)).
6. **Formato dei dati:**
   - tutti i messaggi di **telemetria**, indipendentemente dal protocollo, devono essere rappresentati in **SenML + JSON** (lezione [IoT Data Formats - SenML](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/data-formats/data-formats-iot-senml/data_formats_iot_senml.md));
   - tutti i messaggi di **attuazione** devono essere rappresentati in **JSON**.
7. **Best practice di sviluppo:** il codice deve seguire le indicazioni fornite a lezione su **best practice**, uso delle **classi** e **programmazione a oggetti** (lezione [Python Best Practices & OOP](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/programming-and-software-engineering/python-best-practices-and-oop/python_oop.md)).
8. **Gestione del progetto:** il progetto deve essere sviluppato in **Python** e gestito con **UV** (lezione [Python Best Practices & OOP](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/programming-and-software-engineering/python-best-practices-and-oop/python_oop.md)).
9. **Struttura del repository:** il progetto deve essere organizzato in due cartelle (lezione [IoT Software Design](https://github.com/Marco-Picone-Teaching/iot-software-project-design), esempio nel [Playground](https://github.com/Marco-Picone-Teaching/iot-software-project-design-playground)):
   - `design/`: tutti i **documenti di progettazione**, come visto nelle lezioni dedicate;
   - `implementation/`: il **progetto UV eseguibile**.

   ```
   <nome-progetto>/
   ├── README.md
   ├── design/
   └── implementation/
   ```
10. **Documentazione:** tutto il progetto deve essere documentato tramite file **Markdown** e deve avere un file **README principale** nella cartella principale del repository.
    Il README principale è il punto di ingresso del progetto e deve contenere:
    - **Overview del progetto:** un richiamo delle specifiche della proposta approvata (scenario applicativo, Smart Object, funzionalità del Data Collector & Manager);
    - **Schema architetturale:** componenti, protocolli utilizzati e flussi di dati;
    - **Caratteristiche principali:** le funzionalità implementate e le principali scelte progettuali;
    - **Come si esegue:** prerequisiti, installazione e avvio con UV, configurazione ed esecuzione della demo.

---

## 📂 Template ed Esempi

| File | Descrizione |
|------|-------------|
| 📝 [Template Proposta](projects-files/int_iot_template_proposta_progetto.docx) | Template Word da compilare e inviare tramite il [Google Form](https://forms.gle/gsYtQ5SKsfPhbn9a9) (in formato DOCX o PDF) |
| 📘 Esempio 1 - Industrial Metering ([PDF](projects-files/project_example_1.pdf) · [DOCX](projects-files/project_example_1.docx)) | Monitoraggio dei consumi di acqua, gas ed elettricità con soglie, interruzione automatica della fornitura e calcolo dei costi |
| 📗 Esempio 2 - Electric Scooter ([PDF](projects-files/project_example_2.pdf) · [DOCX](projects-files/project_example_2.docx)) | Monitoraggio della pressione degli pneumatici di monopattini elettrici con modalità sicura e spegnimento remoto |
| 🧩 [Lista Device di Esempio](projects-files/example_device_specs.pdf) | Specifiche complete dei device di esempio (sensori, attuatori e scenari) |

---

## 🏆 Consegna, Presentazione e Valutazione

### Consegna

- Il progetto si sviluppa e si consegna **esclusivamente tramite il repository GitHub pubblico** registrato al momento della proposta: **non sono richieste slide**.

### Come si presenta

Sequenza della presentazione (**10 minuti**): **Presentazione del progetto tramite GitHub → Demo → Domande sul codice**

- Il progetto viene presentato direttamente dal **repository GitHub**: il README e i documenti della cartella `design/` sono usati per illustrare le **scelte progettuali**.
- Possono essere fatte domande su scelte progettuali, codice, funzionamento della soluzione e **argomenti del corso**.
- I progetti si presentano nelle **date ufficiali degli appelli** e/o secondo un **calendario condiviso**, non su appuntamento individuale.

### Criteri di valutazione

- **Rispetto dei requisiti:** il progetto deve soddisfare tutti i [Requisiti del Progetto](#-requisiti-del-progetto), dai protocolli e dai formati dei dati fino alla struttura e alla documentazione del repository.
- **Progettazione e scelte effettuate** (e relative motivazioni): modellazione di Smart Object e risorse, uso dei protocolli, architettura complessiva.
- **Impostazione e qualità del codice.**
- **Documentazione:** completezza e chiarezza della documentazione del progetto nel suo complesso.
- **Presentazione e demo:** funzionamento della soluzione e capacità di motivare le scelte effettuate.

### Progetti di gruppo

- La progettazione dello use case può essere **comune**, ma **ogni partecipante sviluppa un proprio componente** da integrare con gli altri.
- Presentazione:
  1. **Parte comune** (5 minuti): scenario e architettura complessiva.
  2. **Parte individuale** (10 minuti per ogni studente): il proprio modulo, tramite demo e codice.
- Per ogni studente valgono gli **stessi criteri di valutazione** e le stesse regole di presentazione previste per il progetto individuale.

---

## 💡 Scenari Applicativi di Ispirazione

### 🏠 Smart Home
![Smart Home](docs/images/exam/use_case_smart_home.jpg)

### 🏢 Smart Building
![Smart Building](docs/images/exam/use_case_smart_building.jpg)

### 🌆 Smart Cities
![Smart Cities](docs/images/exam/use_case_smart_cities.jpg)

### 🏭 Industrial IoT (IIoT)
![Industrial IoT](docs/images/exam/use_case_industrial_iot.jpg)

### 🌾 Smart Agriculture
![Smart Agriculture](docs/images/exam/use_case_smart_agriculture.jpg)

---

## 🤖 Uso dell'Intelligenza Artificiale Generativa

📣 **L'uso dell'AI generativa (LLM) è consentito.** Gli studenti sono incoraggiati a usarla come **strumento di supporto** per migliorare l'apprendimento, **non per sostituire il proprio lavoro**.

Gli usi consigliati, le buone pratiche e i rischi dell'uso dell'AI sono descritti in [Informazioni sull'Esame](exam_information_ita.md#-uso-dellintelligenza-artificiale-generativa). Di seguito sono riportate le regole specifiche per il progetto.

### 🔍 Progetto, revisione del codice e AI

La valutazione del progetto non richiede memorizzazione, ma **comprensione e responsabilità** su tutto ciò che è stato prodotto, indipendentemente dagli strumenti utilizzati (AI inclusa). Lo studente deve dimostrare di essere il **vero autore** del proprio lavoro, sia nella **progettazione** sia nell'**implementazione**.

#### 📐 Progettazione e documentazione

Lo studente deve essere in grado di spiegare e motivare **tutto ciò che è stato prodotto in fase di progettazione e documentazione**:

- le **scelte progettuali** effettuate e le alternative considerate;
- i **documenti di progettazione** presenti nella cartella `design/` (come visto nelle lezioni dedicate);
- l'**architettura** complessiva: componenti, protocolli, flussi di dati e formati dei messaggi;
- la **documentazione** del progetto, a partire dal README principale.

#### 💻 Codice e implementazione

Lo studente deve essere in grado di:

- **spiegare ogni parte del codice**: cosa fa, quale problema risolve e con quale approccio;
- **descrivere le classi** presenti, le loro responsabilità e le relazioni tra di esse;
- **motivare le scelte implementative** e collegarle alle scelte progettuali;
- **descrivere e giustificare** l'uso di librerie e strumenti;
- **navigare nel progetto** con sicurezza, per presentare il lavoro svolto e rispondere alle domande sia sul codice sia sulla progettazione.

> ⚠️ **Anche se la progettazione è corretta e il codice funziona, se lo studente non è in grado di spiegarli l'esame non sarà superato.**
> In questo caso lo studente dovrà presentarsi all'**appello successivo** con lo **stesso progetto**, essendo però in grado di presentarlo e spiegarlo.
> Se per **3 appelli** lo studente non è in grado di presentare il proprio progetto, dovrà effettuare una **nuova proposta di progetto**.
>
> L'obiettivo è sviluppare **autonomia, responsabilità e padronanza** del proprio lavoro.

---

## 🎓 Tesi & Tirocini

![DIPI Lab](docs/images/exam/dipi_lab.jpg)

- È possibile svolgere **tesi e tirocini** legati agli argomenti del corso e alle attività di ricerca del laboratorio.
- Le attività possono essere svolte nei laboratori, sulle tematiche di ricerca e/o in collaborazione con le **aziende partner**.
- Se lo studente sceglie in anticipo una tesi legata al corso, l'argomento del progetto può essere **allineato** con quello della tesi.
- ⚠️ **Il progetto del corso va comunque svolto come per tutti gli altri studenti.**

### 🏭 Progetti & IoT Micro-Factory

I progetti possono essere collegati anche alla **IoT Micro-Factory** disponibile in laboratorio.

![IoT Micro-Factory - Maker Faire](docs/images/exam/iot_micro_factory_maker_faire.jpg)

![IoT Micro-Factory - Laboratorio](docs/images/exam/iot_micro_factory_lab.jpg)

### Percorso con Tesi/Tirocinio

```mermaid
flowchart LR
    A["🎓 Scelta Tesi/Tirocinio<br/>(Studente/i)"] --> B["📐 Definizione confine tra Progetto del corso e Tesi/Tirocinio<br/>(Docente)"]
    B --> G["🐙 Creazione Repository GitHub pubblico<br/>e registrazione via Google Form<br/>(Studente/i)"]
    G --> C["🛠️ Progettazione & Sviluppo<br/>(Studente/i)"]
    C --> D["Presentazione Progetto<br/>(Docente & Studente/i)"]
    D --> E["📈 Avanzamento Tesi/Tirocinio<br/>(Docente & Studente/i)"]
```
