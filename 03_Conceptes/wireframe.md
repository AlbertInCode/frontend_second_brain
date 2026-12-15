---
modul: [0615]
setmana: [3, 6]
ra: [0615.RA1]
tipus: concepte
---

# Wireframe

Un wireframe és el dibuix d'una pantalla amb caixes, sense colors ni imatges. Només diu què hi ha i on. Aquesta nota explica la pantalla solta; el recorregut entre pantalles i passos és a [[wireframe-de-flux]].

## Per a què serveix

Perquè discutir sobre una pàgina en paraules és lent i confús. Amb un dibuix de cinc minuts, dues persones veuen el mateix i les decisions es prenen abans d'escriure CSS.

## Com es veu

```text
┌──────────────────────────────┐
│  LOGO            Menú        │
├──────────────────────────────┤
│  Títol gran                  │
│  Text curt explicatiu        │
│  [ Botó principal ]          │
├──────────────────────────────┤
│  ┌────┐  ┌────┐  ┌────┐      │
│  │    │  │    │  │    │      │
│  └────┘  └────┘  └────┘      │
└──────────────────────────────┘
```

Caixes rectangulars, text real o ratllat, i prou. Si el dibuix funciona en blanc i negre, funcionarà amb color. Al revés, no sempre.

## L'error típic

Començar pel color i les imatges. Quan la pàgina és maca però ningú troba el botó, el problema no és el color: és el wireframe, i ja és tard.

## On surt

- [[S03]]: primer wireframe.
- [[S06]]: el wireframe es converteix en Flexbox.
- [[wireframe-de-flux]]: recorregut entre pantalles.

## Comprova-ho

1. Dibuixa la pantalla principal del projecte de la setmana en paper, en cinc minuts.
2. Tapa el dibuix i torna'l a dibuixar de memòria.
3. Hauries de veure: les mateixes caixes. Si no coincideixen, encara no tens clar què hi va.
