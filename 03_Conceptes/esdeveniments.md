---
modul: [0612]
setmana: [7, 10]
ra: [0612.RA5]
tipus: concepte
---

# Esdeveniment

Un esdeveniment és una cosa que passa al navegador: un clic, una tecla, un formulari enviat, la pàgina carregada.

## Per a què serveix

Perquè una aplicació és un programa que espera. Sense esdeveniments, el codi s'executa una vegada i s'acaba; amb esdeveniments, respon.

## Com es veu

Els més freqüents:

| Esdeveniment | Quan passa |
|---|---|
| `click` | L'usuari fa clic en un element |
| `input` | L'usuari escriu en un camp |
| `submit` | S'envia un formulari |
| `keydown` | Es prem una tecla |
| `DOMContentLoaded` | El document s'ha carregat |

```javascript
document.addEventListener("keydown", (event) => {
  console.log("Has premut:", event.key);
});
```

## L'error típic

Escoltar l'esdeveniment equivocat. `change` només s'activa quan el camp perd el focus; `input` s'activa a cada tecla. Per validar mentre s'escriu, `input`. Per saber el valor final, `change`.

## On surt

- [[S07]]: el projecte de Halloween reacciona a tecles i al ratolí.
- [[S10]]: esdeveniments avançats i delegació.

## Comprova-ho

1. Enganxa el codi de dalt a la consola.
2. Prem tres tecles diferents.
3. Hauries de veure: tres missatges amb la tecla que has premut.
