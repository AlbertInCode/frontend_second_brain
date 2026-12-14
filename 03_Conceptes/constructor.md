---
modul: [0485, 0612]
setmana: [8]
ra: [0485.RA4, 0612.RA4]
tipus: concepte
---

# Constructor

El constructor és el mètode que s'executa automàticament quan crees un objecte amb `new`. Serveix per deixar l'objecte amb valors vàlids des del primer moment.

## Per a què serveix

Perquè un objecte a mitges és una font d'errors. Si un `Alumne` ha de tenir nom i nota, el constructor t'obliga a donar-los tots dos.

## Com es veu

```javascript
class Producte {
  constructor(nom, preu) {
    this.nom = nom;
    this.preu = preu;
    this.descompte = 0;   // valor per defecte
  }
}

let p = new Producte("Cafè", 1.5);
console.log(p);           // Producte { nom: "Cafè", preu: 1.5, descompte: 0 }
```

`new` crea l'objecte buit, crida el constructor i et torna l'objecte ja omplert.

## L'error típic

Posar-hi feina que pot fallar: llegir d'un fitxer, cridar una API. Un constructor ha de ser curt i sense sorpreses. Si necessites molta feina, fes un mètode a part.

## On surt

- [[S08]]: constructors en JavaScript.

## Comprova-ho

1. Crea `new Producte()` sense arguments.
2. Hauries de veure: `nom: undefined, preu: undefined`. L'objecte existeix, però està a mitges.
3. Torna a crear-lo amb els dos arguments i comprova la diferència.
