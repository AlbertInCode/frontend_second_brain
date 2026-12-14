---
modul: [0612]
setmana: [7, 10]
ra: [0612.RA5]
tipus: concepte
---

# Escoltar esdeveniments

Escoltar un esdeveniment és dir-li al navegador: quan passi això en aquest element, executa aquesta funció. Es fa amb `addEventListener`.

## Per a què serveix

Perquè és la manera correcta de connectar HTML i JavaScript. L'alternativa (`onclick` a l'HTML) barreja estructura i comportament i no permet escoltar el mateix esdeveniment des de dos llocs.

## Com es veu

```html
<button id="boto">Compta</button>
<p id="resultat">0</p>

<script>
  let comptador = 0;
  let boto = document.querySelector("#boto");
  let resultat = document.querySelector("#resultat");

  boto.addEventListener("click", () => {
    comptador = comptador + 1;
    resultat.textContent = comptador;
  });
</script>
```

La funció de dins s'anomena *listener*. S'executa cada vegada que passa l'esdeveniment, no una sola vegada.

## L'error típic

Escriure la crida en lloc de la funció:

```javascript
boto.addEventListener("click", compta());  // malament: s'executa ara
boto.addEventListener("click", compta);    // bé: s'executa al clic
```

Amb parèntesis executes la funció immediatament i passes el resultat. Sense parèntesis passes la funció.

## On surt

- [[S07]]: el projecte de Halloween.
- [[S10]]: diversos listeners i delegació.

## Comprova-ho

1. Crea el botó i el paràgraf de dalt i prem el botó tres vegades.
2. Hauries de veure: `3` al paràgraf.
3. Canvia `() => {...}` per `compta()` i comprova que el número puja sol en carregar la pàgina. Ja saps per què.
