---
modul: [0615]
setmana: [4]
ra: [0615.RA2]
tipus: concepte
---

# HTML semàntic

HTML semàntic és fer servir l'etiqueta que descriu el contingut, no la que es veu millor: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`.

## Per a què serveix

Perquè el navegador, els cercadors i els lectors de pantalla necessiten saber què és cada cosa. Un `<div>` no diu res; un `<nav>` diu «aquí hi ha navegació».

## Com es veu

```html
<body>
  <header>
    <h1>Botiga</h1>
    <nav><a href="/">Inici</a></nav>
  </header>

  <main>
    <article>
      <h2>Cafè de motlle</h2>
      <p>Preu: 12 €</p>
    </article>
  </main>

  <footer>© 2026</footer>
</body>
```

Es llegeix com un document, no com una pila de caixes.

## L'error típic

Fer servir `<div>` per a tot i després omplir-ho de classes: `<div class="header">`, `<div class="nav">`. Funciona visualment i no diu res. L'etiqueta ja existeix: fes-la servir.

## On surt

- [[S04]]: estructura del document.

## Comprova-ho

1. Obre una pàgina teva i mira l'HTML.
2. Compta quants `<div>` tens i quants `<header>`, `<main>` i `<footer>`.
3. Hauries de veure: si el 100 % són `<div>`, reescriu l'estructura. Casca el mateix, però el document passa a tenir sentit.
