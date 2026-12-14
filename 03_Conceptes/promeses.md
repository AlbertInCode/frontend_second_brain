---
modul: [0612]
setmana: [12]
ra: [0612.RA7]
tipus: concepte
---

# Promesa

Una promesa és un objecte que representa una feina que encara no ha acabat. Pot acabar bé o malament, i sempre acaba.

## Per a què serveix

Perquè demanar dades per la xarxa triga. Si el codi s'aturés a esperar, la pàgina es congelaria. La promesa et deixa continuar i t'avisa quan estigui.

## Com es veu

```javascript
let p = fetch("https://exemple.com/dades.json");

p.then(resposta => resposta.json())
 .then(dades => console.log("Ja tinc", dades.length, "elements"))
 .catch(error => console.log("Ha fallat:", error.message));
```

Tres camins: `then` per al resultat bo, `catch` per a l'error, i el que passa mentre esperes (res: el codi segueix).

## L'error típic

Pensar que el `console.log` de després del `fetch` s'executa al final:

```javascript
fetch(url).then(r => r.json()).then(d => console.log("dins"));
console.log("fora");
```

Surt primer `fora`. El codi no espera. Si necessites esperar, has de fer servir [[async-await]].

## On surt

- [[S12]]: primer contacte amb l'asincronia.

## Comprova-ho

1. Executa el codi de l'error típic de dalt.
2. Hauries de veure: `fora` primer i `dins` després, tot i que al fitxer estigui al revés.
3. Canvia-ho a `async`/`await` i comprova que ara l'ordre és el que escrius.
