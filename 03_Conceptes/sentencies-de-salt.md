---
modul: [0485]
setmana: [3, 5]
ra: [0485.RA3]
tipus: concepte
---

# Sentències de salt

Són les ordres que trenquen el flux normal d'un bucle: `break` surt del bucle, `continue` salta a la volta següent, `return` surt d'una funció.

## Per a què serveix

Perquè de vegades ja has trobat el que buscaves i no cal seguir mirant.

## Com es veu

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 4) {
    break;          // s'atura aquí: no arriba ni a 5
  }
  if (i % 2 === 0) {
    continue;       // salta els parells, però segueix
  }
  console.log(i);   // 1, 3
}
```

`break` mata el bucle. `continue` només salta una volta.

## L'error típic

Fer servir `break` per amagar un problema de disseny del bucle. Si necessites sortir, normalment la condició del bucle està mal escrita.

## On surt

- [[S03]]: `break` i `continue` en Python.
- [[S05]]: dins de bucles en JavaScript.

## Comprova-ho

1. Treu el `break` del codi de dalt i torna a executar.
2. Hauries de veure: `1, 3, 5, 7, 9`. Sense `break`, el bucle arriba al final.
3. Torna a posar-lo i comprova que s'atura a `3`.
