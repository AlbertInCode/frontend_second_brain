---
modul: [0612]
setmana: [12, 14]
ra: [0612.RA7]
tipus: concepte
---

# Fetch

`fetch` és la funció que demana dades a un servidor des del navegador. Torna una promesa que, quan es resol, et dona la resposta.

## Per a què serveix

Perquè les dades reals no són dins del teu fitxer: són en una API. Amb `fetch` les demanes sense recarregar la pàgina.

## Com es veu

```javascript
async function carregarAlumnes() {
  let resposta = await fetch("https://exemple.com/api/alumnes");

  if (!resposta.ok) {
    throw new Error("El servidor ha respost " + resposta.status);
  }

  let alumnes = await resposta.json();
  console.log(alumnes);
}
```

Dues esperes: primer la resposta i després el contingut. Les dues són asíncrones.

## L'error típic

Oblidar-se de comprovar `resposta.ok`. `fetch` no falla quan el servidor respon 404: et dona una resposta que no és correcta i tu continues com si res. El `catch` només s'activa quan falla la xarxa, no quan falla el servidor.

## On surt

- [[S12]]: comunicació asíncrona amb Fetch API.
- [[S14]]: el projecte de Nadal consumeix dades d'una API.

## Comprova-ho

1. A la consola, escriu `fetch("https://api.github.com/users/octocat").then(r => r.json()).then(d => console.log(d.name))`.
2. Hauries de veure: el nom de l'usuari després d'un moment.
3. Ara escriu la mateixa crida amb una URL que no existeixi i mira el codi d'estat de la resposta.
