---
modul: [0485]
setmana: [2]
ra: [0485.RA1]
tipus: concepte
---

# Constant i literal

Una constant és un nom que apunta a un valor que no canvia. Un literal és el valor escrit directament al codi, sense nom.

## Per a què serveix

Per distingir les tres coses que hi ha en una línia de codi: el nom, el valor i la intenció. Si un valor no ha de canviar mai, escriure'l com a constant fa que el programa t'avis si intentes canviar-lo.

## Com es veu

```javascript
const IVA = 0.21;        // constant: té nom i no canvia
let total = 100 * IVA;   // aquí IVA és un nom, no un literal
console.log(total);      // 21
```

`0.21` és un literal. `IVA` és una constant que val el mateix. La diferència no és el valor: és que `IVA` té un nom i el pots canviar en un sol lloc.

## L'error típic

Posar números sense nom pertot arreu. `100 * 0.21` funciona fins que l'IVA canvia, i llavors has de buscar `0.21` per tot el projecte.

## On surt

- [[S02]]: constants i literals en pseudocodi i en els primers exercicis.

## Comprova-ho

1. A la consola, escriu `const IVA = 0.21;` i després `IVA = 0.10;`.
2. Hauries de veure: un error que diu que no pots reassignar una constant. Això és exactament el que vols.
3. Ara fes-ho amb `let` i comprova que sí que et deixa.
