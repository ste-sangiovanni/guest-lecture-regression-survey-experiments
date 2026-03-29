# Guest Lecture Slides

Materiale per una guest lecture introduttiva su:

- regressione lineare OLS
- survey experiments

## Struttura

- `lecture_slides/`: file sorgente LaTeX e immagini
- `lecture_pdf/`: PDF finali pronti da condividere
- `lecture_build/`: file temporanei di compilazione, ignorati da Git

## Contenuto

- `lecture_slides/OLS.tex`
- `lecture_slides/Experiments.tex`
- `lecture_pdf/OLS.pdf`
- `lecture_pdf/Experiments.pdf`

## Compilazione

Se apri `guest_lecture` come cartella di lavoro in VSCode con LaTeX Workshop, la compilazione e' configurata per:

- mettere i file temporanei in `lecture_build/`
- mettere i PDF finali in `lecture_pdf/`

In alternativa, da terminale:

```bash
cd lecture_slides
latexmk -cd -pdf -interaction=nonstopmode -halt-on-error -file-line-error -auxdir=../lecture_build -outdir=../lecture_pdf OLS.tex
latexmk -cd -pdf -interaction=nonstopmode -halt-on-error -file-line-error -auxdir=../lecture_build -outdir=../lecture_pdf Experiments.tex
```
