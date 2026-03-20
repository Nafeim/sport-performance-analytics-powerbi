# ⚽ Dashboard Monitoraggio Performance & Prevenzione Infortuni

## 📌 Descrizione
Questo progetto analizza le performance di un team sportivo professionistico, incrociando dati oggettivi (GPS/Velocità) con dati soggettivi di benessere (Wellness). L'obiettivo è fornire uno strumento decisionale per l'ottimizzazione dei carichi di allenamento e la riduzione del rischio infortuni.

## 🛠️ Sfide Tecniche & Data Cleaning (Excel + Power Query)
Il dataset originale presentava diverse criticità che ho risolto integrando Excel e Power BI:
* **Pre-processing in Excel**: Pulizia iniziale dei dati grezzi, rimozione righe vuote e standardizzazione dei nomi dei giocatori e dei ruoli.
* **Normalizzazione dei Ruoli**: Uniformazione delle posizioni in campo per permettere filtri aggregati precisi.
* **Gestione Formati Internazionali**: Risoluzione dei conflitti tra formati data US/EU tramite le impostazioni locali di Power Query.
* **Data Modeling (DAX)**: Implementazione di misure dinamiche (`AVERAGE`) per il calcolo dello Stress Medio e dell'Indolenzimento, garantendo report interattivi e performanti.

## 📊 Visualizzazioni
![Dashboard Performance](dashboard_performance.png)
![Analisi Infortuni](analisi_infortuni.png)

## 🔧 Tech Stack
* **Microsoft Excel**: Pulizia e validazione dati.
* **Power BI Desktop**: Data modeling e visualizzazione.
* **Power Query (M Language)**: ETL e automazione del processo di pulizia.
* **DAX**: Logiche di calcolo avanzate.
