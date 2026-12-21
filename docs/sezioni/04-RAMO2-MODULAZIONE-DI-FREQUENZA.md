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
