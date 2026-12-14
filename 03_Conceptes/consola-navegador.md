---
modul: [0612]
setmana: [4, 5]
ra: [0612.RA2]
tipus: concepte
---

# Consola del navegador

La consola és la finestra on el navegador t'ensenya els missatges del codi i els errors. És la teva eina de treball principal.

## Per a què serveix

Perquè sense consola escrius a cegues. Amb consola veus els valors reals, els errors amb la línia exacta i pots provar expressions a l'instant.

## Com es veu

S'obre amb F12, o amb el botó dret i «Inspecciona», i després la pestanya «Consola».

```javascript
let preu = 20;
console.log("El preu és", preu);

let total = preu * 2;
console.log(total);
```

`console.log` no és per a l'usuari: és per a tu. Quan el projecte estigui acabat, es pot quedar o treure's.

## L'error típic

Mirar només la pàgina quan alguna cosa no funciona. Si el codi té un error, la pàgina sovint es veu igual i la consola és l'únic lloc on hi ha la informació.

## On surt

- [[S04]]: primera consola i primers errors.
- [[S05]]: comprovar decisions i bucles.

## Comprova-ho

1. Obre la consola i escriu `2 + 2`.
2. Hauries de veure: `4`. La consola accepta codi directe, sense fitxer.
3. Escriu `document.title` i comprova que et diu el títol de la pàgina que tens oberta.
