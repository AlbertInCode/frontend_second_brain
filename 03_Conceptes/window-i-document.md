---
modul: [0612]
setmana: [10]
ra: [0612.RA3]
tipus: concepte
---

# Window i Document

`window` és la finestra del navegador. `document` és el document que hi ha a dins. Són dos objectes predefinits i són el punt de partida de tot.

## Per a què serveix

Perquè algunes coses pertanyen a la finestra (la mida, la URL, l'emmagatzematge) i d'altres al document (els elements). Si no saps on és cada cosa, busques al lloc equivocat.

## Com es veu

```javascript
console.log(window.innerWidth);     // amplada de la finestra
console.log(window.location.href);  // URL actual

console.log(document.title);        // títol de la pestanya
console.log(document.querySelectorAll("p").length); // quants paràgrafs
```

`window.localStorage` i `window.setTimeout` també són de la finestra. `document.body` i `document.getElementById` són del document. Des de dins del navegador, `window.` sovint es pot ometre: `innerWidth` funciona igual.

## L'error típic

Buscar elements a `window`. `window.querySelector` no existeix. Els elements sempre pengen de `document`.

## On surt

- [[S10]]: objectes predefinits i esdeveniments de finestra.

## Comprova-ho

1. A la consola, escriu `window.innerWidth` i després `document.title`.
2. Hauries de veure: un número i un text.
3. Escriu `document.innerWidth` i comprova que et diu `undefined`. Aquesta propietat és de la finestra, no del document.
