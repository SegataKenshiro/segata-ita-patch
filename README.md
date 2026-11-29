# Segata Sanshiro Shinken Yugi — Traduzione italiana

Patch di traduzione in italiano di **Segata Sanshiro Shinken Yugi** (Sega Saturn, 1998), il gioco
di Segata Sanshiro, il maestro di judo degli spot giapponesi del Sega Saturn, uscito solo in Giappone.

Segata punisce chi non gioca con la dovuta serietà, e il gioco ti mette alla prova con dieci
minigiochi di allenamento: lo squalo, la cascata, la cava minata, il lago ghiacciato, le tegole e
altri. Contiene anche tutti gli spot televisivi di Segata, il videoclip della sua canzone e il finale.

**Versione 1.0 — 29 novembre 2026.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Titolo](immagini/1-titolo.png) | ![Menu](immagini/2-menu.png) | ![Storia](immagini/3-storia.png) |
| ![Filmato](immagini/5-filmato.png) | ![Videoclip](immagini/6-videoclip.png) | ![Finale](immagini/7-finale.png) |

![Scritte dei minigiochi, originale e italiano](immagini/4-scritte.png)

## Cosa serve

Il disco giapponese in formato bin/cue a tre tracce, con questi nomi:

```
Segata Sanshirou - Shinken Yuugi (Japan).cue
Segata Sanshirou - Shinken Yuugi (Japan) (Track 1).bin
Segata Sanshirou - Shinken Yuugi (Japan) (Track 2).bin
Segata Sanshirou - Shinken Yuugi (Japan) (Track 3).bin
```

La patch si applica solo alla traccia 1:

| | |
|---|---|
| Dimensione | 311.785.824 byte |
| CRC32 | `08EF7F55` |
| MD5 | `3DA904C5FEF3A39DDBFE74856F5BC5DC` |
| SHA-1 | `E714C363930DB1C33225AA044735E65D3A80999B` |

Le tracce 2 e 3 restano come sono:

| | CRC32 | MD5 |
|---|---|---|
| Track 2 (18.811.296 byte) | `4371589E` | `7D00DD7853D2E8A65DD2F9E2F360300F` |
| Track 3 (3.880.800 byte) | `C79754AD` | `FEBDD82F4BBDBCAD4ED9CB7DCDB450E1` |

Il disco non è incluso e non lo sarà mai.

## Come applicare

1. Applica il file `.xdelta` alla traccia 1 con un programma per patch xdelta
   ([Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Delta Patcher, oppure da riga di
   comando `xdelta3 -d -s "...(Track 1).bin" patch.xdelta "...(Italiano) (Track 1).bin"`).
2. Il risultato è la nuova traccia 1:

| | |
|---|---|
| Dimensione | 311.785.824 byte |
| CRC32 | `68DFC629` |
| MD5 | `1A02D387E94645D07131A71B133A39E3` |
| SHA-1 | `6FE294A77FC8BED3F04F7D6DA8E24EEE748ADDAF` |

3. Rinomina le tracce 2 e 3 sostituendo `(Japan)` con `(Italiano)`, oppure usa il file `.cue`
   italiano che trovi nello zip della release, che le chiama già così.

Provata con l'emulatore Mednafen. Su console vera serve un lettore che accetti dischi masterizzati o
un emulatore di unità ottica: non è ancora stata provata su hardware originale, segnalazioni benvenute
nelle [Issues](../../issues).

## Cosa è tradotto

- Le storie dei dieci minigiochi (49 schermate), ridisegnate con un carattere a pennello.
- Tutte le scritte dei minigiochi: titoli col fuoco come l'originale, fumetti, comandi, risultati.
- Il menu principale, i titoli dei capitoli video, le frasi di Segata, le schermate dei comandi,
  i record, «Caricamento!!».
- I messaggi del salvataggio.
- **Sottotitoli** su tutti i filmati: gli spot, l'annuncio del gioco, il videoclip della canzone e il
  finale. I video restano intatti, i sottotitoli sono disegnati dal gioco sopra le immagini.
- Il testo della canzone di Segata Sanshiro, in italiano, nel videoclip, nella sigla e nel finale.
- Sotto il titolo: «Segata Sanshiro Shinken Yugi» e i crediti della traduzione.

## Scelte di traduzione

- Lo slogan セガサターン、シロ! è reso sempre con **«Devi giocare con il Sega Saturn!»**.
- Stile e colori delle scritte seguono l'originale: le fiamme dei titoli rossi, l'inclinazione
  dei caratteri, i colori riga per riga.

## Cosa resta in giapponese

- Il rotolo del titolo e il logo di fine, lasciati apposta così.
- Le voci: il gioco è sottotitolato, non doppiato.

## Il testo

La cartella [`testo`](testo) contiene il testo italiano:

- `squalo.txt`, `cascata.txt`, … — le storie dei minigiochi, con il giapponese originale in testa.
- `salvataggio.txt` — i messaggi del salvataggio.
- `sottotitoli.json` — i sottotitoli di tutti i filmati, con i tempi in secondi.

## Note tecniche

- I filmati sono in un formato video (Duck TrueMotion) che non si può ricodificare senza rovinarli,
  quindi restano intatti: un piccolo programma aggiunto al gioco, caricato da un file inutilizzato
  dell'archivio, disegna i sottotitoli a tempo sopra il video.
- Le scritte disegnate sono ricomposte negli stessi file e compresse con lo stesso metodo del gioco.
- Provata in emulazione (Mednafen).

## Crediti

(C)2026 Ita Translation: Segata Kenshiro

Opera amatoriale gratuita, non affiliata a Sega, Ecole Software né ai titolari dei diritti di
Segata Sanshiro.
