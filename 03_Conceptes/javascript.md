---
modul: [0612]
setmana: [4, 5]
ra: [0612.RA1, 0612.RA2]
tipus: concepte
---

# JavaScript

JavaScript és el llenguatge que s'executa dins del navegador. Amb ell el document deixa de ser estàtic.

## Per a què serveix

Perquè és l'únic llenguatge que tots els navegadors executen sense instal·lar res. Si escrius una pàgina web, aquest és el llenguatge del costat del client.

## Com es veu

```html
<!DOCTYPE html>
<html lang="ca">
  <body>
    <h1>Prova</h1>
    <script>
      console.log("Hola des del navegador");
    </script>
  </body>
</html>
```

L'etiqueta `script` és la porta d'entrada. Quan el navegador arriba a aquella línia, executa el codi.

## L'error típic

Confondre el codi que s'executa al servidor amb el que s'executa al client. El de JavaScript el pot llegir qualsevol: és al seu ordinador. No hi posis contrasenyes ni claus.

## On surt

- [[S04]]: primera execució al navegador.
- [[S05]]: decisions, bucles i funcions.

## Comprova-ho

1. Crea un fitxer `prova.html` amb el codi de dalt i obre'l amb el navegador.
2. Obre les eines de desenvolupament (F12) i ves a la consola.
3. Hauries de veure: `Hola des del navegador`. La pàgina no mostra res: el missatge surt a la consola.
