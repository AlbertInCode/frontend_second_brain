---
modul: [0615]
setmana: [13, 14]
ra: [0615.RA5]
tipus: concepte
---

# WCAG

Les WCAG són les pautes internacionals d'accessibilitat web. Defineixen tres nivells: A (mínim), AA (el que es demana normalment) i AAA (molt exigent).

## Per a què serveix

Perquè una web inaccessible exclou gent de veritat: qui no veu bé, qui no pot fer servir el ratolí, qui no hi sent. I perquè és una obligació legal en molts contextos.

## Els quatre principis

1. **Perceptible.** Es pot veure o sentir. Text alternatiu, contrast suficient, subtítols.
2. **Operable.** Es pot fer servir amb teclat, no només amb ratolí.
3. **Comprensible.** El llenguatge i el comportament són previsibles.
4. **Robust.** Funciona amb lectors de pantalla i amb navegadors diferents.

## Com es veu en codi

```html
<!-- Malament: una imatge sense text i un botó fet amb un div -->
<div class="boto" onclick="enviar()">Enviar</div>

<!-- Bé -->
<button type="button" onclick="enviar()">Enviar</button>
<img src="grafic.webp" alt="Vendes de gener: 1.200 €">
```

El `<button>` ja és operable amb teclat. El `<div>` no.

## L'error típic

Treure el contorn del focus (`outline: none`) perquè «queda més net». Amb això, qui navega amb el teclat deixa de saber on és. Si no t'agrada el contorn per defecte, canvia'l, però no el treguis.

## On surt

- [[S13]]: pautes d'accessibilitat i nivells de conformitat.
- [[S14]]: verificació amb eines.

## Comprova-ho

1. Obre una pàgina teva i navega només amb la tecla Tab.
2. Hauries de veure: cada element interactiu amb un contorn visible mentre el travesses.
3. Si en algun moment perds de vista on ets, tens una fallada d'accessibilitat en aquell element.
