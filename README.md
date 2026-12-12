# Cupola per telescopio, da stampare in 3D

**Una mini cupola a tre gusci che si aprono come petali, pensata per proteggere uno smart telescope compatto
lasciato all'aperto.** Progetto di design e stampa 3D di **Matteo** ([@Matteo-IDLab](https://github.com/Matteo-IDLab)),
studente di 18 anni, per [ID Lab](https://id-lab.tech/), il laboratorio di famiglia.

👉 **Pagina del progetto, con render e video: https://dinobaldi.github.io/cupola-telescopio/**

![La cupola chiusa sulla roccia, sotto il cielo stellato](img/render-2.jpg)

## Stampata davvero

Non è solo un render: il primo prototipo è stato stampato e provato sul telescopio a novembre 2025.

| | | | |
|---|---|---|---|
| ![Foto: la cupola chiusa sul treppiede](img/foto-cupola-chiusa.jpg) | ![Foto: i gusci che si aprono davanti al telescopio](img/foto-cupola-aperta.jpg) | ![Foto: la cupola vista di lato](img/foto-gusci-di-lato.jpg) | ![Foto: la base mentre si stampa](img/foto-base-in-stampa.jpg) |
| chiusa, sul treppiede | si apre | di lato | la base in stampa |

I file di questo repository sono la versione successiva, rifinita in Onshape fino a febbraio 2026.

## Com'è fatta

| | |
|---|---|
| ![Cupola chiusa](img/vista-chiusa.jpg) | ![Cupola aperta, vista da dietro, con l'ingombro del telescopio](img/vista-aperta-retro.jpg) |
| **Chiusa**: i tre gusci coprono il telescopio. | **Aperta**: i gusci ruotano e si impilano uno dentro l'altro, il cielo è libero. |

- **Base «abbracciatore»**: avvolge il telescopio e porta le due torrette delle cerniere.
- **Tre gusci concentrici** (interno, medio, esterno): ruotano attorno allo stesso asse, quello che passa per le torrette.
  Aprendosi scorrono uno dentro l'altro, chiudendosi si distendono e formano la cupola.
- **Modello parametrico** in Onshape: spessore delle pareti, dente di battuta, gioco tra i gusci e gli altri valori
  sono variabili (`#Spessore = 5 mm`, `#Dente = 3,5 mm`, `#Offset = 0,5 mm`…), così si adatta facilmente.
- Il modello prevede anche lo spazio per un **servomotore** e per un **power bank**, per l'apertura motorizzata.

Il progetto è nato come scena in **Blender**, con i render e uno spot video montato in **DaVinci Resolve** (novembre 2025).
Nello stesso mese è stato stampato il primo prototipo; il modello meccanico in **Onshape** è stato poi rifinito fino a
febbraio 2026, quando sono stati preparati i pezzi finali.

![Esploso: base, torrette e i tre gusci](img/esploso.jpg)

## File da scaricare

Per scaricare tutto: pulsante verde **Code → Download ZIP**, oppure i singoli file qui sotto.

### STL, pronti per lo slicer

| File | Pezzo | Ingombro (mm) | Note |
|---|---|---|---|
| [`stl/base-abbracciatore.stl`](stl/base-abbracciatore.stl) | base che abbraccia il telescopio | 282 × 164 × 224 | file di stampa di Matteo |
| [`stl/guscio-esterno.stl`](stl/guscio-esterno.stl) | guscio esterno | 250 × 174 × 154 | file di stampa di Matteo |
| [`stl/guscio-medio.stl`](stl/guscio-medio.stl) | guscio medio | 239 × 166 × 151 | estratto dal modello STEP |
| [`stl/guscio-interno.stl`](stl/guscio-interno.stl) | guscio interno | 222 × 155 × 144 | estratto dal modello STEP |
| [`stl/torretta-cerniera-1.stl`](stl/torretta-cerniera-1.stl), [`-2`](stl/torretta-cerniera-2.stl) | le due torrette delle cerniere | 48 × 33 × 95 | estratte dal modello STEP |

I pezzi «estratti dal modello» sono nella posizione che hanno nell'assieme: in slicer vanno girati e appoggiati sul piano.

### STEP, per modificare il progetto

| File | Contenuto |
|---|---|
| [`step/cupola-telescopio-parti.step`](step/cupola-telescopio-parti.step) | tutte le 11 parti del part studio |
| [`step/cupola-telescopio-assieme.step`](step/cupola-telescopio-assieme.step) | l'assieme dei tre gusci sulla base |

Si aprono con FreeCAD, Fusion, Onshape, SolidWorks, Inventor e gli altri CAD. Alcune parti (`s50`, `Servo`, `Powerbank`)
sono solo **ingombri di riferimento** del telescopio e dei componenti, non pezzi da stampare.

## Stampa: indicazioni di partenza

I parametri del prototipo non sono riportati qui: questi valori sono un punto di partenza, non una ricetta collaudata.

- **Volume di stampa**: il prototipo è stato stampato su un piano da 256 × 256 mm. I gusci finali ci stanno; la base
  finale misura 282 mm: controlla nello slicer se entra, altrimenti dividila nel CAD.
- **Materiale**: PLA va bene per una prova al chiuso; per stare fuori meglio **PETG** o **ASA**, che reggono sole e calore.
- **Parametri**: strato 0,2 mm, 3–4 perimetri, riempimento 15–20 %, supporti dove servono (sporgenze delle cerniere e delle finestre).
- **Orientamento**: la base e il guscio esterno sono già orientati come li ha preparati Matteo; per il guscio medio
  e quello interno usa lo stesso orientamento del guscio esterno.
- **Gioco tra i gusci**: il modello prevede 0,5 mm (`#Offset`). Se la tua stampante è meno precisa, aumentalo nel file STEP o in Onshape.
- **Perni delle cerniere**: i gusci ruotano su due perni nelle torrette; scegli vite e dado in base al foro, misurandolo sul modello.

## Galleria

| | |
|---|---|
| ![Render](img/render-1.jpg) | ![Render](img/render-3.jpg) |
| ![Render](img/render-4.jpg) | ![Render](img/render-6.jpg) |
| ![Onshape, part studio](img/onshape-part-studio.jpg) | ![Onshape, i tre gusci](img/onshape-gusci.jpg) |

Video: [`video/cupola-telescopio.mp4`](video/cupola-telescopio.mp4) (spot in Blender, 1 minuto, senza audio) e
[`video/apertura-gusci.mp4`](video/apertura-gusci.mp4) (animazione dell'apertura generata dai file STL).

## Licenza e crediti

Progetto di **Matteo** ([@Matteo-IDLab](https://github.com/Matteo-IDLab)) · [ID Lab](https://id-lab.tech/).

Tutti i file sono rilasciati con licenza **[Creative Commons Attribuzione 4.0 (CC BY 4.0)](LICENSE)**: puoi stamparli,
modificarli, ridistribuirli e usarli anche per scopi commerciali, citando l'autore così:

> Cupola per telescopio di Matteo (ID Lab), CC BY 4.0 — https://github.com/dinobaldi/cupola-telescopio

I render con la scritta *render for illustration purpose only* sono immagini di presentazione, non fotografie.
Le viste «chiusa», «aperta» ed «esploso» e l'animazione dell'apertura sono generate in Blender dai file STL di questo repository.
I nomi di prodotti citati appartengono ai rispettivi proprietari.
