---
modul: [0615]
setmana: [2, 13]
ra: [0615.RA1, 0615.RA5]
tipus: concepte
---

# Color i contrast

El color no és decoració: és informació i és llegibilitat. El contrast és la diferència de lluminositat entre el text i el fons. Aquesta nota tracta el contrast i la llegibilitat; per triar la paleta i repartir-la, mira [[teoria-del-color]] i [[regla-60-30-10]].

## Per a què serveix

Perquè un text amb poc contrast no es pot llegir, i això no és una opinió: és un mínim mesurable. Molta gent treballa amb pantalles brillants o té poca visió.

## Com es veu

Un color es pot escriure de tres maneres:

```css
color: red;               /* nom */
color: #b00020;           /* hexadecimal: el més habitual */
color: rgb(176, 0, 32);   /* canals */
```

Per triar una paleta:

1. Un color principal, el de les accions.
2. Un color de text, gairebé negre però no negre (`#1a1a1a`).
3. Un fons clar.
4. Un color d'avís per als errors.

Quatre, no quinze.

## El mínim de contrast

Text normal: ràtio 4.5:1. Text gran (24 px o 19 px en negreta): 3:1. Es comprova amb qualsevol verificador de contrast.

## L'error típic

Text gris clar sobre blanc. Sembla elegant i és il·legible. També: fer servir només el color per indicar un error. Qui no distingeix el vermell no ho veurà: afegeix-hi text o una icona.

## On surt

- [[S02]]: paletes i color de text.
- [[S13]]: contrast dins de les pautes d'accessibilitat.

## Comprova-ho

1. Obre una pàgina teva i agafa el color del text i el del fons.
2. Posa'ls en un verificador de contrast.
3. Hauries de veure: un número igual o més gran que 4.5. Si és més petit, canvia el color del text.
