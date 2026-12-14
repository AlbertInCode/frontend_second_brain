---
modul: [0485, 0612]
setmana: [1, 2, 3, 4]
ra: [0485.RA1, 0612.RA2]
tipus: concepte
---

# Variable

Una variable és un nom que apunta a un valor que pot canviar mentre el programa s'executa.

## Per a què serveix

Per no repetir un valor i per poder-lo canviar en un sol lloc. Si el preu d'un producte surt a deu llocs del codi escrits a mà, el dia que canviï el preu tens deu errors esperant.

## Com es veu

```javascript
let alumnes = 24;
alumnes = alumnes + 1;
console.log(alumnes); // 25
```

`alumnes` és el nom. `24` és el valor. La segona línia canvia el valor i el nom continua sent el mateix.

## L'error típic

Pensar que la variable és la caixa i el valor és el contingut, i després oblidar que la caixa té un nom exacte. `Alumnes` i `alumnes` són dues variables diferents. El llenguatge distingeix majúscules i minúscules, sempre.

## On surt

- [[S01]]: idea de variable en pseudocodi.
- [[S02]]: variables en els primers algorismes.
- [[S03]]: variables en Python.
- [[S04]]: variables en JavaScript.

## Comprova-ho

1. Obre la consola del navegador ([[consola-navegador]]).
2. Escriu `let preu = 10;` i després `preu`.
3. Hauries de veure: `10`. Ara escriu `Preu` i comprova que et diu que no està definit. Són dos noms diferents.
