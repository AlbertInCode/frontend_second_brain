---
modul: [0615]
setmana: [11]
ra: [0615.RA2]
tipus: concepte
---

# Sass (SCSS)

Sass és un preprocessador de CSS: escrius en un fitxer amb variables, anidament i funcions, i una eina el converteix a CSS normal.

## Per a què serveix

Perquè el CSS pur no té variables ni maneres d'organitzar-se. Amb un projecte de 2000 línies, això es nota.

## Com es veu

```scss
$color-accio: #0b5fff;
$espai: 8px;

.targeta {
  padding: $espai * 2;
  border: 1px solid #ddd;

  &__titol {
    font-weight: 600;
  }

  &:hover {
    border-color: $color-accio;
  }
}
```

Compilat dona CSS normal:

```css
.targeta { padding: 16px; border: 1px solid #ddd; }
.targeta__titol { font-weight: 600; }
.targeta:hover { border-color: #0b5fff; }
```

El `&` vol dir «l'element pare». Serveix per no repetir `.targeta` a cada regla.

## L'error típic

Anidar cinc nivells. El CSS resultant té selectors impossibles de sobreescriure i l'anidament deixa de ser útil:

```scss
.page .content .card .title span { ... }  /* evita això */
```

Regla pràctica: no passis de dos nivells.

## On surt

- [[S11]]: preprocessadors i organització del CSS.

## Comprova-ho

1. Escriu el SCSS de dalt i compila'l.
2. Obre el fitxer CSS resultant.
3. Hauries de veure: les regles planes, amb els valors ja calculats (`16px`, no `$espai * 2`).
