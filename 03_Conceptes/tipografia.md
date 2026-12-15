---
modul: [0615]
setmana: [2]
ra: [0615.RA1]
tipus: concepte
---

# Tipografia

La tipografia és la lletra amb què escrius. A la pantalla no es llegeix com al paper: la mida, l'altura de línia i l'amplada de columna decideixen si el text es pot llegir.

## Per a què serveix

Perquè el 90 % d'una interfície és text. Si el text és incòmode de llegir, la interfície no funciona, per maca que sigui.

## Com es veu

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  font-size: 16px;
  line-height: 1.5;
}
```

Tres decisions, i totes tenen un número:

1. **Mida base.** 16 px com a mínim. Per sota, molta gent no ho llegeix.
2. **Altura de línia.** Entre 1.4 i 1.6 per a text corregut.
3. **Amplada.** Entre 60 i 75 caràcters per línia. Més ample cansa.

## Dues famílies, i prou

Una per als títols i una per al text. Dues. Si el disseny no funciona amb dues, no funciona amb cinc.

## Escala, pes i parella

Tria tres mides: 16 px per al text, 24 px per als títols de secció i 32 px per al títol de pàgina. El pes compta: 400 per al text, 600 per a botons i subtítols, i 700 per als títols. La parella ha de tenir contrast: una família amb serif i una sans, o dues sans de formes molt diferents.

## L'error típic

Posar text amb `font-size: 12px` perquè «hi cap més». Sí, hi cap: i no es llegeix. Si no hi cap, treu contingut, no mida.

## On surt

- [[S02]]: tipografia digital i llegibilitat.

## Comprova-ho

1. Obre un text llarg en una pàgina teva i mira l'amplada de la línia.
2. Compta els caràcters d'una línia.
3. Hauries de veure: entre 60 i 75. Si en veus 120, limita l'amplada amb `max-width: 65ch`.
