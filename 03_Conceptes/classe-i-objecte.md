---
modul: [0485, 0612]
setmana: [8, 9]
ra: [0485.RA2, 0485.RA4, 0612.RA4]
tipus: concepte
---

# Classe i objecte

Una classe és un motlle. Un objecte és una cosa feta amb aquell motlle, amb els seus propis valors.

## Per a què serveix

Perquè quan tens deu alumnes no vols deu variables soltes. Vols una definició d'«alumne» i deu objectes que la compleixen.

## Com es veu

```javascript
class Alumne {
  constructor(nom, nota) {
    this.nom = nom;
    this.nota = nota;
  }
}

let a1 = new Alumne("Marta", 8);
let a2 = new Alumne("Pau", 5);

console.log(a1.nom);  // Marta
console.log(a2.nom);  // Pau
```

La classe diu que tot alumne té nom i nota. Cada objecte té els seus.

## L'error típic

Pensar que la classe és un objecte. `Alumne` és el motlle; `a1` és l'objecte. `Alumne.nom` no existeix: `a1.nom` sí.

## On surt

- [[S08]]: classes, propietats i mètodes en JavaScript.
- [[S09]]: arrays d'objectes.

## Comprova-ho

1. Escriu `console.log(Alumne.nom)` i després `console.log(a1.nom)`.
2. Hauries de veure: `undefined` al primer i `"Marta"` al segon.
3. Crea un tercer alumne amb `new` i comprova que els tres tenen valors diferents i el mateix motlle.
