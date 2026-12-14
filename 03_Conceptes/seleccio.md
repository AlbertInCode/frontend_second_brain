---
modul: [0485]
setmana: [2, 3, 5]
ra: [0485.RA3]
tipus: concepte
---

# Selecció

La selecció és l'estructura que executa un tros de codi només si es compleix una condició: `if`, `else if`, `else`.

## Per a què serveix

Perquè un programa que sempre fa el mateix no és un programa: és una llista. La selecció és el primer moment en què el codi decideix.

## Com es veu

```javascript
let nota = 7;

if (nota >= 9) {
  console.log("Excel·lent");
} else if (nota >= 5) {
  console.log("Aprovat");
} else {
  console.log("Suspès");
}
```

Es llegeixen de dalt a baix. Quan una condició és certa, s'executa el seu bloc i s'ignoren tots els altres.

## L'error típic

Posar les condicions en l'ordre equivocat. Si poses primer `nota >= 5`, un 10 també entra allà i mai arriba a «Excel·lent». Comença sempre per la condició més restrictiva.

## On surt

- [[S02]]: decisions en pseudocodi.
- [[S03]]: `if` i `else` en Python.
- [[S05]]: `if` i `else` en JavaScript.

## Comprova-ho

1. Canvia `nota` per 3 i torna a executar.
2. Hauries de veure: «Suspès».
3. Ara canvia l'ordre: posa `nota >= 5` primer i prova amb 10. Hauries de veure l'error: diu «Aprovat» a un 10.
