# 2. Il controllo: Reaper e Pure Data

I due programmi comunicano attraverso il protocollo MIDI, che mette a disposizione due campi per indirizzare un messaggio: il canale (da 1 a 16) e il numero di control change (da 0 a 127). Il sistema usa i due campi per due scopi distinti: il canale identifica il ramo di destinazione, il numero di control change identifica la funzione.

Il canale 1 è assegnato al ring, il 2 al modfreq, il 3 al noise. Gli stessi numeri di control change hanno lo stesso significato su tutti e tre: i numeri da 20 a 22 governano le frequenze del generatore, il 23 e il 24 la densità degli eventi.

Il canale non è scritto dentro i dati MIDI ma forzato in uscita dalla traccia, nelle impostazioni di routing di Reaper. Ne segue che un item copiato da una traccia all'altra viene re-indirizzato automaticamente, e la stessa figura scritta per un ramo si può provare su un altro senza modificarla.

In Pure Data una sottopatch dedicata, "pd citlin", raccoglie i messaggi in arrivo e li smista. Contiene tredici coppie di oggetti della forma `[ctlin 20 1]` → `[send ct20.1]`, dove `ctlin` filtra simultaneamente il numero di control change e il canale, e `send` ribattezza il valore con un nome parlante. Dentro i rami il corrispondente `[r ct20.1]` riceve quel valore.

## Controller e note

Il sistema distingue due tipi di messaggio secondo quello che portano. Un control change porta uno stato continuo. È definito in ogni istante. Una nota porta un evento discreto. Esiste in un istante solo.

Nel sistema la distinzione separa la densità degli eventi e la loro frequenza, che è uno stato affidato al control change, dalla forma dell'inviluppo che li modella, che è un evento affidato a una nota. Le note impiegate sono quattro — 36, 38, 40 e 42 (C2-D2-E2-F#2) — identiche su tutti e tre i canali.
