---
modul: [0615]
setmana: [6]
ra: [0615.RA2]
tipus: concepte
---

# Retícula i espaiat

Una retícula és el conjunt de columnes invisibles on es col·loquen els elements. L'espaiat és la distància entre ells. Tots dos decideixen si una pantalla es veu ordenada abans de mirar el color.

## Les tres mides

- **Columnes:** files verticals de la mateixa amplada. Tres o quatre a escriptori; una a mòbil.
- **Canal:** l'espai entre columnes. Sempre igual.
- **Marge exterior:** l'espai entre la retícula i la vora de la pantalla.

L'espai en blanc no és espai perdut: separa grups i diu què va junt. El ritme vertical és repetir la mateixa distància entre blocs, per exemple 24 px entre seccions.

## Com es veu

```css
.graella {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;              /* canal */
  max-width: 1100px;
  margin: 0 auto;         /* marges laterals iguals */
  padding: 0 16px;
}

@media (max-width: 600px) {
  .graella { grid-template-columns: 1fr; }
}
```

Fes servir l'escala de 8 px de [[guia-estil]]: 8, 16, 24, 32. Qualsevol altre número trenca l'alineació amb la resta.

## L'error típic

Mesurar a ull i posar 13 px aquí i 17 px allà. Al final res no alinea i no saps per què. Tria valors de l'escala i no en surtis.

## On surt

- [[S06]]: primera graella.
- [[E06]]: targetes en graella.
- [[flexbox]]: alinear una fila.
- [[model-de-caixa]]: què és cada espai.

## Comprova-ho

1. Obre la pàgina amb les eines de desenvolupament i selecciona un element.
2. Mira el `gap`, el `padding` i el `margin`.
3. Hauries de veure: 8, 16, 24 o 32 px. Si surt 13 o 17, canvia'l per un valor de l'escala.
