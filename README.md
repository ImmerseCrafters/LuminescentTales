# Luminescent Tales — web oficial

Web estática de ImmerseCrafters, lista para GitHub Pages. Presenta el RPG online, sus seis héroes con nombre por defecto y gestos, las cinco naturalezas del mundo con fortalezas y debilidades, y una sección de eventos editable.

Usuario de GitHub: **ImmerseCrafters**. Repositorio: **LuminescentTales**.

## Publicar en GitHub Pages

1. Entra en GitHub con la cuenta **ImmerseCrafters** y crea un repositorio llamado `LuminescentTales`, con ese nombre exacto.
2. Sube todo el contenido de esta carpeta a la rama `main` del repositorio.
3. En el repositorio, entra en **Settings → Pages** y elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
4. GitHub publicará la web en **https://immersecrafters.github.io/LuminescentTales/**.
   - El panel de edición quedará en **https://immersecrafters.github.io/LuminescentTales/admin/**.

## Editar eventos desde la propia página

La carpeta `admin/` contiene Decap CMS, ya configurado para el repositorio `ImmerseCrafters/LuminescentTales`. Al entrar en el panel podrás iniciar sesión con GitHub y editar los eventos sin tocar código. Cada guardado crea un commit en el repositorio y GitHub Pages republica la web.

Solo puede editar quien tenga permiso de escritura en el repositorio. Si el repositorio es solo de ImmerseCrafters, solo editas tú.

### Puesta en marcha del acceso OAuth

GitHub Pages no ofrece inicio de sesión OAuth por sí solo, así que Decap CMS necesita un pequeño servicio de autenticación gratuito. Se configura una sola vez:

1. Despliega un OAuth proxy para Decap CMS, por ejemplo en Cloudflare Workers o Netlify, siguiendo la guía oficial de Decap CMS para el backend de GitHub.
2. En GitHub, con la cuenta ImmerseCrafters, crea una OAuth App en **Settings → Developer settings → OAuth Apps**:
   - **Homepage URL:** `https://immersecrafters.github.io/LuminescentTales/`
   - **Authorization callback URL:** la que indique el servicio OAuth que despliegues (normalmente termina en `/callback`).
3. En el servicio OAuth, guarda el Client ID y el Client Secret de esa OAuth App como variables secretas. Nunca pongas el Client Secret en el repositorio.
4. En `admin/config.yml`, descomenta `base_url` y `auth_endpoint` y pon la URL de tu servicio OAuth.
5. Entra en **https://immersecrafters.github.io/LuminescentTales/admin/**, inicia sesión con la cuenta ImmerseCrafters y edita los eventos.

Sin ese servicio OAuth, la web pública funciona igual; lo único que no funcionará todavía es el inicio de sesión del panel.

## Contenido editable

- Eventos y novedades: `data/eventos.json`, editable desde `/admin/`.
- Textos y personajes: `index.html` y `app.js`.
- Imágenes: `assets/`.
