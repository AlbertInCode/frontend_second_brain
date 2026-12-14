---
modul: [0485, 0612]
setmana: [3, 5]
ra: [0485.RA3, 0612.RA2]
tipus: concepte
---

# Errors i depuració

Un error no és un càstig: és informació. Depurar és llegir l'error, trobar el lloc i comprovar la teva hipòtesi.

## Per a què serveix

Perquè passaràs més temps depurant que escrivint. La diferència entre algú que avança i algú que s'encalla no és la facilitat per escriure codi: és el mètode per llegir errors.

## Com es veu

```text
Uncaught TypeError: Cannot read properties of undefined (reading 'nom')
    at mostraAlumne (app.js:12:20)
```

Es llegeix de dalt a baix. La primera línia diu **què** ha fallat. L'última diu **on**: fitxer, línia i columna.

## L'error típic

Canviar codi a l'atzar quan alguna cosa falla. Es canvia una línia, es recarrega, es canvia una altra. El mètode correcte és: llegeix el missatge, mira la línia que et diu, forma una hipòtesi i comprova només aquella hipòtesi.

## Mètode de treball

1. Llegeix el missatge sencer, fins a l'última línia.
2. Ves al fitxer i línia que diu.
3. Posa un `console.log` del valor que sospites abans de la línia que falla.
4. Compara el que veus amb el que esperaves.

## On surt

- [[S03]]: primers errors en Python.
- [[S05]]: errors en JavaScript i consola del navegador.

## Comprova-ho

1. Escriu `let alumne = undefined; console.log(alumne.nom);`
2. Hauries de veure: un `TypeError` amb el nom del fitxer i la línia.
3. Ara escriu `console.log(alumne);` just abans. Hauries de veure: `undefined`. Ja saps que el problema no és el `.nom`, és que `alumne` no té valor.
