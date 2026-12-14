---
modul: [0485]
setmana: [8]
ra: [0485.RA2, 0485.RA4]
tipus: concepte
---

# Mètodes estàtics

Un mètode estàtic és una funció que pertany a la classe, no a cada objecte. Es crida amb el nom de la classe, sense `new`.

## Per a què serveix

Per a operacions que no depenen de cap objecte concret: convertir unitats, validar un format, crear un objecte a partir de text.

## Com es veu

```javascript
class Temperatura {
  constructor(celsius) {
    this.celsius = celsius;
  }

  static deFahrenheit(f) {          // no necessita cap objecte
    return new Temperatura((f - 32) / 1.8);
  }
}

let t = Temperatura.deFahrenheit(68);
console.log(t.celsius);             // 20
```

`static` vol dir que la funció viu a la classe. `t.deFahrenheit()` dona error.

## L'error típic

Fer servir un mètode estàtic per accedir a dades d'un objecte. Si el mètode necessita `this.celsius`, no pot ser estàtic.

## On surt

- [[S08]]: mètodes estàtics dins de la programació orientada a objectes.

## Comprova-ho

1. Crida `t.deFahrenheit(68)` en lloc de `Temperatura.deFahrenheit(68)`.
2. Hauries de veure: un error que diu que no és una funció.
3. Torna a cridar-lo amb el nom de la classe i comprova que torna l'objecte.
