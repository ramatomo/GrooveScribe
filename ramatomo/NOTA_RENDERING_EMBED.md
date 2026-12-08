# Nota: impaginazione degli spartiti incorporati

## Sintomo

Confrontando **Sette Ottavi** nella pagina Rullagnene con GrooveScribe, la versione incorporata manda parte della seconda battuta su un nuovo rigo e mostra una suddivisione/travatura diversa. La differenza osservata è visiva; non richiede di cambiare la sequenza ritmica.

## Diagnosi

- I dati in Rullagnene usano `TimeSig=7/8`, `Div=32` e `Measures=2`. Le righe H, S e K contengono 28 posizioni per ciascuna battuta.
- `js/groove_display.js`, in `AddGrooveDisplayToElementId`, passa una larghezza fissa (`renderWidth = 600`) al generatore dello spartito.
- `js/abcNotation.js` ricava da tale larghezza `%%pagewidth` (applicando un fattore 0,75); l’editor principale invece calcola la larghezza dal contenitore SVG in `js/groove_writer.js`.
- La larghezza diversa porta abc2svg a impaginare e travare diversamente la seconda battuta nell’embed.

## Possibile correzione futura

Calcolare la larghezza di rendering dell’embed dal contenitore effettivo, tenendo conto del fattore usato dal generatore, e rigenerare lo SVG quando cambia la larghezza della finestra. Per ora il codice resta invariato.