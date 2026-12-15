# 🎓 Informazioni sull'Esame - Intelligent Internet of Things (ITA)

**Prof. Marco Picone**

Questo documento descrive la **struttura dell'esame** e le modalità di calcolo del voto finale.
Tutti i dettagli sul progetto (proposta, template, esempi, valutazione) sono descritti in [Informazioni sul Progetto](project_information_ita.md).

---

## 📋 Struttura dell'Esame

L'esame è composto da **due prove indipendenti**:

| Prova | Descrizione | Voto massimo |
|-------|-------------|--------------|
| ✍️ **Scritto** | Esame scritto (**4 domande**) sugli aspetti teorici e progettuali del mondo IoT e sugli argomenti presentati a lezione | 30/30 |
| 💻 **Progetto** | Realizzazione e presentazione di un progetto, **individuale o in gruppo** (massimo **3 studenti**). Si vedano le [specifiche del progetto](project_information_ita.md) | 30/30 |

> ⚠️ **Entrambe le prove devono avere un voto >= 18**, altrimenti l'esame non può essere verbalizzato.

> 🏅 **La lode è a discrezione del docente**, nel caso di progetti e scritti particolarmente meritevoli.

> 📅 **I progetti si presentano solo nelle date ufficiali degli appelli** e/o secondo un **calendario condiviso**, non su appuntamento individuale.

### ✍️ Esame Scritto: Argomenti

L'esame scritto riguarda gli **aspetti teorici e progettuali** degli argomenti presentati a lezione. **Non è richiesta la scrittura di codice.**

**Argomenti esclusi:**

- Lezione 2 - [Python Best Practices, Object Oriented Programming and Use Case Modeling](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/programming-and-software-engineering/python-best-practices-and-oop/python_oop.md): la lezione non è oggetto dell'esame scritto (non saranno fatte domande sulla parte di coding).
- Lezione 3 - [IoT Protocols Overview](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/communication-protocols-and-patterns/iot-protocols-overview/iot_protocols_overview.md): non saranno fatte domande specifiche sulla parte relativa a **TCP e UDP**.

**Indicazioni su lezioni specifiche:**

- **Domanda di design:** l'impostazione della domanda fa riferimento a quanto visto nella Lezione 11 - [End-2-End Architecture Design](https://github.com/Marco-Picone-Teaching/mp-lectures/blob/main/Lectures/end-to-end-system-design/end2end-architecture-design/end2end_architecture_design_advanced.md).
- Lezione 12 - [IoT Software Design - From an Idea to Working Software](https://github.com/Marco-Picone-Teaching/iot-software-project-design): potranno essere fatte domande sulla **struttura**, sulla **tipologia di requisiti e documenti** e sulle loro **finalità**, ma **non** verrà chiesto di sviluppare questi documenti.

> 💡 Gli argomenti relativi a **Python**, **programmazione a oggetti** e **Software Design** sono invece oggetto del **progetto**, come specificato nelle [Informazioni sul Progetto](project_information_ita.md#-requisiti-del-progetto).

---

## 🧮 Calcolo del Voto Finale

Il voto finale è la **media pesata** delle due prove:

```
Voto Finale = 0.5 × Voto Scritto + 0.5 × Voto Progetto
```

| Caso | Scritto | Progetto | Esito |
|------|---------|----------|-------|
| 1 | ✅ >= 18 | ⛔ < 18 | ⛔ Non verbalizzabile |
| 2 | ⛔ < 18 | ✅ >= 18 | ⛔ Non verbalizzabile |
| 3 | ✅ >= 18 | ✅ >= 18 | ✅ 0.5 × Scritto + 0.5 × Progetto |

### Esempi

| Scritto | Progetto | Voto Finale |
|---------|----------|-------------|
| 17 | 30 | ⛔ Lo scritto non è sufficiente |
| 23 | 15 | ⛔ Il progetto non è sufficiente |
| 25 | 30 | ✅ 27.5 → **28** |
| 30 | 30 | ✅ **30** (la lode è **sempre** a discrezione del docente) |

---

## ❓ FAQ

**Posso sostenere lo scritto e presentare il progetto in due appelli diversi?**
✅ Sì.

**Se supero solo una delle due prove, resta valida? Per quanto tempo?**
✅ Sì. Una prova superata resta valida fino all'**ultima sessione d'esame dell'anno accademico in corso** (es. Settembre, oppure Ottobre/Novembre per i fuori corso).

**Posso ripetere una prova se non sono soddisfatto del voto?**
✅ Sì, le prove si possono ripetere in modo indipendente **fino alla verbalizzazione del voto**. Per il progetto non significa rifarlo da zero, ma correggere gli errori evidenziati durante la presentazione.

**Se lavoro in gruppo, posso presentare in un appello diverso dai miei colleghi?**
✅ Sì, presentando la propria parte del progetto.

**Se lavoro in gruppo, posso cambiare gruppo o progetto?**
⚠️ Sì, ma è possibile effettuare **un solo cambio di gruppo**. Si riparte con un nuovo progetto e nuove specifiche, cercando di valorizzare il lavoro già svolto.

**Ho seguito il corso in un anno accademico precedente: come sostengo l'esame?**
Lo studente può sostenere l'esame con la modalità e i contenuti dell'anno in cui ha seguito il corso. Su richiesta, può scegliere la modalità e i contenuti dell'ultimo anno.

---

## 🤖 Uso dell'Intelligenza Artificiale Generativa

📣 **L'uso dell'AI generativa (LLM) è consentito.** Gli studenti sono incoraggiati a usarla come **strumento di supporto** per migliorare l'apprendimento, **non per sostituire il proprio lavoro**.

### 🔍 AI e progetto

Durante la presentazione lo studente deve essere in grado di **spiegare e motivare tutto ciò che è stato prodotto**, sia in fase di progettazione sia di implementazione, indipendentemente dagli strumenti utilizzati.

> ⚠️ **Se lo studente non è in grado di spiegare il proprio progetto, l'esame non sarà superato**, anche se la progettazione è corretta e il codice funziona.

I dettagli sono descritti in [Informazioni sul Progetto](project_information_ita.md#-progetto-revisione-del-codice-e-ai).

### 👀 Usi strategici

| Ambito | Uso | Esempio di prompt |
|--------|-----|-------------------|
| 📚 **Apprendimento e comprensione** | Spiegare il codice | *"Spiega riga per riga cosa fa questa funzione Python."* |
| | Migliorare lo stile del codice | *"Riorganizza il codice per renderlo più leggibile e ben documentato."* |
| | Chiarire concetti | *"Qual è la differenza tra MQTT e AMQP?"* |
| | Riassumere il materiale | *"Riassumi i punti chiave di questa lezione su REST e HTTP."* |
| 🎯 **Sviluppo delle competenze** | Pensiero critico | *"Quali sono i limiti di questa soluzione?"* |
| | Implementazioni alternative | *"Mostrami tre modi per implementare un algoritmo di ordinamento."* |
| | Ottimizzazione | *"Suggerisci strategie per migliorare le prestazioni."* |
| 🏋️ **Preparazione ed esercizio** | Generare esercizi | *"Genera un esercizio di programmazione simile, ma leggermente più difficile."* |
| | Autovalutazione | *"Crea 5 domande a risposta multipla sugli argomenti di oggi."* |
| | Preparare la presentazione | *"Riassumi le scelte architetturali del mio progetto."* |

### ✅ Buone pratiche

- **Verificare i risultati:** il codice e le spiegazioni generate dall'AI vanno sempre rivisti e testati.
- **Evitare la copia cieca:** i contenuti vanno adattati e compresi; non si devono consegnare contenuti generati dall'AI senza averli verificati.
- **Mantenere la responsabilità:** le scelte progettuali e l'apprendimento devono restare dello studente.
- **Citare quando necessario:** se l'AI contribuisce in modo sostanziale al testo o alle motivazioni del codice, va dichiarato.

### ❗ L'AI non deve essere usata per

- Implementare l'intero progetto senza comprenderlo.
- Generare risultati, dati o codice falsificati o che lo studente non è in grado di spiegare.
- Aggirare l'impegno individuale o la collaborazione di gruppo richiesti.

> **Promemoria:** l'AI potenzia l'apprendimento; affidarle il compito di "fare" il lavoro limita lo sviluppo delle proprie competenze.

### ⚠️ Rischi di una delega massiccia all'AI

- **Perdita dell'apprendimento reale:** competenze pratiche, ragionamento e memoria non si sviluppano se è l'AI a svolgere le attività principali.
- **Dipendenza dall'AI:** progressiva incapacità di risolvere problemi in autonomia o in contesti con vincoli.
- **Comprensione superficiale:** le risposte possono sembrare corrette ma mancare di profondità, con il rischio di memorizzare senza capire davvero.
- **Errori e allucinazioni:** possibili dati inventati, codice difettoso o spiegazioni tecniche inesatte.
- **Minore pensiero critico:** accettare i risultati senza analizzarli indebolisce l'abitudine a valutare e validare.
- **Minore capacità di problem solving:** la scarsa esposizione a scenari complessi e non standard riduce l'adattabilità.
- **Minore padronanza del proprio lavoro:** scelte progettuali e motivazioni potrebbero non essere difendibili in fase di revisione o d'esame.
- **Problemi etici e di integrità accademica:** un uso dell'AI non verificato o non dichiarato può configurare una condotta scorretta.
- **Stallo delle competenze:** la dipendenza blocca il passaggio a competenze intermedie e avanzate (debugging, ottimizzazione).
- **Obiettivi di apprendimento disallineati:** se non gestito consapevolmente, l'uso dello strumento può allontanare dagli obiettivi del corso.

### 🛡️ Come mitigare i rischi

- **Usare l'AI come guida, non come produttore:** partire da una propria bozza e poi migliorarla.
- **Validare sempre i risultati:** testare il codice, verificare i concetti e scartare i suggerimenti di bassa qualità.
- **Spiegare prima di accettare:** riformulare con parole proprie le risposte dell'AI per assicurarsi di averle comprese.
- **Chiedere un aiuto graduale:** chiedere suggerimenti o alternative invece di soluzioni complete.
- **Documentare l'influenza dell'AI:** tenere traccia di dove l'AI ha contribuito al codice o al testo, per trasparenza.
- **Preferire prompt attivi:** chiedere confronti, trade-off o casi limite per stimolare il ragionamento.
