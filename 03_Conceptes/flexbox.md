---
modul: [0615]
setmana: [6, 10]
ra: [0615.RA2]
tipus: concepte
---

# Flexbox

Flexbox col·loca elements en una línia o en una columna i reparteix l'espai que sobra.

## Per a què serveix

Perquè alinear coses era el pitjor malson del CSS antic. Amb Flexbox, centrar un element és una línia.

## Com es veu

```css
.fila {
  display: flex;
  gap: 16px;
  justify-content: space-between;  /* horitzontal */
  align-items: center;             /* vertical */
}
```

```html
<div class="fila">
  <span>Un</span>
  <span>Dos</span>
  <span>Tres</span>
</div>
```

Dues propietats fan gairebé tota la feina: `justify-content` (eix principal) i `align-items` (eix secundari).

## Els valors que faràs servir

| Propietat | Valor | Efecte |
|---|---|---|
| `justify-content` | `flex-start` | Tot a l'esquerra |
| `justify-content` | `center` | Tot al centre |
| `justify-content` | `space-between` | Extrems tocats, espai al mig |
| `align-items` | `center` | Centrat verticalment |
| `flex-wrap` | `wrap` | Baixa a la línia següent si no hi cap |

## L'error típic

Fer servir `margin-top: 50px` per centrar una cosa. El centratge amb marges es trenca quan canvia l'alçada. `align-items: center` no.

## On surt

- [[S06]]: primera maquetació amb Flexbox.
- [[S10]]: Flexbox amb disseny adaptable.

## Comprova-ho

1. Munta la fila de dalt sense `justify-content`.
2. Hauries de veure: els tres elements junts a l'esquerra.
3. Afegeix `justify-content: space-between` i comprova que ara s'estenen.
