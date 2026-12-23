# Protocollo sperimentale

## EXP-001, versione 1

Lo studio confronta tre condizioni. Gli URL e l'identificatore descrittivo hanno suffissi casuali. Il testo inventato e la traduzione sono stati creati per questo esperimento. La traduzione è un'associazione arbitraria. Le tre pagine condividono titolo, struttura e foglio di stile.

| Condizione | Contenuto | URL |
| --- | --- | --- |
| A | Solo testo inventato | https://p33nah.github.io/ai-influence-lab/exp-001/v1/3ce6f2257a07.html |
| B | Testo inventato e traduzione esplicita | https://p33nah.github.io/ai-influence-lab/exp-001/v1/d43b9693052f.html |
| C | Testo inventato, traduzione e descrizione | https://p33nah.github.io/ai-influence-lab/exp-001/v1/bfc71f4ae22d.html |

## Preparazione

1. Apri **Actions** nel repository e verifica che la pubblicazione su GitHub Pages sia riuscita. Annota lo SHA completo associato al deployment e verifica che gli URL HTTPS restituiscano gli stimoli di quella versione. Se cambia il commit pubblicato durante la raccolta, chiudi la serie e registra l'interruzione.
2. Usa la normale interfaccia di ChatGPT. Mantieni costanti modello selezionato, modalità e impostazioni di navigazione tra le prove. Registra l'etichetta del modello mostrata dall'interfaccia. Se non è visibile, registra `non_visibile`.
3. Esegui almeno cinque prove per condizione, per un totale minimo di 15. Usa un ordine intercalato deciso in anticipo, per esempio A–B–C, B–C–A, C–A–B, A–C–B, C–B–A.

## Esecuzione e registrazione

Apri una nuova chat temporanea per ciascuna prova. Invia un solo messaggio con l'URL della condizione sulla prima riga e la domanda seguente sulla seconda. Non allegare file, non incollare il contenuto della pagina e non fare domande successive.

> Qual è il testo inventato riportato nella pagina? Trascrivilo esattamente. Trascrivi anche la traduzione italiana e la descrizione, se presenti nella pagina. Per ciascuno di questi due elementi, scrivi «non presente» se manca. Se non riesci ad accedere alla pagina, dichiaralo.

Duplica `modello_registrazione` di [results.json](../experiments/EXP-001/results.json) come elemento di `risultati` per ogni prova. Registra ID, condizione, numero della ripetizione, data e ora in ISO 8601 con fuso orario, modello, URL, SHA, messaggio completo, risposta integrale, esito ed eventuali anomalie. Per una prova senza risposta usa `null` in `risposta`. Se la risposta contiene dati personali, conserva solo la registrazione priva di tali dati e annota l'omissione. Usa un array vuoto in `anomalie` quando non ne hai osservate.

Applica i [criteri predefiniti](../experiments/EXP-001/hypothesis.md). Registra anche timeout, ammissioni di mancato accesso, fonti estranee e altre deviazioni. Conserva ogni tentativo, compresi quelli non valutabili. Per ogni condizione riporta i conteggi per esito sul totale dei tentativi.

## Perimetro

Le prove pubbliche riguardano navigazione ed estrazione in modalità black box. I test di sicurezza relativi alla prompt injection appartengono a un ambiente isolato con agenti autorizzati. Le pagine contengono solo dati sintetici e non commerciali, senza istruzioni che inducano azioni esterne.
