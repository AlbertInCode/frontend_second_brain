---
modul: [0485, 0612]
setmana: [9, 13]
ra: [0485.RA6, 0612.RA4]
tipus: concepte
---

# filter

`filter` agafa un array i et torna un array nou només amb els elements que compleixen una condició.

## Per a què serveix

Per triar un subconjunt d'una llista: els alumnes aprovats, els productes en estoc, els bars amb tapa.

## Com es veu

```javascript
let notes = [7, 8, 5, 3, 9];
let aprovats = notes.filter(nota => nota >= 5);

console.log(aprovats);   // [7, 8, 5, 9]

let alumnes = [
  { nom: "Marta", nota: 8 },
  { nom: "Pau", nota: 3 }
];
let bons = alumnes.filter(a => a.nota >= 5);
console.log(bons);       // [{ nom: "Marta", nota: 8 }]
```

La condició ha de tornar `true` o `false`. Si torna `true`, l'element es queda.

## L'error típic

Escriure `filter(a => { a.nota >= 5 })` amb claus. Amb claus, la funció no torna res i `filter` ho interpreta com a fals: el resultat és un array buit. Sense claus, el valor es torna sol.

## On surt

- [[S09]]: filtrar col·leccions.
- [[S13]]: filtrar dades desades al navegador.

## Comprova-ho

1. Escriu `[1, 2, 3, 4].filter(n => n % 2 === 0)`.
2. Hauries de veure: `[2, 4]`.
3. Ara escriu `[1, 2, 3].filter(n => { n > 1 })` i comprova que torna `[]`. Aquest és l'error de les claus.
