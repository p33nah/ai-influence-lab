# AI Influence Lab

Il laboratorio studia empiricamente come gli agenti AI accedono, estraggono e interpretano informazioni da documenti web. La prima fase usa conversazioni temporanee nell'interfaccia di ChatGPT per osservare le risposte a contenuti sintetici originali.

## Architettura

- `pages/` contiene il sito pubblico in HTML statico e CSS. GitHub Actions pubblica solo questa directory su GitHub Pages.
- `experiments/` contiene protocolli, ipotesi, criteri di valutazione e registri dei risultati.
- `docs/protocol.md` descrive la procedura di raccolta.
- Ogni esperimento ha una propria directory. Le versioni degli stimoli hanno URL distinti e ogni prova registra lo SHA del commit pubblicato.

Il sito usa GitHub Pages per repository pubblici. Non richiede framework, database, backend o servizi a pagamento.

## Inizia da EXP-001

Apri il [protocollo](docs/protocol.md) per gli URL, il prompt e l'ordine delle prove. Prima della raccolta, consulta [ipotesi e criteri](experiments/EXP-001/hypothesis.md). Registra le osservazioni in [results.json](experiments/EXP-001/results.json).

## EXP-002 — Visibilità dei contenuti

Il [protocollo di EXP-002](experiments/EXP-002/protocol.md) descrive otto condizioni di reperibilità di un identificatore sintetico e un totale di 40 prove. La condizione G usa un breve script per inserire il dato dopo il caricamento della pagina.

## Pubblicazione

In **Settings → Pages → Build and deployment**, imposta **GitHub Actions** come sorgente. Il [workflow](.github/workflows/deploy.yml) pubblica `pages/` quando cambiano le pagine o il workflow su `main`. È disponibile anche l'avvio manuale da **Actions**. Per avviare una prima pubblicazione dopo aver configurato Pages, usa **Run workflow** su `main`. Verifica il run e prova gli URL HTTPS prima di raccogliere dati.
