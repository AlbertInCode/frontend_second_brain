---
modul: [0485, 0612]
setmana: [8]
ra: [0485.RA4, 0612.RA4]
tipus: concepte
---

# Propietats i mètodes

Una propietat és una dada que l'objecte té. Un mètode és una acció que l'objecte sap fer.

## Per a què serveix

Perquè agrupen dades i comportament a la mateixa cosa. Un objecte `Compte` té `saldo` (dada) i `ingressar()` (acció). Posar-los junts evita que el saldo es modifiqui des de llocs on no toca.

## Com es veu

```javascript
class Compte {
  constructor(saldo) {
    this.saldo = saldo;      // propietat
  }

  ingressar(quantitat) {     // mètode
    this.saldo = this.saldo + quantitat;
  }
}

let c = new Compte(100);
c.ingressar(50);
console.log(c.saldo);        // 150
```

`this` vol dir «aquest objecte». Sense `this`, la propietat no existeix dins del mètode.

## L'error típic

Oblidar `this`. Dins d'un mètode, `saldo = 0` crea una variable local i no toca l'objecte. Ha de ser `this.saldo = 0`.

## On surt

- [[S08]]: definició de classes amb propietats i mètodes.

## Comprova-ho

1. Treu `this` de la línia de `ingressar` i torna a executar.
2. Hauries de veure: el saldo es queda a `100`.
3. Torna a posar `this` i comprova que ara dona `150`.
