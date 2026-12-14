---
modul: [0485, 0612]
setmana: [3, 4]
ra: [0485.RA1, 0612.RA2]
tipus: concepte
---

# Comentaris

Un comentari és text que el llenguatge ignora. Serveix per explicar per què el codi fa el que fa.

## Per a què serveix

Perquè el codi diu què fa i no diu per què. Dins de dos mesos, el «per què» és l'única cosa que no sabràs reconstruir.

## Com es veu

```javascript
// L'IVA canvia per llei, no pel producte: per això és una constant.
const IVA = 0.21;

let total = preu * (1 + IVA); // preu amb IVA inclòs
```

El primer comentari explica una decisió. El segon explica una fórmula que potser no és òbvia. Cap dels dos repeteix el codi.

## L'error típic

Comentar el que ja es veu: `// suma 1 a i` a sobre de `i++`. No aporta res i fa que els comentaris útils es perdin entre el soroll.

## On surt

- [[S03]]: comentaris en Python.
- [[S04]]: comentaris en JavaScript.

## Comprova-ho

1. Obre qualsevol fitxer teu amb comentaris.
2. Tapa el codi i llegeix només els comentaris.
3. Hauries de veure: pots dir què fa el programa. Si no, els comentaris expliquen massa poc. Si repeteixen el codi, expliquen massa.
