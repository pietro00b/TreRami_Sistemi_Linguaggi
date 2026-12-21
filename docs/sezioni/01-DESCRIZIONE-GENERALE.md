# 1. Descrizione generale

Il sistema nasce dall'esigenza di tenere separate due cose che in una patch unica tendono a confondersi. Come suona uno strumento e cosa fa nel tempo. Il suono è prodotto da una patch in Pure Data; la sua evoluzione è scritta su una timeline in Reaper, che manda alla patch soltanto messaggi di controllo.

Pure Data contiene tre generatori, chiamati nel seguito rami. Ciascuno è costruito su un meccanismo di sintesi diverso e produce una famiglia di suoni riconoscibile. Il primo per modulazione ad anello, il secondo per modulazione di frequenza, il terzo per filtraggio risonante di rumore bianco. I tre lavorano in parallelo e non si scambiano segnale. Si incontrano solo all'uscita in un mixer a tre canali costruito sempre su Pure Data.

Reaper ospita quattro tracce MIDI, una per ramo più una di riserva per i controlli generali. Ogni traccia scrive automazioni di control change e qualche nota. Il flusso viene trasmesso a Pure Data attraverso un bus MIDI virtuale. Premendo play, la timeline percorre le proprie curve e la patch suona di conseguenza. Il brano è quindi su supporto fisso nella sua scrittura, ma resta prodotto in tempo reale. È possibile intervenire su alcuni controlli durante l'esecuzione senza doverli scrivere come automazioni.

![La patch principale in Pure Data](docs/images/patch-principale.png){width=100%}

![Le tracce MIDI in Reaper](docs/images/reaper.png){width=100%}
