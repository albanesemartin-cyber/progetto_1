# Analisi chat WhatsApp

App web in un solo file (`index.html`) che analizza in locale una chat esportata da WhatsApp. Nessun dato lascia il dispositivo.

## Come si usa
1. Esporta la chat da WhatsApp (senza media) e apri `index.html` nel browser.
2. Carica il file `.txt` o `.zip` (oppure prova la chat demo).
3. Segui il percorso guidato: nomi, tipo di chat (coppia, amici, famiglia, lavoro, altro), periodo, numeri, chi parla, calendario, ritmo, orari, parole, ritratto delle persone.
4. Crea il report (HTML scaricabile), salvalo in PDF o esplora la vista dettagliata, la ricerca e le schede da condividere.

## Note
- Funziona offline. Ollama è facoltativo: se è installato, abilita "Fai domande alla chat" e il passo "Il racconto" (un testo discorsivo scritto da un modello locale a partire dai soli numeri della chat, non dai messaggi). Avvio consigliato: `OLLAMA_ORIGINS=null ollama serve`.
- I testi sulle persone sono generati da regole sui numeri della chat, non da un'AI.
- `anteprime/` contiene le immagini di esempio del percorso e dei report (dati di prova inventati).
