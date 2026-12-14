---
modul: [0485]
setmana: [2, 5]
ra: [0485.RA1, 0485.RA3]
tipus: concepte
---

# Expressions lògiques

Una expressió lògica combina condicions amb `&&` (i), `||` (o) i `!` (no), i dona `true` o `false`.

## Per a què serveix

Perquè les regles reals gairebé mai són una sola condició. «Entra al local» vol dir: més de 18 anys i amb entrada vàlida.

## Com es veu

```javascript
let edat = 20;
let teEntrada = true;

let potEntrar = edat >= 18 && teEntrada;
console.log(potEntrar);   // true

let esNen = edat < 18 || !teEntrada;
console.log(esNen);       // false
```

`&&` demana que les dues bandes siguin certes. `||` en demana una. `!` inverteix.

## L'error típic

Escriure `edat >= 18 && <= 65`, que no és codi vàlid. Cada banda d'un `&&` ha de ser una comparació completa: `edat >= 18 && edat <= 65`.

## On surt

- [[S02]]: expressions lògiques en pseudocodi.
- [[S05]]: dins de condicions en JavaScript.

## Comprova-ho

1. A la consola escriu `true || false`.
2. Hauries de veure: `true`. Ara escriu `true && false` i comprova que dona `false`.
3. Prova `5 > 3 && 2 > 4`. Pensa el resultat abans de prémer Enter.
