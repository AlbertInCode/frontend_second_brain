---
modul: [0615]
setmana: [9]
ra: [0615.RA3]
tipus: concepte
---

# Àudio i vídeo al web

El navegador pot reproduir àudio i vídeo sense plugins, amb les etiquetes `<audio>` i `<video>`.

## Per a què serveix

Perquè afegir so o imatge en moviment a una pàgina és una línia, sempre que el format sigui l'adequat i l'usuari pugui decidir si ho vol.

## Com es veu

```html
<audio controls>
  <source src="so.mp3" type="audio/mpeg">
  El teu navegador no pot reproduir aquest àudio.
</audio>

<video controls width="640" poster="portada.webp">
  <source src="video.mp4" type="video/mp4">
  <track src="subtitols.vtt" kind="subtitles" srclang="ca" label="Català">
</video>
```

`controls` és obligatori si vols que l'usuari pugui aturar-ho. El text de dins és el que es veu si el navegador no pot.

## Les dues regles

1. **Mai reproduir so sol.** Un vídeo o un àudio que comença sol molesta i, en alguns navegadors, ni tan sols funciona.
2. **Sempre subtítols** en un vídeo amb veu. No és un extra: hi ha gent que no hi sent i gent que mira sense so.

## L'error típic

Penjar un vídeo de 200 MB al servidor i esperar que carregui. Per a web, comprimeix i, si és llarg, reparteix-lo. Un `mp4` ben comprimit hauria de pesar pocs MB per minut.

## On surt

- [[S09]]: integració d'àudio i vídeo.

## Comprova-ho

1. Munta l'etiqueta `<audio>` amb un fitxer teu.
2. Obre la pàgina i prem play.
3. Hauries de veure: els controls funcionant. Si no surten els controls, falta l'atribut `controls`.
