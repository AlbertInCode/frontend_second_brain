---
modul: [0485]
setmana: [2, 3, 5]
ra: [0485.RA3]
tipus: concepte
---

# Repetició

La repetició és l'estructura que executa un bloc de codi diverses vegades: `while` mentre es compleixi una condició, `for` un nombre conegut de vegades.

## Per a què serveix

Perquè repetir codi a mà és la manera més ràpida d'introduir errors. Si una acció s'ha de fer 20 vegades, s'escriu una vegada dins d'un bucle.

## Com es veu

```javascript
// while: no saps quantes voltes
let intents = 0;
while (intents < 3) {
  console.log("Intent " + intents);
  intents = intents + 1;
}

// for: saps quantes voltes
for (let i = 1; i <= 3; i++) {
  console.log("Volta " + i);
}
```

Els dos fan tres voltes. El `for` porta el comptador dins de la seva capçalera; el `while` el porta a fora.

## L'error típic

Oblidar de canviar la condició dins del bucle. Si `intents` no augmenta mai, el bucle no s'acaba mai i la pàgina es bloqueja. Sempre que escriguis un `while`, comprova quina línia fa que la condició arribi a ser falsa.

## On surt

- [[S02]]: bucles visuals amb Scratch.
- [[S03]]: `while` i `for` en Python.
- [[S05]]: `while` i `for` en JavaScript.

## Comprova-ho

1. Copia el `while` de dalt i treu la línia `intents = intents + 1;`.
2. Hauries de veure: la consola s'omple sense parar. Atura el navegador amb la creu o amb Escape.
3. Torna a posar la línia i comprova que ara s'atura a la tercera volta.
