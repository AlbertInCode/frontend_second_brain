---
modul: [0612]
setmana: [6, 7]
ra: [0612.RA6]
tipus: concepte
---

# Seleccionar elements

Seleccionar és demanar al DOM un element concret per poder-lo canviar. Les dues eines són `querySelector` i `querySelectorAll`.

## Per a què serveix

Perquè no pots canviar el que no has trobat. Gairebé tot el codi de client comença amb una selecció.

## Com es veu

```javascript
// El primer element que coincideixi
let titol = document.querySelector("#titol");
let primerBoto = document.querySelector(".boto");

// Tots els que coincideixin
let totsElsBotons = document.querySelectorAll(".boto");

console.log(totsElsBotons.length);
```

`#` selecciona per identificador, `.` per classe, i el nom sol per etiqueta (`querySelector("h1")`). És la mateixa sintaxi que el CSS, i això és intencionat.

## L'error típic

Escriure `querySelector("titol")` sense el `#`. Així busques una etiqueta `<titol>`, que no existeix, i reps `null`. Si l'element té `id="titol"`, has d'escriure `"#titol"`.

## On surt

- [[S06]]: seleccionar i canviar contingut.
- [[S07]]: el projecte necessita seleccionar molts elements.

## Comprova-ho

1. A la consola d'una pàgina, escriu `document.querySelector("h1")`.
2. Hauries de veure: l'element, amb el seu text.
3. Escriu `document.querySelector("h2")`. Si la pàgina no en té, reps `null`. Comprova que saps distingir els dos resultats.
