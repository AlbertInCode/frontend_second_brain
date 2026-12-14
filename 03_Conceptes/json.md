---
modul: [0485, 0612]
setmana: [9, 12, 14]
ra: [0485.RA6, 0612.RA7]
tipus: concepte
---

# JSON

JSON és un format de text per representar dades estructurades. És el format que fa servir tota la web per enviar i rebre informació.

## Per a què serveix

Perquè quan dues coses diferents han de compartir dades, necessiten un idioma comú. JSON és aquest idioma: el pot llegir un navegador, un servidor i un fitxer.

## Com es veu

```json
{
  "nom": "Marta",
  "nota": 8,
  "moduls": ["0485", "0612"],
  "actiu": true
}
```

S'assembla molt a un objecte de JavaScript, i és a propòsit. Però no és el mateix: en JSON les claus van sempre amb cometes dobles i no hi ha funcions.

## Anar i tornar

```javascript
let alumne = { nom: "Marta", nota: 8 };

let text = JSON.stringify(alumne);   // objecte -> text
console.log(text);                   // {"nom":"Marta","nota":8}

let objecte = JSON.parse(text);      // text -> objecte
console.log(objecte.nom);            // "Marta"
```

Aquesta parella és la que necessitaràs sempre: per desar al navegador, per enviar a un servidor i per llegir-ne la resposta.

## L'error típic

Fer `JSON.parse` d'una cosa que ja és un objecte, o fer-ho d'un text que no és JSON. El segon cas dona `SyntaxError: Unexpected token`. Abans de fer `parse`, comprova que tens text.

## On surt

- [[S09]]: arrays, col·leccions i JSON.
- [[S12]]: rebre dades d'un servidor.
- [[S14]]: el projecte de Nadal treballa amb dades JSON.

## Comprova-ho

1. A la consola, escriu `JSON.stringify({a: 1})`.
2. Hauries de veure: `'{"a":1}'`, un text amb cometes.
3. Escriu `JSON.parse('{"a":1}')` i comprova que et torna un objecte, no un text.
