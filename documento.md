---
abstract: |
  Il lavoro presenta uno strumento di sintesi costruito in Pure Data e governato da una partitura scritta nella Digital audio workstation (DAW) Reaper. Lo strumento è composto da tre generatori indipendenti: una modulazione ad anello in retroazione, una modulazione di frequenza in retroazione e rumore bianco filtrato da un banco di filtri passa banda. Tutti e tre i generatori condividono lo stesso impianto di controllo e lo stesso vocabolario di parametri. Reaper non produce suono ma invia a Pure Data messaggi MIDI che agiscono sui parametri dei generatori nel tempo. La tesina descrive il funzionamento interno di ciascun ramo, il protocollo di comunicazione fra i due programmi e lo stadio di uscita.
---

# 1. Descrizione generale

Il sistema nasce dall'esigenza di tenere separate due cose che in una patch unica tendono a confondersi. Come suona uno strumento e cosa fa nel tempo. Il suono è prodotto da una patch in Pure Data; la sua evoluzione è scritta su una timeline in Reaper, che manda alla patch soltanto messaggi di controllo.

Pure Data contiene tre generatori, chiamati nel seguito rami. Ciascuno è costruito su un meccanismo di sintesi diverso e produce una famiglia di suoni riconoscibile. Il primo per modulazione ad anello, il secondo per modulazione di frequenza, il terzo per filtraggio risonante di rumore bianco. I tre lavorano in parallelo e non si scambiano segnale. Si incontrano solo all'uscita in un mixer a tre canali costruito sempre su Pure Data.

Reaper ospita quattro tracce MIDI, una per ramo più una di riserva per i controlli generali. Ogni traccia scrive automazioni di control change e qualche nota. Il flusso viene trasmesso a Pure Data attraverso un bus MIDI virtuale. Premendo play, la timeline percorre le proprie curve e la patch suona di conseguenza. Il brano è quindi su supporto fisso nella sua scrittura, ma resta prodotto in tempo reale. È possibile intervenire su alcuni controlli durante l'esecuzione senza doverli scrivere come automazioni.

![La patch principale in Pure Data](docs/images/patch-principale.png){width=100%}

![Le tracce MIDI in Reaper](docs/images/reaper.png){width=100%}


# 2. Il controllo: Reaper e Pure Data

I due programmi comunicano attraverso il protocollo MIDI, che mette a disposizione due campi per indirizzare un messaggio: il canale (da 1 a 16) e il numero di control change (da 0 a 127). Il sistema usa i due campi per due scopi distinti: il canale identifica il ramo di destinazione, il numero di control change identifica la funzione.

Il canale 1 è assegnato al ring, il 2 al modfreq, il 3 al noise. Gli stessi numeri di control change hanno lo stesso significato su tutti e tre: i numeri da 20 a 22 governano le frequenze del generatore, il 23 e il 24 la densità degli eventi.

Il canale non è scritto dentro i dati MIDI ma forzato in uscita dalla traccia, nelle impostazioni di routing di Reaper. Ne segue che un item copiato da una traccia all'altra viene re-indirizzato automaticamente, e la stessa figura scritta per un ramo si può provare su un altro senza modificarla.

In Pure Data una sottopatch dedicata, "pd citlin", raccoglie i messaggi in arrivo e li smista. Contiene tredici coppie di oggetti della forma `[ctlin 20 1]` → `[send ct20.1]`, dove `ctlin` filtra simultaneamente il numero di control change e il canale, e `send` ribattezza il valore con un nome parlante. Dentro i rami il corrispondente `[r ct20.1]` riceve quel valore.

## Controller e note

Il sistema distingue due tipi di messaggio secondo quello che portano. Un control change porta uno stato continuo. È definito in ogni istante. Una nota porta un evento discreto. Esiste in un istante solo.

Nel sistema la distinzione separa la densità degli eventi e la loro frequenza, che è uno stato affidato al control change, dalla forma dell'inviluppo che li modella, che è un evento affidato a una nota. Le note impiegate sono quattro — 36, 38, 40 e 42 (C2-D2-E2-F#2) — identiche su tutti e tre i canali.


# 3. Ramo 1: modulazione ad anello in retroazione

Il primo ramo è costruito su due voci speculari. Ciascuna combina una sorgente sintetica con un anello di retroazione.

## Il percorso del segnale

Un oscillatore sinusoidale `osc~` genera la sorgente, alla frequenza indicata dal parametro "freq". Il suo segnale passa per un filtro risonante `vcf~`, la cui frequenza centrale è data dal parametro "res" e il cui fattore di merito è dato dal parametro "q". Il filtro è applicato a una sinusoide, quindi non ne altera il contenuto spettrale ma ne modifica l'ampiezza in funzione della distanza fra la frequenza dell'oscillatore e quella del filtro: quando "freq" attraversa "res" il suono emerge, altrove si attenua.

In parallelo, una linea di ritardo rilegge il segnale scritto ottanta millisecondi prima (`delread~ delay6 80`) e lo moltiplica per un secondo oscillatore, alla frequenza indicata dal parametro RM. È questa moltiplicazione la modulazione ad anello.

![Il ramo della modulazione ad anello](docs/images/ring.png){width=100%}

I due segnali — la sorgente filtrata e il ritardo modulato — vengono sommati. La somma è moltiplicata per l'inviluppo proveniente dalla sottopatch `pd note`, poi per un guadagno manuale, e infine inviata contemporaneamente a tre destinazioni: l'uscita del ramo, la mandata al delay globale e, soprattutto, di nuovo dentro la linea di ritardo (`delwrite~ delay6 1000`).

## Che cosa produce

La moltiplicazione di due segnali produce, per ogni coppia di componenti, la loro somma e la loro differenza di frequenza. Moltiplicando un segnale per una sinusoide di frequenza $f_m$, ogni componente del segnale a frequenza $f$ genera due bande laterali a $f + f_m$ e $f - f_m$, mentre la componente originaria scompare. Se il rapporto fra le frequenze non è intero, il risultato è inarmonico: da qui il timbro metallico, di campana, caratteristico della modulazione ad anello.

La differenza rispetto a un modulatore ad anello ordinario sta nel fatto che qui la moltiplicazione è iterata. Il segnale, dopo essere stato modulato, viene riscritto nella linea di ritardo e torna a essere modulato ottanta millisecondi dopo. Al primo passaggio si formano due bande laterali, al secondo quattro, al terzo otto: lo spettro prolifera progressivamente e si infittisce. La sorgente filtrata, che viene sommata a ogni giro, reimmette continuamente materiale fresco nell'anello, impedendo che il suono si esaurisca.

## I parametri

Dei quattro parametri di ciascuna voce, due sono raggiunti dalla partitura e due si impostano a mano nel patch.

- FREQ — frequenza della sorgente; control change 20 (voce sinistra) e 21 (voce destra).
- RES — frequenza centrale del filtro risonante; control change 22, comune alle due voci con scale leggermente diverse.
- Q — fattore di merito del filtro; manuale.
- RM — frequenza della modulante; manuale.


# 4. Ramo 2: modulazione di frequenza in retroazione

Il secondo ramo impiega due oscillatori disposti in serie: il primo non viene mai ascoltato, serve soltanto a modulare la frequenza del secondo. L'uscita del secondo, oltre a essere il suono del ramo, rientra a modulare il primo, chiudendo un anello di retroazione che abbraccia l'intera catena.

## Il percorso del segnale

Il primo oscillatore riceve dal `receive~ feedback` il segnale d'uscita del ramo. Questo viene moltiplicato per un valore di profondità (parametro mod2) e sommato alla frequenza portante (parametro osc2): la somma diventa la frequenza istantanea dell'oscillatore. Il suo segnale è inviato, tramite `s~ osc`, al secondo oscillatore.

Il secondo oscillatore funziona allo stesso modo: riceve il segnale del primo, lo moltiplica per una profondità (parametro mod1) e lo somma alla propria portante (parametro osc1). La sua uscita è moltiplicata per l'inviluppo proveniente da `pd note` e per un guadagno (parametro vol), e inviata alle uscite del ramo, alle mandate del delay e all'ingresso della retroazione.

![Il ramo della modulazione di frequenza](docs/images/modfreq.png){width=100%}

## Che cosa produce

Nella modulazione di frequenza la portante genera bande laterali a $f_c \pm n \cdot f_m$, con ampiezze descritte dalle funzioni di Bessel dell'indice di modulazione. L'indice, il rapporto fra la profondità della deviazione e la frequenza della modulante, determina quante bande siano effettivamente udibili. A indice basso il suono resta prossimo a una sinusoide, al crescere dell'indice lo spettro si allarga progressivamente. Un rapporto intero fra portante e modulante produce uno spettro armonico, un rapporto irrazionale uno spettro inarmonico.

La disposizione in retroazione aggiunge una proprietà che la modulazione di frequenza ordinaria non ha. Poiché il segnale d'uscita torna a modulare la propria catena, aumentando la profondità lo spettro si allarga in modo continuo. Da sinusoide a forma d'onda ricca, fino a un regime caotico indistinguibile dal rumore.

## I parametri

- OSC1 — portante dell'oscillatore udibile; control change 20.
- MOD1 — profondità con cui il primo oscillatore modula il secondo; control change 21.
- OSC2 — portante dell'oscillatore modulante; control change 22.
- MOD2 — profondità della retroazione; manuale.
- VOL — guadagno d'uscita; manuale.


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


# 6. Gli eventi: le sottopatch "pd note"

Tutti e tre i rami condividono lo stesso meccanismo di generazione degli eventi, contenuto in una sottopatch chiamata "pd note". La sottopatch produce un segnale di inviluppo che i rami usano per modellare l'ampiezza.

Un oggetto `metro` genera una successione regolare di impulsi. A ogni impulso viene inviato un messaggio a `vline~`, che genera il segnale di inviluppo vero e proprio. Quale messaggio venga inviato dipende dall'ultima nota MIDI ricevuta. Un oggetto `sel` confronta il numero di nota con i quattro valori previsti e seleziona l'inviluppo corrispondente.

Il periodo del metro è invece governato da un control change, e dunque disegnabile come curva in Reaper. Lo stesso valore comanda anche l'accensione. A zero il metro si arresta e il ramo tace.

Gli inviluppi disponibili sono quattro, scelti per occupare quattro ordini di grandezza diversi. Un impulso di pochi millisecondi, un grano di qualche decina, un gesto di circa due decimi di secondo e un inviluppo completo di circa un secondo e mezzo con attacco, decadimento, mantenimento e rilascio.

## Le scale di conversione

I control change trasportano numeri interi da 0 a 127, mentre i parametri del patch sono frequenze, tempi e fattori di merito. La conversione non è lineare ma esponenziale. Ogni conversione è realizzata da una catena di quattro oggetti: divisione per 127, moltiplicazione per una costante, esponenziale, moltiplicazione per il valore minimo. Viene raccolta in una sottopatch `pd exp-freq` oppure `pd exp-metro`. La costante determina l'ampiezza della gamma. Le frequenze coprono circa otto ottave fra 20 Hz e poco meno di 5 kHz, i periodi del metro tre decadi, i fattori di merito un intervallo da 0,5 a 200.

Per le frequenze la gamma è stata divisa in sedici parti per ottava. Dividere l'ottava in dodici parti produrrebbe il semitono temperato, e dunque altezze riconoscibili come note della scala cromatica, sollecitando un ascolto di tipo armonico. Con sedici divisioni il passo vale settantacinque centesimi, lasciando come unico intervallo riconoscibile l'ottava.

![La sottopatch pd note](docs/images/note.png){width=100%}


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


# 8. Conclusioni

Il sistema descritto nelle pagine precedenti nasce da una separazione netta fra due cose che in una patch unica tendono a sovrapporsi, lo strumento e la partitura. Pure Data contiene soltanto il meccanismo che produce il suono mentre Reaper contiene soltanto la sua evoluzione nel tempo. Il confine fra i due passa per un bus MIDI, e il protocollo che lo attraversa è composto da due soli tipi di messaggio, il control change, che descrive uno stato continuo, e la nota che segnala un evento. Ogni parametro del sistema è stato classificato secondo questa distinzione.

Da questa scelta discendono le proprietà più utili dello strumento. L'indirizzamento per canale e numero di control change rende ogni ramo raggiungibile senza ambiguità e consente di aggiungere un parametro senza toccare gli altri. Le scale esponenziali comuni fanno sì che lo stesso gesto, un'automazione che sale da 0 a 127, produca lo stesso tipo di movimento percettivo sulle frequenze, sui fattori di merito e sui periodi dei metronomi, qualunque sia il ramo a cui appartiene. Il vocabolario unico degli inviluppi permette di scrivere l'articolazione una volta sola e di riusarla ovunque. Il risultato è che i tre generatori, pur basati su meccanismi di sintesi diversi, si comportano come tre registri di un unico strumento e non come tre patch messe accanto.

I tre rami restano comunque riconoscibili per la famiglia di suoni che producono, e questo è un effetto diretto della loro struttura interna.

Rimangono alcuni limiti. Alcuni parametri del primo ramo non sono ancora esposti come control change e restano regolabili solo a mano. I feedback nella sottopatch `pd delay` al momento non sono automatizzati. Sono tutti punti risolvibili all'interno dell'impianto già costruito, senza rimetterne in discussione la logica.


# BIBLIOGRAFIA

::: {#refs-bib}
:::

