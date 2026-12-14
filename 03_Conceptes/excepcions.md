---
modul: [0485]
setmana: [3]
ra: [0485.RA3]
tipus: concepte
---

# Excepcions

Una excepció és un error que el programa pot capturar i tractar sense morir. Es fa amb `try` i `catch` (o `try` i `except` en Python).

## Per a què serveix

Perquè hi ha errors que no pots evitar: un fitxer que no existeix, un text on esperaves un número, una xarxa que cau. El que sí que pots decidir és què fa el programa quan passa.

## Com es veu

```javascript
try {
  let edat = Number("hola");
  if (isNaN(edat)) {
    throw new Error("L'edat no és un número");
  }
  console.log("Edat:", edat);
} catch (error) {
  console.log("No s'ha pogut llegir l'edat:", error.message);
}
```

Sense `try`, el programa s'atura. Amb `try`, segueix i t'informa.

## L'error típic

Capturar-ho tot i no fer res:

```javascript
try { risc(); } catch (e) {}
```

Això amaga el problema. Un `catch` ha de fer o registrar alguna cosa.

## On surt

- [[S03]]: gestió d'errors en Python.

## Comprova-ho

1. Treu el `try` i el `catch` del codi de dalt i canvia `"hola"` per un text qualsevol.
2. Hauries de veure: el programa s'atura amb un error i la resta de codi no s'executa.
3. Torna a posar el `try` i comprova que ara el missatge surt i el programa continua.
