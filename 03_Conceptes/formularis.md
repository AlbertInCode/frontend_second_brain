---
modul: [0612]
setmana: [11, 13]
ra: [0612.RA5]
tipus: concepte
---

# Formularis

Un formulari és la manera estàndard de recollir dades de l'usuari. Els camps són dins d'un `<form>` i s'envien amb un `submit`.

## Per a què serveix

Perquè no has d'inventar com es demana un nom o un correu. El navegador ja ho sap fer, i a més dona teclat adequat al mòbil.

## Com es veu

```html
<form id="alta">
  <label for="correu">Correu</label>
  <input id="correu" name="correu" type="email" required>

  <label for="edat">Edat</label>
  <input id="edat" name="edat" type="number" min="18">

  <button type="submit">Enviar</button>
</form>
```

Cada camp té un `name` (el nom amb què viatja la dada), un `type` (el tipus) i un `label` associat per `for`.

## Aturar l'enviament

Un `<form>` recarrega la pàgina quan s'envia. Quan vols gestionar-lo amb JavaScript, has d'aturar-ho:

```javascript
document.querySelector("#alta").addEventListener("submit", (event) => {
  event.preventDefault();
  // aquí llegeixes i comproves les dades
});
```

Sense `preventDefault()`, la pàgina es recarrega i perds tot el que havies fet.

## L'error típic

Llegir els camps amb `document.querySelector("#correu")` una vegada i desar l'element. L'element està bé, però el valor canvia: llegeix `.value` cada vegada que el necessitis.

## On surt

- [[S11]]: formularis i validació amb expressions regulars.
- [[S13]]: formularis accessibles que desen dades.

## Comprova-ho

1. Munta el formulari de dalt i escriu alguna cosa als camps.
2. A la consola, escriu `document.querySelector("#correu").value`.
3. Hauries de veure: el text que has escrit.
