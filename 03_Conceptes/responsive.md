---
modul: [0615]
setmana: [6, 10]
ra: [0615.RA2]
tipus: concepte
---

# Disseny adaptable

Una pàgina és adaptable quan es pot llegir i fer servir en qualsevol amplada de pantalla. Al mòbil, l'amplada és la del dit; a l'ordinador, la de la mà.

## Per a què serveix

Perquè més de la meitat del tràfic web és mòbil. Una pàgina que només funciona a 1400 px és una pàgina que no funciona.

## Com es veu

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

```css
.contenidor {
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 16px;
}

@media (min-width: 768px) {
  .columnes { display: flex; gap: 24px; }
}
```

Primer la versió mòbil, i després les regles per a pantalles grans. Sempre en aquest ordre.

## Les dues regles

1. **Mobile first.** Escriu el CSS per al mòbil i afegeix `@media (min-width: ...)` per créixer. Al revés, sempre acabes amb excepcions.
2. **Res d'amplades fixes** en píxels per a contenidors principals. `max-width` sí, `width` fix no.

## L'error típic

Oblidar la línia del `viewport`. Sense ella, el mòbil fingeix una pantalla de 980 px i la teva pàgina adaptable es veu com una miniatura.

## On surt

- [[S06]]: primer disseny adaptable.
- [[S10]]: media queries avançades.

## Comprova-ho

1. Obre la pàgina amb les eines de desenvolupament i activa la vista de mòbil.
2. Canvia l'amplada de 375 px a 1440 px.
3. Hauries de veure: el contingut s'adapta sense barra horitzontal. Si apareix la barra, tens una amplada fixa amagada.
