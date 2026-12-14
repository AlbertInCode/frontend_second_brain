---
modul: [0485]
setmana: [1, 2]
ra: [0485.RA1]
tipus: concepte
---

# Pseudocodi

El pseudocodi és un algorisme escrit amb una forma que s'assembla al codi, però amb paraules normals.

## Per a què serveix

Serveix per provar una idea abans de discutir amb la sintaxi. El pseudocodi no dona errors de compilació: si està malament, està malament la idea.

## Com es veu

```text
INICI
  llegir preu
  si preu > 100 llavors
    descompte = preu * 0.10
  sino
    descompte = 0
  escriure preu - descompte
FI
```

Cada línia és una acció. La indentació marca què depèn de què. Quan passis això a JavaScript, la forma serà la mateixa i només canviaran les paraules.

## L'error típic

Escriure pseudocodi que ja és codi d'un llenguatge concret, amb `{}` i `;`. Si ho fas, has perdut el sentit: ja estàs barallant-te amb la sintaxi.

## On surt

- [[S01]]: forma bàsica, seqüència de passos.
- [[S02]]: pseudocodi amb decisions i bucles.

## Comprova-ho

1. Escriu en pseudocodi com calcularies el preu final d'una compra amb IVA.
2. Passa'l a un company perquè el llegeixi.
3. Hauries de veure: el company pot dir què fa el programa sense preguntar-te res. Si pregunta, falta un pas.
