# Luminescent Tales — web oficial

Web estática de **ImmerseCrafters**, publicada con GitHub Pages. Presenta el
RPG online, sus seis héroes con nombre por defecto y gestos, los cinco
pulsos del mundo con sus fortalezas y debilidades, y una sección de
eventos y novedades.

- Usuario de GitHub: **ImmerseCrafters**
- Repositorio: **LuminescentTales**
- Web: **https://immersecrafters.github.io/LuminescentTales/**
- Edición de eventos:
  **https://github.com/ImmerseCrafters/LuminescentTales/edit/main/data/eventos.json**

La edición es manual y se hace directamente en GitHub. Solo puede guardar
cambios quien tenga permiso de escritura en el repositorio.

## Editar eventos y novedades manualmente

Los eventos que aparecen en la web están en `data/eventos.json`.

1. Inicia sesión en GitHub con la cuenta **ImmerseCrafters**.
2. Abre el enlace directo de edición:
   **https://github.com/ImmerseCrafters/LuminescentTales/edit/main/data/eventos.json**
3. Si GitHub no abre directamente el editor, pulsa el icono del lápiz.
4. Cambia el título, la fecha y el texto entre comillas.
5. Pulsa **Commit changes** y confirma el guardado en la rama `main`.
6. Espera uno o dos minutos y recarga la web. Si todavía ves la versión
   anterior, cierra y vuelve a abrir la pestaña para evitar la copia guardada
   por el navegador.

### Añadir un evento nuevo

Copia un bloque completo, pégalo antes del evento anterior y separa ambos
bloques con una coma. Este es un ejemplo comentado para entender cada campo:

```jsonc
{
  "eventos": [
    {
      // Título que se verá en la web.
      "titulo": "Evento nuevo",

      // Fecha o texto corto que aparecerá sobre el título.
      "fecha": "20 de diciembre de 2026",

      // Descripción breve del evento o la novedad.
      "texto": "Texto que se verá en la web.",

      // true = visible en la web. false = oculto.
      "publicado": true
    }, // Esta coma separa un evento del siguiente.
    {
      "titulo": "La primera crónica está en camino",
      "fecha": "Próximamente",
      "texto": "Los eventos y novedades de Luminescent Tales aparecerán aquí.",
      "publicado": true
    }
  ]
}
```

> Importante: el ejemplo anterior lleva comentarios para explicarlo. No copies
> las líneas que empiezan por `//` dentro de `data/eventos.json`, porque ese
> archivo debe contener solo JSON válido.

La versión lista para copiar, sin comentarios, sería esta:

```json
{
  "eventos": [
    {
      "titulo": "Evento nuevo",
      "fecha": "20 de diciembre de 2026",
      "texto": "Texto que se verá en la web.",
      "publicado": true
    },
    {
      "titulo": "La primera crónica está en camino",
      "fecha": "Próximamente",
      "texto": "Los eventos y novedades de Luminescent Tales aparecerán aquí.",
      "publicado": true
    }
  ]
}
```

### Reglas rápidas para no romper el archivo

- No quites las comillas de `titulo`, `fecha` ni `texto`.
- Entre dos eventos debe haber una coma: primero `},` y después `{`.
- No pongas una coma después del último evento.
- `true` significa publicado y visible. `false` lo oculta de la web.
- Si un texto lleva comillas dentro, es mejor cambiarlas por «comillas
  españolas» para no cerrar el texto antes de tiempo.
- El evento que aparezca primero en la lista se mostrará primero en la web.

### Ocultar o borrar un evento

- Para ocultarlo sin borrarlo, cambia `"publicado": true` por
  `"publicado": false`.
- Para borrarlo, elimina su bloque completo, desde `{` hasta `}`, y revisa
  que las comas entre los eventos restantes queden correctas.

## Publicar la web desde cero

1. Crea el repositorio `LuminescentTales` en la cuenta **ImmerseCrafters**.
2. Descomprime el ZIP y sube **el contenido** a la rama `main`.
3. Comprueba que en la raíz del repositorio quedan `index.html`,
   `styles.css`, `app.js`, `README.md` y `.nojekyll`, junto a las carpetas
   `assets/` y `data/`.
4. En **Settings → Pages**, elige **Deploy from a branch**, rama `main` y
   carpeta `/ (root)`.
5. La web quedará publicada en
   **https://immersecrafters.github.io/LuminescentTales/**.

Si `index.html` queda dentro de una carpeta, la web no se verá en la dirección
principal. Debe estar en la raíz del repositorio.

## Qué contiene cada archivo

- `index.html`: textos principales y estructura de la página.
- `styles.css`: aspecto visual.
- `app.js`: personajes, gestos, pulsos, galería y carga de eventos.
- `galeria-media.js`: imágenes y vídeos de la galería incrustados como datos de
  texto, para poder publicarlos con la herramienta de subida disponible.
- `data/eventos.json`: eventos y novedades editables manualmente.
- `assets/`: carátula, imagen de los héroes y gestos de los personajes.
- `.nojekyll`: archivo vacío que indica a GitHub Pages que publique la web tal
  cual está.

## Crédito

**Luminescent Tales**, un RPG online de **ImmerseCrafters**.
