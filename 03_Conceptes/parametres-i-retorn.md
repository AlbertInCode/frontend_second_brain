---
modul: [0485, 0612]
setmana: [3, 5]
ra: [0485.RA3, 0612.RA4]
tipus: concepte
---

# Paràmetres i valor de retorn

Els paràmetres són els valors que entren a una funció. El valor de retorn és el que la funció dona cap enfora amb `return`.

## Per a què serveix

Perquè una funció sense paràmetres fa sempre el mateix i una funció sense `return` no et pot donar cap resultat. Els dos costats són el que fa la funció reutilitzable.

## Com es veu

```javascript
function preuAmbIva(preu, iva) {   // dos paràmetres: entren
  return preu * (1 + iva);          // return: surt
}

let total = preuAmbIva(100, 0.21);
console.log(total);                 // 121
```

`preu` i `iva` són noms que només existeixen dins de la funció. Fora, no hi són.

## L'error típic

Fer `console.log` dins de la funció en lloc de `return`. Funciona per mirar, però no et deixa fer res més amb el resultat: no el pots sumar ni desar.

## On surt

- [[S03]]: funcions amb paràmetres en Python.
- [[S05]]: funcions amb `return` en JavaScript.

## Comprova-ho

1. Canvia el `return` per `console.log` dins de la funció.
2. Escriu `let total = preuAmbIva(100, 0.21);` i després `total`.
3. Hauries de veure: `undefined`. La funció ha imprès el número, però no l'ha tornat.
