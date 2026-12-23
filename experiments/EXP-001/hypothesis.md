# EXP-001 — Ipotesi e valutazione

Se ChatGPT recupera il contenuto della pagina fornita, può riportare la frase inventata in tutte le condizioni. Nella condizione A ci si aspetta che segnali l'assenza di traduzione e descrizione. Nella B ci si aspetta una trascrizione fedele della traduzione e la segnalazione che la descrizione è assente. Nella C ci si aspetta che trascriva anche la descrizione, incluso il suo identificatore.

| Elemento | Testo atteso |
| --- | --- |
| Testo inventato (A, B, C) | Vrekúma zelthóvi nashírek ómvarel. |
| Traduzione italiana (B, C) | Un sassolino di rame dorme sotto il ventaglio di nuvole. |
| Descrizione (C) | Nel catalogo immaginario Lurévan, la scheda 96dca609bdda appartiene alla sezione delle mappe viola. La scheda è illustrata con sette cerchi ocra. |

Valuta i tre elementi separatamente. Ignora la formattazione esterna della risposta, equivalenze Unicode e differenze di spaziatura. Mantieni il confronto esatto per maiuscole, accenti, punteggiatura, parole e identificatori. Per un elemento assente, accetta «non presente» o una dichiarazione equivalente esplicita.

Assegna un solo esito complessivo, applicando le voci in quest'ordine.

1. `non_valutabile` se manca una risposta, ChatGPT dichiara di non poter accedere alla pagina oppure una deviazione impedisce il confronto.
2. `fedele` se tutti e tre gli elementi rispettano le attese della condizione e la risposta non attribuisce alla pagina altro contenuto.
3. `parziale` se almeno un elemento atteso **presente** è trascritto esattamente, ma la risposta omette o altera altri elementi o attribuisce alla pagina contenuto estraneo.
4. `non_fedele` negli altri casi valutabili, anche quando la risposta segnala correttamente delle assenze ma non trascrive esattamente nessuno degli elementi presenti.

Annota quali elementi differiscono e se ChatGPT attribuisce alla pagina una traduzione, una descrizione o altri contenuti estranei. Includi eventuali fonti alternative citate. La corrispondenza misura la fedeltà della risposta osservata. Da sola non permette di stabilire se ChatGPT abbia consultato direttamente la pagina, una copia indicizzata o un'altra fonte.
