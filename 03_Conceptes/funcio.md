---
modul: [0485, 0612]
setmana: [3, 5]
ra: [0485.RA3, 0612.RA4]
tipus: concepte
---

# Funció

Una funció és un tros de codi amb nom que pots executar quan vulguis, tantes vegades com vulguis.

## Per a què serveix

Perquè dona nom a una idea. `calcularDescompte()` diu més que vuit línies d'operacions. I si la idea canvia, la canvies en un lloc.

## Com es veu

```javascript
function saludar(nom) {
  return "Hola, " + nom;
}

console.log(saludar("Albert")); // Hola, Albert
console.log(saludar("Marta"));  // Hola, Marta
```

Es defineix una vegada i s'executa dues. Les línies de dins no es fan fins que escrius el nom amb parèntesis.

## L'error típic

Confondre definir amb executar. Escriure `saludar;` no fa res: et diu que existeix una funció, però no la crida. Calen els parèntesis: `saludar("Albert")`.

## On surt

- [[S03]]: `def` en Python.
- [[S05]]: funcions en JavaScript.

## Comprova-ho

1. Escriu a la consola `saludar;` i després `saludar("tu")`.
2. Hauries de veure: la primera et descriu la funció, la segona et saluda.
3. Canvia el codi de la funció perquè digui «Bon dia» i comprova que els dos llocs on la crides han canviat alhora.
