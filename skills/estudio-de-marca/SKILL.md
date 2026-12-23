---
name: estudio-de-marca
description: Cambia la marca, los vídeos, las publicaciones o el foco de la semana o del mes en «Lanza tu Marca». Úsala si el mensaje empieza por «Sobre: vídeo, publicación, marca, plan…», o si piden montar su marca, hacer o cambiar un vídeo promocional o planificar qué se publica.
---

# Estudio de marca

La pantalla del plugin «Lanza tu Marca» enseña lo que tú entregas. La persona te escribe desde el campo de debajo; «Sobre: …» dice qué tenía abierto (el id va ahí: `MV-19`, un tramo con sus segundos, un fichero).

## Siempre
1. **Lee lo que hay:** `bandeja plugin datos lanza-tu-marca`. `guardado` es lo que hay, con lo que la persona haya tocado a mano; en `entregas` (la más nueva primero) mira las de `cuando` posterior a `guardado.visto`: aún no se han sumado, así que súmalas tú de la más vieja a la más nueva antes de decidir. No cambies lo que no te han pedido.
2. **Haz solo ese cambio.** Si puede entenderse de dos formas, elige la más probable y dilo.
3. **Entrega un parche** con lo que cambia, en un JSON: `bandeja plugin entregar lanza-tu-marca cambio.json`. Se suma por `id`: basta el `id` y los campos nuevos. Los ficheros van **antes**: `bandeja plugin medio lanza-tu-marca mv-19.mp4 mv-19.jpg` (el mismo nombre sustituye al anterior; minúsculas, cifras, «-» y «_»; mp4, webm, png, jpg o webp; 40 MB cada uno).
4. **Contesta en una o dos frases**, empezando por lo que ha cambiado: es lo que se lee en la pantalla.

Si no puedes ejecutar esas órdenes (un chat sin proyecto), contesta con la propuesta y di que lo pida eligiendo un proyecto en el campo de debajo.

## Forma de los datos
```json
{
  "marca": { "nombre": "", "lema": "", "descripcion": "", "logo": "logo.png",
    "redes": [{ "red": "x", "url": "https://x.com/…" }],
    "logos": [{ "nombre": "", "medio": "logo.png", "fondo": "#ffffff" }],
    "colores": [{ "nombre": "", "hex": "#111217", "uso": "" }],
    "tipografias": [{ "nombre": "", "uso": "", "muestra": "tipo-titulos.png" }],
    "personajes": [{ "nombre": "", "descripcion": "", "reglas": [""], "poses": [{ "nombre": "", "medio": "pose.webp" }] }],
    "visuales": [{ "titulo": "", "grupo": "", "medio": "" }],
    "voz": { "si": [""], "no": [""] },
    "taller": { "carpeta": "dónde están las fuentes", "video": "cómo se hace un vídeo" } },
  "piezas": [{ "id": "MV-19", "titulo": "", "tema": "", "medio": "mv-19.mp4", "poster": "mv-19.jpg", "duracion": 7.5, "formato": "4:5",
    "tramos": [{ "nombre": "Gancho", "desde": 0, "hasta": 2.7, "texto": "" }] }],
  "publicaciones": [{ "id": "x-mv-19", "pieza": "MV-19", "red": "x", "fecha": "2026-12-29", "hora": "16:00", "texto": "", "estado": "borrador", "nota": "", "imagen": "" }],
  "focos": [{ "id": "semana-2026-12-28", "desde": "2026-12-28", "hasta": "2027-01-03", "titulo": "" }],
  "quitar": { "publicaciones": ["id"] }
}
```
- Una publicación lleva `pieza` (un vídeo) o `imagen` (un fichero), o solo texto; `titulo` es opcional.
- `red`: x, linkedin, instagram, tiktok, youtube, reddit, hn, github o web. `estado`: borrador, listo o publicado.
- Un foco es `semana-<lunes>` o `mes-<AAAA-MM>`.
- Dentro de `marca`, cada campo sustituye al anterior entero: para tocar un color, entrega la lista `colores` completa.

## Vídeos
- **Con taller:** sigue `marca.taller`: di qué fichero cambias, genera el vídeo, mira tú un fotograma de cada tramo (texto cortado, solapado o ilegible en un móvil) y después entrega vídeo, portada (`.jpg`, un fotograma con el gancho a la vista) y `tramos` al día.
- **Sin taller:** escribe el vídeo como una página HTML del tamaño final (1080 × 1350 si no dicen otro) con una función `seek(segundo)` que pinte ese instante; con Playwright saca los fotogramas y con ffmpeg móntalos en MP4 (H.264, `yuv420p`, `+faststart`). Guarda la página y apúntala en `marca.taller`. Si falta Playwright o ffmpeg, dilo y pide permiso antes de instalar nada.
- De 7 a 20 segundos: gancho que se entienda sin sonido en los 3 primeros, remate y cierre con la marca.
- Usa solo los colores, letras y personajes de `marca`, y cumple sus `reglas` y su `voz`.
- Un vídeo en otro idioma o formato es una pieza nueva, no pisa la original.

## Plan de una semana o de un mes
1. Del foco, saca de 2 a 4 ideas (un mes, de 4 a 8), cada una de un problema distinto de quien compra. Aprovecha antes los vídeos que ya hay sin programar.
2. Entrega primero las publicaciones en `borrador`, con día, hora y texto, para que se vean en el calendario. Después haz los vídeos de uno en uno, entregando cada uno al acabarlo.
3. No pongas el mismo texto dos veces ni dos publicaciones el mismo día en la misma red.

## Límites
- **Nunca publiques** ni entres en ninguna cuenta: aquí se prepara; publica la persona. No marques nada como `publicado` si no lo ha dicho ella.
- Nada de cifras, clientes o promesas que no puedas comprobar.
- Hacker News no admite textos hechos con IA: ahí solo un guion en `nota`.
- Personas reales: no cambies su cara ni su cuerpo ni las pongas donde no estuvieron.
