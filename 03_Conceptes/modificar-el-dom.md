---
modul: [0612]
setmana: [6, 7, 10]
ra: [0612.RA6]
tipus: concepte
---

# Modificar el DOM

Modificar el DOM és canviar el text, els atributs, les classes o l'estructura d'un element ja seleccionat.

## Per a què serveix

Perquè és la manera de fer que la pàgina respongui: canviar un missatge, amagar una secció, afegir una fila a una taula.

## Com es veu

```javascript
let titol = document.querySelector("#titol");

titol.textContent = "Nou text";        // canvia el text
titol.classList.add("destacat");       // afegeix una classe CSS
titol.setAttribute("data-estat", "ok"); // afegeix un atribut

let nou = document.createElement("p");
nou.textContent = "Paràgraf nou";
document.body.appendChild(nou);        // afegeix al final del cos
```

`textContent` és el text. `classList` són les classes. `createElement` crea i `appendChild` col·loca.

## L'error típic

Fer servir `innerHTML` amb dades que escriu l'usuari. `innerHTML` interpreta HTML, i un usuari pot injectar codi. Per a text, `textContent`, sempre.

## On surt

- [[S06]]: canviar contingut i atributs.
- [[S07]]: el projecte de Halloween canvia el document segons l'usuari.
- [[S10]]: afegir i treure elements amb esdeveniments.

## Comprova-ho

1. A la consola, escriu `document.body.textContent = "prova"`.
2. Hauries de veure: tota la pàgina substituïda per la paraula «prova».
3. Recarrega i comprova que tot torna. El canvi era a la memòria, no al fitxer.
