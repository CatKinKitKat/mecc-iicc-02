# IICC — Atividade 02

Ferramentas e Recursos de Cibersegurança.

## Compilação

XeLaTeX (UTF-8, sem `inputenc`/`fontenc`):

```sh
xelatex -interaction=nonstopmode -halt-on-error -jobname=Goncalo-Amaro-17440-IICC-2 main.tex
xelatex -interaction=nonstopmode -halt-on-error -jobname=Goncalo-Amaro-17440-IICC-2 main.tex
```

O PDF de entrega é `Goncalo-Amaro-17440-IICC-2.pdf` (5 páginas: capa, índice, corpo e duas figuras).

## Ficheiros

- `main.tex` — documento fonte
- `main.pdf` — PDF gerado
- `ipbeja_logo.png` — logótipo institucional na capa
- `acm_digital_library.png`, `ieee_xplore.png` — capturas das pesquisas
- `desc.txt` — enunciado da atividade

## Notas

Substituído o antigo fluxo Pandoc/Markdown (que produzia um PDF mal estruturado,
com índice e listas de figuras/tabelas vazias). O documento agora é LaTeX puro,
com capa e índice, e não excede o limite de 12 páginas.