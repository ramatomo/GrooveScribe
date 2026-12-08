# Proposta: aprire l'editor GrooveScribe di ramatomo

Alcuni collegamenti dei ritmi incorporati aprono ancora l'editor su
Mike's Lessons, anche quando il visualizzatore viene caricato dalla
versione di ramatomo.

## Modifiche proposte

- In `js/urlSerialization.js`, cambiare l'indirizzo usato per la
  destinazione `fullGrooveScribe`, utilizzata dal pulsante del player
  che apre l'editor completo.
- In `js/groove_display.js`, cambiare l'indirizzo del collegamento sullo
  spartito, quando l'opzione `linkToEditor` è attiva.
- Usare `https://ramatomo.github.io/GrooveScribe/` come indirizzo
  dell'editor e mantenere i dati del ritmo nella query dell'URL.

## Verifica

Provare entrambi i collegamenti con un ritmo e verificare che l'editor
si apra con le note e le impostazioni del ritmo selezionato. Il
collegamento sullo spartito è attualmente disattivato nella pagina
Rullagnene, ma è usato dagli embed che attivano `linkToEditor`.
