---
modul: [0485]
setmana: [9]
ra: [0485.RA6]
tipus: concepte
---

# reduce

`reduce` recorre un array i el converteix en un sol valor: una suma, un total, un objecte.

## Per a què serveix

Perquè sumar una llista a mà és una font d'errors. `reduce` porta l'acumulador per tu.

## Com es veu

```javascript
let preus = [10, 20, 30];

let total = preus.reduce((suma, preu) => suma + preu, 0);
console.log(total);   // 60
```

El primer paràmetre (`suma`) és l'acumulador: comença a `0` i creix. El segon (`preu`) és l'element actual. El `0` del final és el valor inicial.

## L'error típic

Oblidar el valor inicial. Sense el `0`, el primer element fa d'acumulador i el resultat pot ser correcte per casualitat, però falla amb arrays de text o buits.

## On surt

- [[S09]]: operacions agregades.

## Comprova-ho

1. Escriu `[1, 2, 3].reduce((a, b) => a + b)`.
2. Hauries de veure: `6`.
3. Ara escriu `[].reduce((a, b) => a + b)` i comprova que dona error. Amb `, 0` al final, dona `0` sense error.
