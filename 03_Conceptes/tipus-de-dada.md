---
modul: [0485, 0612]
setmana: [2, 4]
ra: [0485.RA1, 0612.RA2]
tipus: concepte
---

# Tipus de dada

Un tipus de dada diu quina mena de valor tens: un número, un text, un booleà (cert o fals), una llista o un objecte. El tipus decideix quines operacions tenen sentit.

## Per a què serveix

Perquè `"3" + "4"` no és el mateix que `3 + 4`. Si no saps de quin tipus és un valor, no pots saber què farà el codi.

## Com es veu

```javascript
let edat = 25;            // número
let nom = "Albert";       // text (string)
let actiu = true;         // booleà
let notes = [7, 8, 5];    // array
```

A JavaScript no declares el tipus: el valor ja el porta. Això vol dir que el tipus pot canviar si tu el canvies, i que tu ets el responsable de saber-lo.

## L'error típic

Sumar un número amb un text i obtenir una cosa rara. A la consola, `1 + "2"` dona `"12"`, no `3`. El llenguatge ha decidit que vols enganxar textos, i no t'ha avisat.

## On surt

- [[S02]]: tipus en pseudocodi i conversions.
- [[S04]]: tipus en JavaScript.

## Comprova-ho

1. A la consola escriu `typeof 25`.
2. Hauries de veure: `"number"`. Ara escriu `typeof "25"` i comprova que et diu `"string"`.
3. Escriu `1 + "2"` i mira el resultat. Després escriu `1 + 2`. La diferència és el tipus.
