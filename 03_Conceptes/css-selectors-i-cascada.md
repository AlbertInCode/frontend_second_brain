---
modul: [0615]
setmana: [5, 6]
ra: [0615.RA2]
tipus: concepte
---

# Selectors i cascada CSS

Un selector diu a quin element s'aplica un estil. La cascada diu quin estil guanya quan n'hi ha més d'un.

## Per a què serveix

Perquè el 80 % dels errors de CSS no són de propietats: són de selectors. Has escrit l'estil correcte i no s'aplica, o s'aplica a un altre lloc.

## Com es veu

```css
p { color: #333; }              /* per etiqueta: tots els paràgrafs */
.avís { color: #b00020; }       /* per classe: tots els elements amb class="avís" */
#titol { font-size: 32px; }     /* per identificador: un sol element */

article p { line-height: 1.5; } /* descendència: paràgrafs dins d'article */
```

## Qui guanya

En ordre, de menys a més força:

1. Selector d'etiqueta.
2. Selector de classe.
3. Selector d'identificador.
4. Estil en línia (`style="..."`).
5. `!important`.

I a igualtat de força, guanya el que està més avall al full d'estils.

## L'error típic

Fer servir `!important` perquè «no s'aplicava». Gairebé sempre és que un altre selector és més específic. Arregla l'especificitat; `!important` només amaga el problema i el farà tornar pitjor.

## On surt

- [[S05]]: fulls d'estil externs i cascada.
- [[S06]]: cascada amb Flexbox i classes.

## Comprova-ho

1. Escriu dos selectors per al mateix element: `.text` i `p`.
2. Dona'ls colors diferents i mira el resultat.
3. Hauries de veure: el color de la classe. La classe guanya a l'etiqueta, i això és la cascada.
