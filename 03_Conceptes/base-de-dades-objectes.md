---
modul: [0485]
setmana: [13]
ra: [0485.RA8, 0485.RA9]
tipus: concepte
---

# Base de dades orientada a objectes

Una base de dades orientada a objectes desa objectes sencers, amb les seves propietats, i no files amb columnes.

## Per a què serveix

Perquè al navegador no tens un servidor amb taules. Tens `IndexedDB`, que desa objectes i els recupera per clau. A la setmana 13 veuràs la idea i faràs servir `localStorage`; la diferència és que `localStorage` només desa text.

## Com es veu

La idea, sense instal·lar res:

```javascript
let alumne = { nom: "Marta", nota: 8, moduls: ["0485", "0612"] };

// Desar: l'objecte es converteix a text perquè el magatzem és de text
localStorage.setItem("alumne", JSON.stringify(alumne));

// Recuperar: el text es torna a convertir en objecte
let recuperat = JSON.parse(localStorage.getItem("alumne"));
console.log(recuperat.moduls[0]);   // "0485"
```

Una base de dades d'objectes fa aquesta feina per tu i a més et deixa buscar per propietats.

## L'error típic

Pensar que `localStorage` és una base de dades. No ho és: no té consultes, no té integritat i és lenta amb molts registres. Per a unes quantes preferències va bé; per a milers de ressenyes, no.

## On surt

- [[S13]]: nocions de base de dades d'objectes i emmagatzematge al client.

## Comprova-ho

1. A la consola, desa l'objecte de dalt i recarrega la pàgina.
2. Escriu `localStorage.getItem("alumne")`.
3. Hauries de veure: el contingut com a text, entre cometes. Si escrius `JSON.parse(...)` al voltant, torna a ser un objecte i ja pots fer `recuperat.moduls`.
