---
modul: [0485, 0612]
setmana: [2, 4]
ra: [0485.RA1, 0612.RA2]
tipus: concepte
---

# Conversió de tipus

Convertir un valor d'un tipus a un altre. Pot ser implícita (el llenguatge la fa sol) o explícita (la demanes tu).

## Per a què serveix

Perquè les dades que arriben de fora sempre són text. Un formulari et dona `"25"`, no `25`. Si vols sumar, has de convertir.

## Com es veu

```javascript
let text = "25";

console.log(text + 1);        // "251"  implícita: enganxa
console.log(Number(text) + 1); // 26     explícita: suma
```

`Number()` és la conversió explícita. La implícita és la que fa el `+` quan veu un text, i és la que et causa errors.

## L'error típic

Confiar en la conversió implícita. Funciona quan no la mires i falla quan importa. Converteix sempre que el valor vingui de fora del codi: d'un formulari, d'un fitxer o d'una API.

## On surt

- [[S02]]: conversions en pseudocodi.
- [[S04]]: conversions en JavaScript.

## Comprova-ho

1. A la consola escriu `"25" + 1`.
2. Hauries de veure: `"251"`.
3. Ara escriu `Number("25") + 1` i comprova que dona `26`. Escriu també `Number("hola")` i mira què passa.
