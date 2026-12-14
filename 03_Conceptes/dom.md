---
modul: [0612]
setmana: [6, 7]
ra: [0612.RA6]
tipus: concepte
---

# DOM

El DOM és la representació que fa el navegador del document: un arbre d'elements que pots recórrer i canviar amb JavaScript.

## Per a què serveix

Perquè l'HTML que escrius és text, i el navegador el converteix en objectes. Quan canvies el DOM, canvies el que veu l'usuari.

## Com es veu

Aquest HTML:

```html
<body>
  <h1>Títol</h1>
  <ul>
    <li>Un</li>
    <li>Dos</li>
  </ul>
</body>
```

Es converteix en aquest arbre:

```text
document
└── html
    └── body
        ├── h1  ("Títol")
        └── ul
            ├── li  ("Un")
            └── li  ("Dos")
```

Cada element és un objecte amb propietats (`textContent`, `classList`) i relacions (`parentElement`, `children`).

## L'error típic

Pensar que canvies el fitxer HTML. No el canvies: canvies l'arbre en memòria. Si recarregues la pàgina, torna al principi.

## On surt

- [[S06]]: primera manipulació del document.
- [[S07]]: el projecte de Halloween canvia el DOM segons el que fa l'usuari.

## Comprova-ho

1. Obre qualsevol pàgina i, a la consola, escriu `document.body.children.length`.
2. Hauries de veure: quants elements té el cos de la pàgina.
3. Escriu `document.body.children[0]` i comprova que et descriu el primer element. Això és l'arbre.
