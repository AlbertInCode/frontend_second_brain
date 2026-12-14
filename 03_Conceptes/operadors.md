---
modul: [0485, 0612]
setmana: [2, 4]
ra: [0485.RA1, 0612.RA2]
tipus: concepte
---

# Operadors

Un operador és el símbol que fa una operació entre dos valors: sumar, comparar, concatenar, comprovar si dos valors són iguals.

## Per a què serveix

Perquè gairebé tot el codi que escriuràs és una operació entre dues coses.

## Com es veu

```javascript
let preu = 20;
let unitats = 3;
let total = preu * unitats;   // aritmètic: 60

let iguals = preu === 20;     // comparació: true
let text = "Hola " + "món";   // concatenació: "Hola món"
```

Tres famílies diferents. Les aritmètiques donen números. Les de comparació donen `true` o `false`. Les de text enganxen.

## L'error típic

Confondre `=` amb `===`. `=` assigna (`preu = 20`). `===` compara (`preu === 20`). Si escrius `=` dins d'una condició, gairebé sempre és un error.

## On surt

- [[S02]]: operadors en pseudocodi.
- [[S04]]: operadors en JavaScript.
- [[S05]]: operadors dins de condicions i bucles.

## Comprova-ho

1. A la consola escriu `5 % 2`.
2. Hauries de veure: `1`. El `%` no és percentatge: és el residu de la divisió.
3. Escriu `10 === 10` i després `10 = 10`. El segon dona error. Ja saps per què.
