---
modul: [0615]
setmana: [3]
ra: [0615.RA1]
tipus: concepte
---

# Guia d'estil

Una guia d'estil és la llista de decisions visuals del projecte: colors, tipografies, espaiats i components, amb els seus valors exactes. Cada valor és un **token**: un nom únic que es fa servir a tot el projecte en lloc d'escriure el número o el color a mà.

## Per a qui serveix

Per a tu mateix d'aquí a tres setmanes, i per a qualsevol que treballi amb tu. Sense guia, cada pantalla nova inventa els seus colors i el resultat sembla fet per cinc persones diferents.

## Com es veu

```css
:root {
  --color-text: #1a1a1a;
  --color-fons: #ffffff;
  --color-accio: #0b5fff;
  --color-error: #b00020;

  --espai-1: 8px;
  --espai-2: 16px;
  --espai-3: 32px;

  --lletra-text: system-ui, sans-serif;
  --mida-text: 16px;
}
```

Els espais van en múltiples de 8. Això evita els marges de 13 px i 17 px que fan que res quedi alineat.

## L'error típic

Escriure els colors a cada regla. El dia que vols canviar el blau, has de buscar-lo en quaranta llocs. Amb variables, el canvies una vegada.

## On surt

- [[S03]]: primera guia d'estil.

## Comprova-ho

1. Escriu la guia en un fitxer i aplica-la a una pàgina.
2. Canvia `--color-accio` per un altre color.
3. Hauries de veure: tots els botons canvien alhora. Si algun no canvia, té el color escrit a mà.
