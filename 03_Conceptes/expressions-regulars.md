---
modul: [0612]
setmana: [11, 13]
ra: [0612.RA5, 0612.RA7]
tipus: concepte
---

# Expressions regulars

Una expressió regular és un patró de text. Serveix per comprovar si un text hi encaixa o per trobar-ne les parts.

## Per a què serveix

Perquè validar a mà un codi postal, un telèfon o un correu és una llista de condicions interminable. El patró ho fa en una línia.

## Com es veu

```javascript
let patro = /\d{5}/;              // cinc dígits seguits

patro.test("08001");              // true
patro.test("0800");               // false
patro.test("cp 08001 bcn");       // true (el troba a dins)

let coincidencia = "cp 08001".match(/\d{5}/);
console.log(coincidencia[0]);     // "08001"
```

Peces bàsiques:

| Peça | Vol dir |
|---|---|
| `\d` | un dígit |
| `\w` | una lletra, un dígit o `_` |
| `\s` | un espai |
| `+` | una o més vegades |
| `*` | zero o més vegades |
| `{5}` | exactament cinc vegades |
| `^` | començament del text |
| `$` | final del text |

## L'error típic

`patro.test("cp 08001")` dona `true` perquè el patró es troba a dins. Si vols que tot el text sigui exactament cinc dígits, has de tancar el patró: `/^\d{5}$/`.

## On surt

- [[S11]]: validació de formularis amb expressions regulars.
- [[S13]]: comprovacions abans de desar dades.

## Comprova-ho

1. A la consola escriu `/^\d{5}$/.test("08001")`.
2. Hauries de veure: `true`.
3. Escriu `/^\d{5}$/.test("cp 08001")` i comprova que dona `false`. La diferència són `^` i `$`.
