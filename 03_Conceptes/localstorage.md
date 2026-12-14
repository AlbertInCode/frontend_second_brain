---
modul: [0612]
setmana: [13, 14]
ra: [0612.RA3]
tipus: concepte
---

# localStorage i sessionStorage

Són dos magatzems del navegador que desen text i el conserven entre recàrregues. `localStorage` no caduca; `sessionStorage` s'esborra quan tanques la pestanya.

## Per a què serveix

Perquè fins ara, cada recàrrega esborrava tot el que havia fet l'usuari. Amb aquests magatzems, les dades sobreviuen.

## Com es veu

```javascript
localStorage.setItem("tema", "fosc");       // desar
let tema = localStorage.getItem("tema");    // llegir: "fosc"
localStorage.removeItem("tema");            // esborrar
localStorage.clear();                       // esborrar-ho tot
```

Només desa text. Si vols desar un objecte, el converteixes amb `JSON.stringify` i el recuperes amb `JSON.parse` (vegeu [[json]]).

## Quin tries

Tria `localStorage` quan l'usuari ha de trobar les dades l'endemà: preferències, progrés, una llista de la compra. Tria `sessionStorage` quan les dades només tenen sentit mentre la pestanya és oberta: un formulari a mitges, un filtre temporal.

## L'error típic

Desar l'objecte directament:

```javascript
localStorage.setItem("alumne", { nom: "Marta" });  // desa "[object Object]"
```

El resultat és el text `"[object Object]"` i no el pots recuperar. Sempre `JSON.stringify`.

## On surt

- [[S13]]: persistència al client.
- [[S14]]: el projecte de Nadal desa l'estat.

## Comprova-ho

1. Desa una clau, recarrega la pàgina i torna-la a llegir.
2. Hauries de veure: el mateix valor després de recarregar.
3. Obre les eines de desenvolupament, pestanya «Application» i després «Local Storage». Hauries de veure la teva clau amb el seu valor.
