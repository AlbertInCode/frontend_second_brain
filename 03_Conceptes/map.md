---
modul: [0485, 0612]
setmana: [9]
ra: [0485.RA6, 0612.RA4]
tipus: concepte
---

# map

`map` agafa un array i et torna un array nou del mateix tamany, amb cada element transformat.

## Per a què serveix

Per canviar tots els elements d'una llista sense tocar l'original. És la manera correcta de transformar dades.

## Com es veu

```javascript
let preus = [10, 20, 30];
let ambIva = preus.map(preu => preu * 1.21);

console.log(ambIva);   // [12.1, 24.2, 36.3]
console.log(preus);    // [10, 20, 30]  l'original no canvia
```

La funció que passes a `map` es fa servir per a cada element. El resultat sempre té la mateixa quantitat d'elements que l'entrada.

## L'error típic

Fer servir `map` per filtrar o per sumar. `map` no treu elements ni torna un sol valor. Si el que vols és treure'n, és [[filter]]; si vols sumar-los, és [[reduce]].

## On surt

- [[S09]]: mètodes agregats sobre arrays.

## Comprova-ho

1. Escriu `[1, 2, 3].map(n => n * 2)`.
2. Hauries de veure: `[2, 4, 6]`.
3. Ara escriu `[1, 2, 3].map(n => n > 1)` i comprova que torna `[false, true, true]`: transforma, no filtra.
