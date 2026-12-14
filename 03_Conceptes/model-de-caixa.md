---
modul: [0615]
setmana: [6]
ra: [0615.RA2]
tipus: concepte
---

# Model de caixa

Cada element d'una pàgina és una caixa amb quatre capes: contingut, `padding`, `border` i `margin`.

## Per a què serveix

Perquè quan una caixa és més ampla del que has escrit, el culpable és gairebé sempre el model de caixa.

## Com es veu

```text
┌─────────── margin ───────────┐
│ ┌───────── border ─────────┐ │
│ │ ┌─────── padding ──────┐ │ │
│ │ │      contingut        │ │ │
│ │ └───────────────────────┘ │ │
│ └────────────────────────────┘ │
└────────────────────────────────┘
```

```css
.caixa {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  margin: 16px;
  box-sizing: border-box;
}
```

Amb `box-sizing: border-box`, `width: 300px` vol dir 300 px en total, amb padding i border inclosos. Sense aquesta línia, l'amplada real és 344 px.

## L'error típic

No posar `box-sizing: border-box`. Després poses `width: 100%` i `padding: 20px`, la caixa fa més que el contenidor i apareix una barra horitzontal. Posa-ho sempre, a tot el document:

```css
*, *::before, *::after { box-sizing: border-box; }
```

## On surt

- [[S06]]: maquetació amb model de caixa i Flexbox.

## Comprova-ho

1. Munta la `.caixa` de dalt amb i sense `border-box`.
2. Obre les eines de desenvolupament i mira l'amplada real de l'element.
3. Hauries de veure: 344 px sense, 300 px amb.
