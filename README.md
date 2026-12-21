# Tre rami

**Uno strumento di sintesi in Pure Data governato da una partitura MIDI scritta in Reaper**

Pietro Barale — Conservatorio statale di musica dell'Aquila "A. Casella"
Corsi Accademici di Musica Elettronica COME05
Sistemi e linguaggi di programmazione per l'audio e le applicazioni musicali

## Il PDF

Ultima versione compilata: <https://pietro00b.github.io/TreRami_Sistemi_Linguaggi/latest.pdf>

Versione consegnata all'esame del 27/10/2026:
[`output/Pietro_Barale_SistemiLinguaggi_tesina.pdf`](output/Pietro_Barale_SistemiLinguaggi_tesina.pdf)

Slide della presentazione: [`slides/TreRami_slide.pdf`](slides/TreRami_slide.pdf)

## Contenuto

Il lavoro tiene separati lo strumento e la partitura. Pure Data contiene il
meccanismo che produce il suono, Reaper soltanto la sua evoluzione nel tempo; il
confine fra i due passa per un bus MIDI. I generatori sono tre — modulazione ad
anello in retroazione, modulazione di frequenza in retroazione, rumore bianco
filtrato da un banco di risonatori — e condividono lo stesso impianto di
controllo, le stesse scale esponenziali e lo stesso vocabolario di inviluppi.
La tesina descrive il funzionamento interno di ciascun ramo, il protocollo di
comunicazione fra i due programmi e lo stadio di uscita.

## L'indirizzamento MIDI

Il canale identifica il ramo di destinazione, il numero di control change la
funzione.

| | canale | CC 20 | CC 21 | CC 22 | CC 23 / 24 |
|---|---|---|---|---|---|
| ring | 1 | FREQ voce sx | FREQ voce dx | RES | densità eventi |
| modfreq | 2 | OSC1 | MOD1 | OSC2 | densità eventi |
| noise | 3 | FREQ istanza 1 | Q (comune) | FREQ istanza 2 | densità eventi |

Le note MIDI impiegate sono quattro — 36, 38, 40 e 42 — identiche su tutti e tre
i canali: selezionano l'inviluppo con cui viene modellato ogni evento.

## Struttura del repository

```
TreRami_Sistemi_Linguaggi/
├── docs/
│   ├── sezioni/       # i capitoli in Markdown, concatenati in ordine alfabetico
│   ├── images/        # le figure richiamate dalle sezioni
│   └── bibliografia.bib
├── pure_data/         # la patch e le due astrazioni del ramo noise
├── reaper/            # il progetto con le tracce MIDI (nessun audio: solo automazioni)
├── slides/            # le slide della presentazione d'esame
├── output/            # il PDF consegnato all'esame
├── styles/            # template LaTeX, defaults.yml di pandoc, filtro multibib.lua
├── metadata.yaml      # titolo, autore, dati d'esame, impostazioni del documento
└── documento.md       # generato dalla CI, non modificarlo a mano
```

- `docs/sezioni/` — `RIASSUNTO.md` finisce nell'abstract, gli altri file nel
  corpo del testo, in ordine alfabetico di nome.
- `docs/*.bib` — bibliografie. Le prime 3 lettere del nome del file danno l'id
  della sezione (`bibliografia.bib` → `#refs-bib`).
- Questo README è scritto a mano: la CI non lo tocca.

Ad ogni push su `main`, GitHub Actions assembla `documento.md`, compila il PDF
con pandoc + XeLaTeX e lo pubblica su GitHub Pages.

## Compilare in locale

```bash
python3 .github/scripts/build-tesina.py
pandoc --defaults styles/defaults.local.yml documento.md -o tesina.pdf
```

Servono `pandoc`, `xelatex` e `pyyaml`. `defaults.local.yml` omette
`pandoc-crossref`; per usarlo, compila con `styles/defaults.yml`.

## Eseguire il brano

Servono [Pure Data](https://puredata.info/) (vanilla), Reaper e un bus MIDI
virtuale fra i due (su macOS il driver IAC di Audio MIDI Setup).

1. Aprire `pure_data/Sistemi_Linguaggi.pd` e attivare il DSP. Le astrazioni
   `noise1.pd` e `noise2.pd` devono restare nella stessa cartella della patch.
2. Aprire `reaper/Sistemi_linguaggi.RPP` e indirizzare l'uscita MIDI delle
   tracce al bus virtuale, con il canale forzato: 1 per `ring_mod`, 2 per
   `mod_freq`, 3 per `noise`.
3. Premere play: la timeline percorre le automazioni e la patch suona di
   conseguenza.

## Licenza

Questo lavoro è distribuito con licenza [Creative Commons Attribuzione - Non Commerciale - Non Opere Derivate 4.0 Internazionale (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.it). Vedi il file [LICENSE](./LICENSE) per i dettagli.
