---
modul: [0485, 0612]
setmana: [9]
ra: [0485.RA6, 0612.RA4]
tipus: concepte
---

# Iterar

Iterar és passar per tots els elements d'una col·lecció, un darrere l'altre, i fer-hi una cosa.

## Per a què serveix

Perquè gairebé sempre que tens una llista vols fer el mateix amb cada element: mostrar-lo, sumar-lo, comprovar-lo.

## Com es veu

```javascript
let notes = [7, 8, 5];

for (let nota of notes) {
  console.log(nota);
}
// 7
// 8
// 5
```

`for...of` et dona el valor directament. `for (let i = 0; i < notes.length; i++)` et dona la posició. Per a la majoria de casos, `for...of` és més clar i no et pot fallar l'índex.

## L'error típic

Iterar amb `for...in`. Aquesta forma et dona les posicions com a text (`"0"`, `"1"`) i és per a objectes, no per a arrays.

## On surt

- [[S09]]: iteradors sobre col·leccions.

## Comprova-ho

1. Canvia `for (let nota of notes)` per `for (let i in notes)` i imprimeix `i` dins del bucle.
2. Hauries de veure: `"0"`, `"1"`, `"2"`. Són posicions, no valors, i són text.
3. Torna a `for...of` i comprova que ara veus els números.
