---
modul: [0612]
setmana: [12, 14]
ra: [0612.RA7]
tipus: concepte
---

# async i await

`async` marca una funció com a asíncrona. `await` fa que la funció esperi el resultat d'una promesa abans de seguir, sense bloquejar la pàgina.

## Per a què serveix

Perquè escriure `.then().then().catch()` diverses vegades es llegeix malament. Amb `await`, el codi asíncron es llegeix de dalt a baix, com el síncron.

## Com es veu

```javascript
async function carregar() {
  try {
    let resposta = await fetch(url);
    let dades = await resposta.json();
    return dades;
  } catch (error) {
    console.log("No s'ha pogut carregar:", error.message);
    return [];
  }
}
```

Regles: `await` només va dins d'una funció `async`. Una funció `async` sempre torna una promesa. Els errors es capturen amb `try`/`catch`.

## L'error típic

Oblidar el `try`/`catch`. Amb `await`, un error de xarxa atura la funció i, si ningú el captura, veus un «unhandled promise rejection» a la consola i la resta de la interfície no s'actualitza.

## On surt

- [[S12]]: consum d'una API.
- [[S14]]: el projecte de Nadal carrega dades abans de pintar-les.

## Comprova-ho

1. Crida la funció de dalt amb una URL correcta.
2. Hauries de veure: les dades a la consola.
3. Canvia la URL per una que no existeixi i comprova que surt el missatge del `catch` i la funció torna un array buit.
