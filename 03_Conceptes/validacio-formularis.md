---
modul: [0612]
setmana: [11, 13]
ra: [0612.RA5]
tipus: concepte
---

# Validació de formularis

Validar és comprovar que les dades compleixen les regles abans de fer-ne res. Es fa en dos nivells: el navegador i el teu codi.

## Per a què serveix

Perquè les dades dolentes sempre arriben. Si no les comproves, el problema apareix més tard i més lluny, on és més car d'arreglar.

## Com es veu

Nivell 1, el navegador, amb atributs:

```html
<input type="email" required>
<input type="number" min="18" max="99">
<input type="text" minlength="3" maxlength="20">
```

Nivell 2, el teu codi, quan les regles són més fines:

```javascript
function validarCorreu(correu) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(correu);
}

if (!validarCorreu(input.value)) {
  missatge.textContent = "El correu no és vàlid";
}
```

## L'error típic

Validar només amb atributs HTML i pensar que ja està. Els atributs es poden saltar des de les eines del navegador. La comprovació del teu codi és la que compta.

## Mostrar l'error

Un missatge d'error ha de dir què falta i on. «Error» no serveix. «El correu ha de tenir una @» sí. I ha d'anar a prop del camp, no en una alerta.

## On surt

- [[S11]]: validació amb expressions regulars.
- [[S13]]: formulari accessible amb persistència.

## Comprova-ho

1. Escriu a la consola `validarCorreu("prova")` amb la funció de dalt.
2. Hauries de veure: `false`.
3. Prova `validarCorreu("a@b.cat")` i comprova que dona `true`.
