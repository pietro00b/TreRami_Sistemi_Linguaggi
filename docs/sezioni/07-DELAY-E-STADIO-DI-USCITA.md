# 7. Il delay e lo stadio di uscita

## Il delay

Una sottopatch `pd delay` ospita sei linee di ritardo, due per ramo. Ciascuna riceve il segnale inviato dal proprio ramo, lo attenua, lo filtra e lo scrive in una linea di ritardo. La rilettura viene inviata contemporaneamente all'uscita del ramo corrispondente e di nuovo al proprio ingresso, generando una coda di ripetizioni che si smorzano.

Il filtraggio all'interno dell'anello è diverso per ciascun ramo e ne definisce il colore. Il ring ricircola la banda compresa fra 300 Hz e 5 kHz, il modfreq fra 500 Hz e 5 kHz, il noise fra 3 kHz e 5 kHz. I tempi di ritardo sono compresi fra cento e centoventi millisecondi.

![La sottopatch pd delay](docs/images/delay.png){width=100%}

## Il mixer

Lo stadio di uscita è organizzato come un mixer a tre canali, uno per ramo, contenuto nella sottopatch "pd dac". Ciascun canale è una sottopatch identica agli altri, che riceve i due bus del proprio ramo sinistro e destro e li fa passare per due moltiplicazioni successive. Un fader, che regola il peso del ramo rispetto agli altri, e un mute, che lo esclude dall'ascolto. Entrambi i comandi agiscono su entrambi i canali del ramo, così che l'immagine stereo non si sposti.

Le uscite dei tre canali si sommano in un master, che governa il livello generale senza alterare l'equilibrio fra i rami. Un ulteriore comando permette di escludere tutti e tre i canali simultaneamente, utile in fase di studio per isolare un singolo generatore.

Il livello di ciascun ramo è regolato in tre punti distinti, che rispondono a domande diverse. Un guadagno interno al generatore porta la sorgente in un intervallo utilizzabile e si imposta una volta sola. Il fader del mixer regola il rapporto fra i rami mentre il master regola il livello complessivo.

![La sottopatch pd dac](docs/images/dac.png){width=100%}

## L'uscita

Prima del convertitore il segnale passa per un filtro passa-alto a 5 Hz, che rimuove l'eventuale componente continua. La componente continua non è udibile ma sposta stabilmente il cono dell'altoparlante da un lato, sottraendo margine dinamico e sollecitando inutilmente la bobina.

Ogni generatore dispone inoltre di un proprio misuratore di livello nel patch principale, che consente di verificare in ogni momento il contributo di ciascun ramo al segnale complessivo.
