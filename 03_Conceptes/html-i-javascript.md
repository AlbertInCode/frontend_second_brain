---
modul: [0612]
setmana: [4, 6]
ra: [0612.RA1, 0612.RA6]
tipus: concepte
---

# HTML i JavaScript

HTML descriu l'estructura. JavaScript la pot canviar després. Els dos conviuen al mateix document i es necessiten.

## Per a què serveix

Perquè una pàgina només amb HTML és un document; amb JavaScript és una aplicació. La connexió entre els dos és el que fa possible un formulari que valida, una llista que creix o un joc.

## Com es veu

```html
<h1 id="titol">Hola</h1>

<script>
  let titol = document.getElementById("titol");
  titol.textContent = "Hola, món";
</script>
```

L'HTML dona un element amb un identificador. El JavaScript el busca per aquell identificador i en canvia el text.

## Ordre d'execució

Si el `script` és al `<head>`, s'executa abans que existeixi el `<body>` i no trobarà els elements. Dues solucions correctes:

1. Posa el `<script>` al final del `<body>`.
2. Afegeix `defer` a l'etiqueta: `<script src="app.js" defer></script>`.

Tria la segona. És la més neta i la que faràs servir a la resta del curs.

## L'error típic

`document.getElementById("titol")` torna `null` perquè l'element encara no existeix. L'error a la consola és «Cannot read properties of null». No és que el codi estigui malament: és que s'executa massa aviat.

## On surt

- [[S04]]: primera connexió entre HTML i JavaScript.
- [[S06]]: manipulació del document.

## Comprova-ho

1. Posa el `script` al `<head>` sense `defer` i recarrega.
2. Hauries de veure: un error que diu `null`.
3. Afegeix `defer` i comprova que ara el text canvia.
