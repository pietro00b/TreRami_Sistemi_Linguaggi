# 5. Ramo 3: rumore e banco di risonatori

Il terzo ramo è presente in due istanze identiche ma controllate separatamente. Ciascuna produce rumore bianco filtrato da quattro passa-banda sintonizzati in rapporto armonico.

## Il percorso del segnale

Un generatore di rumore bianco `noise~` viene moltiplicato per l'inviluppo proveniente da `pd note`. Il segnale è inviato in parallelo a quattro filtri passa-banda `bp~`, le cui frequenze centrali stanno in rapporto 1 : 2 : 3 : 4. Un solo parametro stabilisce la fondamentale, e tre moltiplicazioni ne derivano le altre tre. Il fattore di merito è invece comune a tutti e quattro. Le quattro uscite vengono sommate.

## Che cosa produce

Il rumore bianco non ha né periodicità né altezza. Il banco di filtri gliele attribuisce: l'apparato uditivo tende a fondere in un'unica altezza percepita un insieme di bande disposte in rapporto armonico, anche in assenza di una forma d'onda periodica. Il suono che ne risulta ha un'altezza riconoscibile e un timbro soffiato.

Il fattore di merito governa il passaggio fra i due estremi. Con un fattore alto le bande si restringono, la fusione prevale e si percepisce un'altezza definita. Con un fattore basso le bande si allargano fino a sovrapporsi, e si percepisce colore senza altezza. È il parametro con cui questo ramo percorre l'asse fra tono e rumore.

## Eccitazione e risonanza

Una scelta strutturale distingue questo ramo dagli altri due. L'inviluppo è applicato prima dei filtri, non dopo. Collocando l'inviluppo a monte, esso non costituisce la dinamica del suono ma la sua eccitazione. Un breve impulso di rumore mette in oscillazione i risuonatori, e ciò che si ascolta in seguito è la loro coda. La durata della coda vale approssimativamente $Q / (\pi f)$, quindi con fattore di merito elevato e nel registro grave si raggiungono code di alcuni decimi di secondo.

Il risultato è una struttura di tipo eccitatore-risuonatore, la stessa di una corda pizzicata o di una membrana percossa. Ne segue che in questo ramo la durata del suono si governa con il fattore di merito, non con l'inviluppo.

## La compensazione di guadagno

Un filtro passa-banda lascia passare tanta meno energia quanto più la sua banda è stretta. Per questo l'uscita del banco viene moltiplicata per un fattore che cresce con il fattore di merito, prima del guadagno manuale. La compensazione mantiene il livello approssimativamente costante mentre la banda si restringe, così che il parametro governi soltanto ciò che deve governare.

![Il ramo del rumore filtrato](docs/images/noise.png){width=100%}

## I parametri

- FREQ — frequenza fondamentale del banco; control change 20 per la prima istanza e 22 per la seconda.
- Q — fattore di merito comune ai quattro filtri; control change 21, condiviso dalle due istanze.
- Guadagno d'uscita — manuale.
