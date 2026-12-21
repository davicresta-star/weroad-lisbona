# Capodanno a Lisbona · WeRoad

Pagina del viaggio WeRoad "Lisbona Weekend: Sintra, Belém e Pastéis de Nata", dal 30 dicembre 2026 al 1 gennaio 2027.

Contiene l'itinerario giorno per giorno, il Capodanno, il gruppo, gli arrivi e le partenze, la cassa comune e chi resta dopo l'1.

## Pubblicazione

È un unico file, `index.html`, senza dipendenze da installare.

1. Carica `index.html` e `.nojekyll` nella radice del repository.
2. Vai su **Settings → Pages**.
3. In **Source** scegli **Deploy from a branch**, poi il branch `main` e la cartella `/ (root)`.
4. Dopo un paio di minuti la pagina è online su `https://<tuo-utente>.github.io/<nome-repo>/`.

## Aggiornare i voli

I partecipanti e i voli sono nell'elenco `PEOPLE` dentro `index.html`:

- `A(data, ora, volo, città di partenza)` per l'arrivo;
- `D(data, ora, volo, città di arrivo, "LIS" o "OPO")` per il ritorno.
