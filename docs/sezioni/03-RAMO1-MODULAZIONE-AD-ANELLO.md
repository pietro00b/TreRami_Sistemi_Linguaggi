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
