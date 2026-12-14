---
modul: [0485, 0612]
setmana: [9]
ra: [0485.RA6, 0612.RA4]
tipus: concepte
---

# Array

Un array és una llista ordenada de valors, amb posicions numerades que comencen a zero.

## Per a què serveix

Perquè una col·lecció de coses iguals no es guarda en deu variables. Es guarda en una llista i es recorre.

## Com es veu

```javascript
let notes = [7, 8, 5, 9];

console.log(notes[0]);        // 7  (primera posició)
console.log(notes[3]);        // 9  (última)
console.log(notes.length);    // 4  (quantitat)

notes.push(6);                // afegeix al final
console.log(notes.length);    // 5
```

La posició s'anomena índex. L'últim element sempre és `length - 1`.

## L'error típic

Demanar l'última posició amb `notes[notes.length]`. Això no existeix i dona `undefined`. Ha de ser `notes[notes.length - 1]`.

## On surt

- [[S09]]: arrays, iteradors i mètodes agregats.

## Comprova-ho

1. A la consola, escriu `let n = [3, 6, 9];` i després `n[2]`.
2. Hauries de veure: `9`.
3. Escriu `n[3]` i comprova que dona `undefined`. L'array té tres posicions, no quatre.
