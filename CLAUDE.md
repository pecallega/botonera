# Botonera al aire · guía para Claude (leer antes de tocar nada)

Repo: https://github.com/pecallega/botonera · Publicada en https://pecallega.github.io/botonera/ · rama única de publicación: `main`.
Dueño: Pablo (Argentina, operador de radio, escribe en español, **tiene poca vista**: letras grandes, buen contraste, nada diminuto). Responder siempre en español.

## Qué es
Botonera de sonidos para radio **en el aire**: un error o un cambio raro en pleno programa es grave. Todo lo que se toca tiene que ser estable y previsible.
- `index.html`: toda la app en UN solo archivo (HTML + CSS + JS). Hay dos bloques `<style>`; el CSS nuevo va en el **segundo** `</style>`.
- `ayuda.html`: manual de usuario + F.A.Q. (secciones y `<details>`).
- `botonera-helper.py` (descargas, búsqueda, karaoke IA, servidor): **NO está en el repo**, corre en las PCs de Pablo. No se toca desde acá.
- Carpetas `fonts/`, `audios/`, `cortinas/`, `mensajes/`, `logo.png`: recursos. Tipografías Satoshi y variable `--f-ttl` para títulos.

## Reparto de conversaciones
- **Conversación de ESTÉTICA/diseño**: cambia solo aspecto (CSS, colores, tamaños, espaciados, íconos, jerarquía visual). Trabaja en una rama (`diseno`), **nunca sube a `main`**, y entrega `index.html` + `ayuda.html` juntos.
- **Conversación de BACK END/subidas**: helper, servidor, Spotify/YouTube, lógica, pruebas y publicación. Integra las ramas de diseño, corre la batería de pruebas y sube a `main`.
- No editar el mismo `index.html` en dos conversaciones a la vez: se pisan. Un cambio a la vez.

## Reglas fijas
1. **Subir a GitHub solo cuando Pablo dice "subilo"** (una señal automática o "ok" no es permiso). Flujo: `git checkout main && git merge --ff-only <rama> && git fetch && git pull --rebase origin main && git push origin HEAD:main`.
2. **Cada entrega sube la versión**: pie de `index.html` (`title="Versión 2.XX · fecha"` y `<span class="ver">v2.XX</span>`) y encabezado de `ayuda.html` ("Ayuda para la versión 2.XX · fecha").
3. **Todo cambio visible o de comportamiento actualiza manual y F.A.Q. (`ayuda.html`) en la misma versión.** Se entregan siempre los dos archivos juntos.
4. **Cada respuesta termina con el pie de versión** en título grande y negrita, con la hora del último cambio (hora de Buenos Aires):
   `# — Botonera al aire · versión actual: **vX.XX** (fecha) · último cambio: DD/MM HH:MM hs`
   La hora cambia solo cuando hay un cambio nuevo.
5. **Nunca escribir ni repetir secretos**: token del helper (`token.txt`), token del túnel de Cloudflare, Client ID/Secret de Spotify. Si Pablo los pega en el chat, no repetirlos.
6. Commits terminan con:
   `Co-Authored-By: Claude <noreply@anthropic.com>` (poner el modelo que corresponda) y el enlace de sesión si lo hay.
7. Spotify es de uso personal según sus términos: no es para emitir al aire. Se recuerda si Pablo lo plantea.

## Cuidados al tocar el diseño (aprendidos a los golpes)
- **No renombrar ni borrar `id` ni clases que use el JS** (la app los busca con `$("id")`). Si hay duda, buscar el id en el script antes de cambiarlo.
- **Los textos visibles están en español y se traducen al inglés con un diccionario (`I18_DIC`) que usa el texto en español como clave.** Si cambiás una frase visible, hay que cambiarla también en el diccionario o se pierde la traducción.
- Especificidad de CSS: reglas como `.lk button{padding…}` aplastan lo que pongas encima (los logos del buscador quedaron como puntitos). Usar selectores más específicos o `!important` con criterio y probar.
- Hay un "modo liviano" (`litepc`) que apaga desenfoques (`backdrop-filter`) en PCs: el diseño no debe depender de ellos.
- Pantalla de trabajo en el aire: **1366×768** (a veces ~1425/1440). También verificar 1280×720, 1024, 900 y celular (360 px). **Sin barra de desplazamiento horizontal** en ninguno.
- Mantener contraste alto y objetivos táctiles/clic grandes. Los controles críticos (play/stop/fader) no se achican ni se mueven de lugar sin avisar.
- Menús y paneles flotantes siguen UNA regla (v2.94): uno a la vez, Esc cierra el de arriba y devuelve el foco, clic afuera cierra (también sobre el reproductor), no se salen de la pantalla. Un panel nuevo debe respetarla.
- Insertar CSS en el segundo `</style>` (no con `rindex`).

## Pruebas mínimas antes de entregar
- El JS carga sin errores en consola (abrir la página y mirar la consola; los `ERR_TUNNEL_CONNECTION_FAILED` de Spotify/YouTube dentro del entorno de pruebas son esperados).
- Revisar visualmente a 1366×768, 1280×720, 1024 y 360 px, con audios cargados, con el panel Helper abierto y con un video en el monitor.
- Sin desbordes horizontales; ids sin duplicar; `<details>`, `<ul>`, `<li>` balanceados en `ayuda.html`.
- La batería completa de regresión la corre la conversación de back end antes de subir.
