# Astrophotography Concepts

Interactive slide decks that explain, step by step, what happens to an astronomical image from the sensor to the final result: calibration, colour reconstruction, drizzle and noise reduction.

Each deck is a single HTML file. Open it in a browser and present: no installation, no server and no internet connection needed.

> The slides are in **Italian**. They were prepared for an astrophotography workshop in Turin, Italy (October 2026).

## Contents

- [Presentations](#presentations)
- [How to open them](#how-to-open-them)
- [Controls](#controls)
- [Feedback](#feedback)
- [License](#license)

## Presentations

The suggested order follows the processing pipeline.

| # | File | Topic | Slides |
|---|------|-------|-------:|
| 1 | [`calibrazione.html`](calibrazione.html) | Calibration with bias, dark and flat frames | 16 |
| 2 | [`bayer.html`](bayer.html) | Bayer matrix and debayering | 16 |
| 3 | [`drizzle.html`](drizzle.html) | Drizzle integration | 8 |
| 4 | [`segnale-rumore-reti-neurali.html`](segnale-rumore-reti-neurali.html) | Signal, noise and neural-network denoising | 11 |

### 1. Calibrazione — Calibration

<img src="docs/images/calibrazione.png" alt="Cover of the calibration deck" width="720">

What a light frame really contains, and how to remove the instrument's footprint from it. The deck builds the bias, dark, flat and dark flat masters, then shows the core rule of calibration: subtract the additive terms, divide by the response, in the right order.

<details>
<summary>Slide outline</summary>

1. Dal light alla luce del cielo
2. Che cosa contiene un light?
3. Il bias misura il pedestal
4. Un master nasce da molte misure
5. Il master dark contiene pedestal e termico
6. Flat: la luce non arriva ovunque uguale
7. Dark flat: il buio alla posa del flat
8. Tre riferimenti pronti per la calibrazione
9. Prima calibra il flat, poi normalizzalo
10. Un master dark. Una sola sottrazione.
11. Calibrare il light: dividere per il flat
12. Gli stessi passaggi, su un'immagine
13. La formula del flusso principale
14. Due fasce: sensore e fotoni
15. L'ordine delle operazioni
16. Due operazioni. Un obiettivo.

</details>

### 2. Bayer e debayering — Bayer matrix and debayering

<img src="docs/images/bayer.png" alt="Cover of the Bayer and debayering deck" width="720">

How a colour sensor measures one colour per photosite, and how the RAW mosaic becomes three full channels by estimating the missing colours from the neighbours. It also covers why the Bayer pattern must match the RAW file, why calibration comes before debayering, and why colour also needs white balance.

<details>
<summary>Slide outline</summary>

1. Bayer e debayering
2. Un fotosito, una misura
3. La matrice di Bayer
4. Il RAW è un mosaico di numeri
5. I colori mancanti si stimano dai vicini
6. Ricostruiamo il verde
7. Ricostruiamo il blu
8. Lo stesso principio in ogni posizione
9. Il mosaico diventa tre canali
10. Le dimensioni restano le stesse
11. La ricostruzione su un'immagine
12. La stima nei dettagli fini
13. Il pattern deve corrispondere al RAW
14. Prima calibra. Poi ricostruisci.
15. Il colore richiede anche un bilanciamento
16. Una misura, tre canali

</details>

### 3. Drizzle

<img src="docs/images/drizzle.png" alt="Cover of the drizzle deck" width="720">

Drizzle pixel by pixel: each frame is projected onto a finer target grid, dithered frames add new samples, and on colour (CFA) data each colour fills its own grid. The closing point: the extra detail comes from the measurements, not from the algorithm.

<details>
<summary>Slide outline</summary>

1. Drizzle pixel per pixel
2. La matrice si proietta sul target
3. Le pose aggiungono campioni
4. Nel CFA, ogni colore ha il suo target
5. Le pose completano i tre canali
6. La griglia fine distingue più posizioni
7. Stesse pose, dettaglio diverso
8. Il dettaglio arriva dalle misure

</details>

### 4. Segnale, rumore e reti neurali — Signal, noise and neural networks

<img src="docs/images/segnale-rumore-reti-neurali.png" alt="Cover of the signal, noise and neural networks deck" width="720">

When denoising helps, when a detail can mislead, and how to check it. The deck starts from the same pixel measured many times, shows how noise turns into grain and other residual patterns, and how a faint filament can hide in it. It then compares a classical multiscale method with a small neural network, shows the network learning during training, and compares two denoisers on eight real single frames, with a blink against an independent stack of other frames.

The file is about 40 MB because all images, network weights and results are embedded in it.

<details>
<summary>Slide outline</summary>

1. Segnale, rumore e reti neurali
2. Lo stesso pixel, misure diverse
3. Le fluttuazioni diventano grana
4. Non resta soltanto grana
5. Un filamento dentro il rumore
6. Come riduciamo il rumore
7. Due modi di stimare il segnale
8. La rete impara da esempi
9. Guardiamo la rete imparare
10. La stessa zona, otto ricostruzioni
11. Più capacità. Più prudenza.

</details>

## How to open them

1. Download the HTML file you need, or clone the whole repository:

   ```sh
   git clone https://github.com/terrordrummer/astrophotography-concepts.git
   ```

   On GitHub, open the file and use **Download raw file**. GitHub shows HTML files as source code, so opening them on the website does not display the slides.

2. Open the file in a recent browser (Chrome, Edge, Firefox or Safari).

3. Press **F** for full screen and start presenting.

Everything is embedded in the file, so the decks also work offline, for example in a room without Wi-Fi.

## Controls

| Key | Action |
|-----|--------|
| <kbd>→</kbd> / <kbd>←</kbd> | Next / previous slide (also <kbd>Page Down</kbd> / <kbd>Page Up</kbd>) |
| <kbd>Space</kbd> | Play the next step of the current slide |
| <kbd>N</kbd> | Show or hide the speaker notes |
| <kbd>F</kbd> | Full screen |
| **Indice** (top bar) | Jump to any slide |

## Feedback

Found an error or have a suggestion? Please [open an issue](https://github.com/terrordrummer/astrophotography-concepts/issues).

## License

No license has been chosen yet, so default copyright applies. Please ask before reusing, modifying or redistributing the material.
