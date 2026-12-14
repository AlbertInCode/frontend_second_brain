---
modul: [0615]
setmana: [12]
ra: [0615.RA2]
tipus: concepte
---

# Frameworks CSS: Tailwind i Bootstrap

Són llibreries de CSS ja fetes. Bootstrap dona components (botons, targetes, menús). Tailwind dona classes d'utilitat que es combinen.

## Per a què serveix

Perquè no has de reinventar un botó o una graella. El preu és que el teu HTML s'omple de classes i has d'acceptar les decisions d'un altre.

## Com es veu

Bootstrap:

```html
<button class="btn btn-primary">Enviar</button>
```

Tailwind:

```html
<button class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
  Enviar
</button>
```

Bootstrap et dona la peça feta. Tailwind et dona les peces petites i tu les combines.

## Quin tries

**Tria Bootstrap** si has de fer una interfície estàndard ràpid i no vols decidir res. **Tria Tailwind** si tens una guia d'estil pròpia i vols aplicar-la sense escriure CSS a part.

Per a aquest curs: Tailwind a la pràctica de la setmana 12, perquè lliga amb la guia d'estil que ja tens de la setmana 3.

## L'error típic

Barrejar els dos al mateix projecte. Els estils de Bootstrap guanyen o perden de manera imprevisible i acaben sortint botons amb dues mides diferents. Un projecte, un framework.

## On surt

- [[S12]]: maquetació amb utilitats i components.

## Comprova-ho

1. Munta el botó de Tailwind de dalt.
2. Canvia `bg-blue-600` per `bg-red-600`.
3. Hauries de veure: el color canvia només amb una classe, sense escriure CSS.
