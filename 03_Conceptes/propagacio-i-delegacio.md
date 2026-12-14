---
modul: [0612]
setmana: [10]
ra: [0612.RA5]
tipus: concepte
---

# Propagació i delegació

Un esdeveniment no es queda a l'element on passa: puja pels seus pares. Això s'anomena propagació. La delegació és aprofitar-ho per escoltar des d'un sol pare.

## Per a què serveix

Perquè si tens 50 botons no vols 50 listeners. En poses un al contenidor i mires quin fill ha rebut el clic.

## Com es veu

```html
<ul id="llista">
  <li>Un</li>
  <li>Dos</li>
</ul>

<script>
  document.querySelector("#llista").addEventListener("click", (event) => {
    if (event.target.tagName === "LI") {
      console.log("Has clicat:", event.target.textContent);
    }
  });
</script>
```

Un sol listener al `<ul>`. Funciona també amb els `<li>` que afegeixis després, i això és el gran avantatge.

## L'error típic

Escoltar als fills i oblidar-se dels elements nous. Si crees un `<li>` amb JavaScript i el listener estava posat a cada `<li>` vell, el nou no respon. Amb delegació, sí.

## Aturar la propagació

`event.stopPropagation()` atura la pujada. Fes-lo servir poc: normalment trenca comportaments que no veus.

## On surt

- [[S10]]: esdeveniments avançats.

## Comprova-ho

1. Munta la llista de dalt i prem «Dos».
2. Hauries de veure: «Has clicat: Dos».
3. Afegeix un `<li>` nou des de la consola amb `createElement` i prem-lo. Hauries de veure que també respon.
