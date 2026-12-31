# Costalva

**Sai cosa firmi. Sai come uscirne.**

[Costalva](https://costalva.com) è un agente AI per famiglie e imprese. Spiega bollette, contratti e polizze in parole semplici, dice se paghi troppo e l'ultimo giorno per uscire.

- [Prova Costalva](https://costalva.com): gratis, senza registrarsi
- [Cos'è Costalva](https://costalva.com/cos-e-costalva): cosa fa, cosa non fa, chi c'è dietro
- [Le domande più comuni](https://costalva.com/domande/) su contratti, polizze e bollette
- [Come si esce da un contratto](https://costalva.com/#contratti): quindici contratti pubblici, letti uno per uno

## Come funziona

1. Fai una foto a una bolletta o a un contratto, apri un PDF, oppure scrivi quanto paghi.
2. Costalva ti spiega cosa c'è scritto, quanto paghi in un anno e fino a quando puoi uscire.
3. Ti prepara la lettera e tiene il conto dei giorni. La decisione resta tua.

Quello che scrivi, apri o fotografi resta sul tuo dispositivo. I prezzi vengono da pagine ufficiali, con la fonte accanto. Nessun fornitore paga per comparire. Non è un parere legale.

## In English

Costalva explains bills, contracts and insurance policies in plain Italian. It tells you whether you are paying too much, and the last day to get out. It works in Italy, for households and small businesses. It is free and needs no sign-up. [Read this in English](https://costalva.com/en): it counts your last day to cancel and writes the letter in Italian.

## Il codice

`index.html` è la pagina, `app.js` è l’agente, `domande/` le risposte corte, `esci/` i contratti già letti, `ocr/` il lettore delle foto, `offerte.json` i prezzi di luce e gas.

## Programmi di altri

Le foto le legge [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache 2.0) e i PDF li apre [PDF.js](https://github.com/mozilla/pdf.js) (Apache 2.0). Le licenze sono nelle cartelle `ocr` e `pdf`.

---

Un progetto di [Manuel Sorrentino](https://manuelsorrentino.com), Roma. Online dal 25 dicembre 2026. Cerca i primi venti casi veri e un socio tecnico: manuel.s.ventures5@gmail.com
