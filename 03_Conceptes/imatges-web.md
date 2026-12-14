---
modul: [0615]
setmana: [8, 14]
ra: [0615.RA3]
tipus: concepte
---

# Imatges al web

Una imatge al web ha de ser lleugera i del format adequat. SVG per a dibuixos i icones; WebP o JPEG per a fotografies.

## Per a què serveix

Perquè una foto de 4 MB carrega molt lent en un mòbil amb mala cobertura. El pes de la imatge és, sovint, el 80 % del pes de la pàgina.

## Com es veu

```html
<!-- Icona: vector, escala sense perdre qualitat -->
<img src="icona.svg" alt="Cercar" width="24" height="24">

<!-- Fotografia: mapa de bits, comprimida -->
<img src="foto.webp" alt="Façana de la botiga" width="800" height="600" loading="lazy">
```

## Quin format tries

| Format | Per a què | Quan no |
|---|---|---|
| SVG | Icones, logotips, dibuixos | Fotografies |
| WebP | Fotografies, amb transparència | Navegadors molt antics |
| JPEG | Fotografies sense transparència | Text i dibuixos |
| PNG | Captures amb text o transparència | Fotografies grans |

Decideix així: si és un dibuix amb línies, SVG. Si és una foto, WebP.

## L'error típic

Pujar una foto de mòbil de 4000 px d'amplada per mostrar-la en 300 px. Redueix-la a la mida real d'ús abans de pujar-la. `width` i `height` a l'HTML no redueixen el pes: només diuen com es mostra.

## On surt

- [[S08]]: SVG contra WebP.
- [[S14]]: tractament d'imatges per al projecte.

## Comprova-ho

1. Obre la pàgina i mira el pes total a la pestanya «Network».
2. Ordena les peticions per mida.
3. Hauries de veure: si una imatge pesa més d'1 MB, sobra pes. Converteix-la i torna-ho a mesurar.
