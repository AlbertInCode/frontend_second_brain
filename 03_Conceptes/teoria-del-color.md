---
modul: [0615]
setmana: [2]
ra: [0615.RA1]
tipus: concepte
---

# Teoria del color

El color es tria amb criteris. Aquesta nota dona criteris per justificar la paleta de la setmana 2.

## El cercle cromàtic

Els colors es col·loquen en un cercle. Els primaris (vermell, groc i blau) generen els secundaris (taronja, verd i lila).

```text
        groc
  groc-verd  taronja
verd            vermell
  blau-verd  vermell-violat
        blau
```

- **Complementaris:** són a l'altre costat. Contrasten molt: blau i taronja.
- **Anàlegs:** són veïns. Donen una paleta tranquil·la: blau, blau-verd i verd.
- **Triàdics:** tres colors a la mateixa distància. Són vius i difícils d'equilibrar.

## Temperatura i significat

Els càlids (vermell, taronja, groc) avancen; els freds (blau, verd, lila) reculen. El significat depèn de la cultura: aquí el vermell és error, el blau confiança i el verd correcte; en altres cultures el vermell pot ser sort. Pensa en qui el farà servir.

## Com es veu

```css
:root {
  --color-principal: #0b5fff;  /* blau: confiança */
  --color-accent: #ff7a00;     /* taronja: complementari */
  --color-fons: #f5f7fa;
}
```

## L'error típic

Triar colors per gust sense relació. Si la paleta no surt d'una harmonia, semblarà feta per persones diferents. I el color sol no diu res: acompanya'l amb text o una icona.

## On surt

- [[S02]]: la paleta.
- [[regla-60-30-10]]: la proporció.
- [[color-i-contrast]]: el contrast.

## Comprova-ho

1. Marca el color principal en un cercle cromàtic.
2. Marca el complementari i dos d'anàlegs.
3. Hauries de veure: el complementari a l'altre costat i els anàlegs al costat del principal. Si els tres són junts, no tens harmonia.
