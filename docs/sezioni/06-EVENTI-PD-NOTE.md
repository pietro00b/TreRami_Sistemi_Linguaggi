# 6. Gli eventi: le sottopatch "pd note"

Tutti e tre i rami condividono lo stesso meccanismo di generazione degli eventi, contenuto in una sottopatch chiamata "pd note". La sottopatch produce un segnale di inviluppo che i rami usano per modellare l'ampiezza.

Un oggetto `metro` genera una successione regolare di impulsi. A ogni impulso viene inviato un messaggio a `vline~`, che genera il segnale di inviluppo vero e proprio. Quale messaggio venga inviato dipende dall'ultima nota MIDI ricevuta. Un oggetto `sel` confronta il numero di nota con i quattro valori previsti e seleziona l'inviluppo corrispondente.

Il periodo del metro è invece governato da un control change, e dunque disegnabile come curva in Reaper. Lo stesso valore comanda anche l'accensione. A zero il metro si arresta e il ramo tace.

Gli inviluppi disponibili sono quattro, scelti per occupare quattro ordini di grandezza diversi. Un impulso di pochi millisecondi, un grano di qualche decina, un gesto di circa due decimi di secondo e un inviluppo completo di circa un secondo e mezzo con attacco, decadimento, mantenimento e rilascio.

## Le scale di conversione

I control change trasportano numeri interi da 0 a 127, mentre i parametri del patch sono frequenze, tempi e fattori di merito. La conversione non è lineare ma esponenziale. Ogni conversione è realizzata da una catena di quattro oggetti: divisione per 127, moltiplicazione per una costante, esponenziale, moltiplicazione per il valore minimo. Viene raccolta in una sottopatch `pd exp-freq` oppure `pd exp-metro`. La costante determina l'ampiezza della gamma. Le frequenze coprono circa otto ottave fra 20 Hz e poco meno di 5 kHz, i periodi del metro tre decadi, i fattori di merito un intervallo da 0,5 a 200.

Per le frequenze la gamma è stata divisa in sedici parti per ottava. Dividere l'ottava in dodici parti produrrebbe il semitono temperato, e dunque altezze riconoscibili come note della scala cromatica, sollecitando un ascolto di tipo armonico. Con sedici divisioni il passo vale settantacinque centesimi, lasciando come unico intervallo riconoscibile l'ottava.

![La sottopatch pd note](docs/images/note.png){width=100%}
