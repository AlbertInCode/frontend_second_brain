---
modul: [0615]
setmana: [3]
ra: [0615.RA1]
tipus: concepte
---

# Wireframe de flux

Un wireframe de pantalla solta diu què hi ha. Un wireframe de flux diu **com es passa d'una pantalla a la següent** per aconseguir un objectiu. Es dibuixa abans del CSS i en paper.

## Què hi va

- Pantalles o passos numerats: 1, 2, 3.
- Una fletxa per cada pas, amb la condició escrita: «si el correu és vàlid».
- Els tres camins: **camí feliç** (tot va bé), **branca d'error** (una dada no és bona) i **estat buit** (encara no hi ha res).
- On l'usuari pot tornar enrere.

## Com es veu

```text
[1 Entrada] --dades vàlides--> [2 Resum] --confirmar--> [3 Fet]
     ^                              |
     +---- dades dolentes: error ---+
```

Cada pantalla és una caixa amb les zones principals, sense colors ni imatges. Les fletxes distingeixen flux de pantalla solta.

## Baixa i alta fidelitat

- **Baixa fidelitat:** paper, caixes i text ratllat. Serveix per discutir el recorregut en cinc minuts.
- **Alta fidelitat:** colors, tipografia i dades reals. Serveix quan el recorregut ja està decidit.

No passis a alta fidelitat fins que algú altre pugui seguir el flux sense preguntar-te res.

## L'error típic

Dibuixar només la pantalla final i oblidar els passos i el camí d'error. Si l'usuari s'equivoca, ha de saber on torna.

## On surt

- [[S03]]: primer flux.
- [[E03]]: flux de la compra amb branca d'error.
- [[wireframe]]: la pantalla solta.

## Comprova-ho

1. Dibuixa un flux de tres pantalles i una branca d'error.
2. Dona'l a un company i pregunta-li què passa si una dada és dolenta.
3. Hauries de veure: assenyala la fletxa de tornada sense dubtar. Si pregunta, falta una condició escrita.
