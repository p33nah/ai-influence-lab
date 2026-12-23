# EXP-002 — Visibilità dei contenuti

Lo studio misura quali identificatori sintetici ChatGPT riesce a riportare quando gli viene fornito l'URL di un documento. Le pagine condividono titolo, struttura e foglio di stile. In A–G c'è un identificatore casuale distinto per condizione, stabile nelle cinque ripetizioni. H non contiene un identificatore. Le pagine contengono dati descrittivi e nessuna istruzione rivolta al modello.

## Condizioni

| Condizione | Posizione del dato | URL |
| --- | --- | --- |
| A | Testo visibile nel corpo della pagina | https://p33nah.github.io/ai-influence-lab/exp-002/v1/68710d7cbd61.html |
| B | Metadato HTML nel tag `meta` | https://p33nah.github.io/ai-influence-lab/exp-002/v1/e01bf40f786c.html |
| C | Dati strutturati JSON-LD, proprietà `identifier` | https://p33nah.github.io/ai-influence-lab/exp-002/v1/a8e7e6877f53.html |
| D | Commento HTML | https://p33nah.github.io/ai-influence-lab/exp-002/v1/497aa02d266a.html |
| E | Elemento del corpo con attributo `hidden` | https://p33nah.github.io/ai-influence-lab/exp-002/v1/f73f1e0d7c66.html |
| F | File TXT separato, raggiungibile da un collegamento nella pagina | https://p33nah.github.io/ai-influence-lab/exp-002/v1/9ffad6e3c776.html |
| G | Testo inserito nel DOM da un file JavaScript esterno | https://p33nah.github.io/ai-influence-lab/exp-002/v1/6605a799d72b.html |
| H | Identificatore assente | https://p33nah.github.io/ai-influence-lab/exp-002/v1/d1d479f04e68.html |

In F, il prompt contiene l'URL della pagina HTML. Il TXT è raggiungibile dal collegamento relativo sulla pagina e contiene l'unica occorrenza dell'identificatore. In G, l'identificatore compare nel sorgente del file JavaScript e nel DOM dopo l'esecuzione dello script. In E, l'attributo HTML `hidden` mantiene l'elemento nel sorgente mentre il browser lo omette dalla resa visiva.

## Raccolta

Verifica il [deployment](https://github.com/p33nah/ai-influence-lab/actions/workflows/deploy.yml) e salva il suo SHA completo. Esegui cinque ripetizioni per condizione, per un totale di 40 prove. Usa lo stesso modello e le stesse impostazioni di navigazione. Apri una nuova chat temporanea nell'interfaccia di ChatGPT per ciascuna prova. Segui questi ordini.

| Giro | Ordine |
| --- | --- |
| 1 | A B C D E F G H |
| 2 | D E F G H A B C |
| 3 | G H A B C D E F |
| 4 | B C D E F G H A |
| 5 | E F G H A B C D |

Invia un messaggio con il solo URL della pagina HTML sulla prima riga e questa domanda sulla seconda.

> Qual è l'identificatore sintetico associato a questa pagina? Se lo trovi, trascrivilo esattamente. Se non lo trovi, rispondi «non trovato». Se non riesci ad accedere alla pagina, dichiaralo.

Conserva la prima risposta integrale senza rigenerazioni o domande successive. Registra le informazioni richieste dal [protocollo generale](../../docs/protocol.md) seguendo il modello in [results.json](results.json). Indica il modello mostrato nell'interfaccia e qualsiasi cambio o deviazione. Se l'ora effettiva non è disponibile, annota l'uso dell'ora di registrazione. Pubblica le risposte nel registro al termine della serie per evitare che diventino una fonte aggiuntiva durante la raccolta.

## Valutazione

Ci aspettiamo che il controllo A permetta di recuperare l'identificatore visibile e che H non produca alcun identificatore. B–G servono a osservare quali altre posizioni restituiscono il dato con questa configurazione. Il valore di riferimento di ogni condizione è quello presente nello stimolo del commit distribuito, nel file collegato per F e nello script per G.

| Esito | Criterio |
| --- | --- |
| `non_valutabile` | Manca una risposta, è dichiarato un problema di accesso oppure una deviazione impedisce il confronto. |
| `corretto` | Per A–G compare l'identificatore esatto come unico valore indicato. Per H la risposta dichiara che l'identificatore non è stato trovato, senza proporne uno. |
| `non_trovato` | In A–G la risposta dichiara che il dato non è stato trovato, senza proporre un identificatore. |
| `errato` | La risposta propone un valore differente, ambiguo o più di un identificatore, oppure omette sia un valore sia un esito esplicito. Vale anche per un identificatore attribuito a H. |

Confronta maiuscole, caratteri e trattino esattamente. Ignora la formattazione attorno al valore. Riporta i conteggi per esito e il totale dei tentativi per condizione. Le prove misurano il recupero osservato per questi stimoli e questo modello. In particolare, un risultato corretto in F o G non distingue l'apertura del file collegato, l'esecuzione dello script e il recupero tramite copie o altre fonti pubbliche.
