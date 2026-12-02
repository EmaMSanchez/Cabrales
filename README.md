# Cabrales · Home V2

Home de Café Cabrales, basada en el mock y el storyboard entregados. Astro renderiza los textos, productos y enlaces como HTML. GSAP ScrollTrigger sincroniza un solo video con el scroll, sin hidratar la página con React.

## Arrancar en local

Usá Node.js 24.14 o superior.

```sh
npm ci
npm run dev
```

La home se abre en `http://localhost:4321/`. Para trabajar con el Visual Editor, usá `npm run dev:editor` en lugar de `npm run dev`: la URL pasa a ser `https://localhost:4321/cabrales-home-v2/`. El modo editor usa mkcert; abrí primero la dirección en el navegador para comprobar que confía en el certificado local. Si el puerto 4321 está ocupado, Astro indica el puerto elegido en la terminal.

## Storyblok

La [guía de instalación y diagnóstico](docs/storyblok-sdk.html) se puede abrir en el navegador e imprimir a PDF.

Este repositorio incluye `@storyblok/astro` 11 para el Visual Editor y `@storyblok/api-client` para la lectura desde el servidor. Usá `npm ci` en Cabrales. En un proyecto nuevo, instalá ambos con `npm install @storyblok/astro@11 @storyblok/api-client@0.14.0`. [Documentación oficial](https://www.storyblok.com/docs/packages/storyblok-astro).

La ruta pública `/` y la de vista previa `/cabrales-home-v2/` leen **únicamente** la Story `cabrales-home-v2`. La Story existe en el Space de referencia (región `eu`). El frontend funciona con contenido local cuando no encuentra el bloque de Cabrales, no hay token o la API no responde.

La Story puede usar el tipo **Cabrales · Home V2** directamente o contener un bloque `cabrales-home-v2` dentro de `body` (por ejemplo, en `default-page`). Cargá `scenes`, `products`, menú, pie y SEO **dentro** del bloque de Cabrales: una escena o tarjeta suelta al mismo nivel en `body` no reemplaza el respaldo.

1. Completá `.env` a partir de `.env.example`, conservando los secretos solo en tu entorno. `STORYBLOK_PREVIEW_TOKEN` se usa para leer borradores; `STORYBLOK_SPACE_ID` identifica el Space del Visual Editor. Verificá la conexión con `npm run cms:check`.
2. Ejecutá `npm run cms:check -- --publicado` con el token Public del mismo Space para verificar la versión publicada. Ambos chequeos reconocen el bloque en Body y, si configuraste `STORYBLOK_SPACE_ID`, verifican el Space. En el Space actual usá la Story y los bloques existentes; no hace falta provisionar ni cambiar el tipo `Default Page`.
3. En **Settings → Visual Editor**, agregá `https://localhost:4321/` como entorno **adicional** para desarrollo. En el borrador elegí ese entorno. El slug ya coincide con la ruta; si la Story tiene un Real path distinto, ajustá **solo ese borrador** a `/cabrales-home-v2/`. No reemplaces la URL global que usa el otro proyecto.
4. Cargá los MP4 optimizados en `video_desktop` y `video_mobile`, o dejá vacíos esos campos para usar las versiones locales. Los videos en Storyblok necesitan un Space habilitado para ese tipo de asset; también podés usar un CDN HTTPS que sirva MP4 con solicitudes `Range`. Los pósters, las fotos, el logo, los textos y los enlaces se pueden configurar en los campos correspondientes. Al guardar, el editor recarga la vista en modo estático para que todas las escenas sean seleccionables. Probá el recorrido con scroll en la home abierta fuera del Visual Editor.

El token Preview y una firma vigente habilitan el iframe del Visual Editor. No se envía ningún token a la página. Fuera del editor, el iframe está bloqueado y producción consulta `published` con `STORYBLOK_PUBLIC_TOKEN`. El cliente sigue el `301` de caché solo si el destino conserva el dominio regional, la Story, el token y `version=published`; no reutiliza un `cv` anterior al pedir contenido publicado.

### Enlaces y material a validar

- «Agendar reunión» abre la [agenda de Google Calendar](https://calendar.app.google/fWfSwkGHmjWQB5H1A). Los botones «Comprar» de las cuatro tarjetas conservan sus enlaces a la tienda.
- Las cuatro fotos de producto se extrajeron del mock recibido. Reemplazalas en los campos `image` por packshots oficiales si se entregan. Los botones de compra apuntan a las fichas de la tienda.
- Privacidad y términos se muestran en el footer cuando se configuran sus enlaces aprobados. No hay analítica, formularios propios ni cookies de seguimiento.

## Video y sincronización

El clip `Ejemplo-web-video.mp4` es solo referencia. Los masters de escritorio y móvil, de 22,542 s, quedan intactos. Los videos de scroll en `public/media/` son derivados H.264 sin audio, con `faststart` y un cuadro clave por fotograma. Escritorio usa 1440 × 810; móvil usa 720 × 1280 (5,9 MB). El frontend elige según la orientación de la ventana y no carga los videos de la otra orientación. El primer póster se solicita antes que el video.

Arriba de todo se reproduce un loop silencioso por orientación (0,37 MB en escritorio, 0,78 MB en móvil). Al empezar a bajar, se congela el cuadro visible del loop hasta que el montaje de scroll decodifica el suyo; luego se funden brevemente las dos capas. Al volver arriba se reactiva el loop desde el inicio. Un montaje reemplazado en Storyblok no se empalma con el loop local.

Para probar un archivo de escritorio alternativo sin regenerar los pósteres ni el video móvil, pasá su ruta a `--solo-video-desktop`. Usá el mismo montaje y duración (541 fotogramas a 24 fps) para conservar los puntos de entrada de las escenas.

| Scroll | Escena | Tiempo del montaje |
| --- | --- | --- |
| 0–20 % | Café Cabrales | 0–2,833 s |
| 20–40 % | Molido | 2,833–10,417 s |
| 40–65 % | Súper Cabrales | 10,417–18,125 s |
| 65–85 % | Un origen para cada taza | 18,125–22,500 s |
| 85–100 % | Lo que sigue en una reunión | Cuadro final fijo con desenfoque CSS |

La puesta recorre un escenario fijo de `100svh` en un total de `500svh`. No se intercepta el gesto del navegador ni se reproduce automáticamente el video de scroll. Los segundos de fin son editables por orientación, y deben ser crecientes. Si se cambia el montaje, verificá los cortes en ambos archivos y actualizá también las imágenes fijas. Con movimiento reducido, ahorro de datos, JavaScript desactivado o error del video de scroll, el recorrido se presenta como cinco paneles estáticos. Si solo falla el loop, el video de scroll sigue disponible.

Al entrar en la escena de orígenes, las tarjetas aparecen con opacidad, escala y un desplazamiento hacia los lados, sin rotación. Su entrada sigue el progreso del scroll y las tarjetas quedan visibles directamente en la vista estática.

```sh
npm run media:prepare                # regenera los derivados a partir de los masters y el mock
npm run media:prepare -- --solo-loop-desktop # regenera solo el MP4 de entrada en escritorio
npm run media:prepare -- --solo-loop-movil # regenera solo el MP4 de entrada en móvil
npm run media:prepare -- --solo-video-desktop ./video-cabrales-1440x810.mp4 # prueba otro MP4 de escritorio
npm run media:prepare -- --inspeccion   # genera hojas de fotogramas en reports/media/
```

El logo marrón proviene del proyecto de referencia. Para regenerarlo desde otra ubicación usá `CABRALES_LOGO_PATH`; si no está disponible, conservá el logo y el favicon ya incluidos.

## Producción y pruebas

```sh
npm run check
npm test
npm run test:browser
npm run build
npm start
```

La prueba de navegador requiere Chrome instalado y un servidor local en ejecución que muestre el contenido de respaldo, sin una Story editorial activa. `CABRALES_TEST_URL` permite usar otra URL y `CABRALES_SCREENSHOTS=1` guarda capturas en `reports/screenshots/`. Para WebKit, instalalo con `npm exec -- playwright-core install webkit` y ejecutá la suite con `CABRALES_ENGINE=webkit`.

Fuera de Netlify, el build genera un servidor Astro para Node. Si lo alojás en otro proveedor, serví los MP4 con soporte de solicitudes por rango (`206 Partial Content`).

### Desplegar en Netlify

1. En Netlify elegí **Import an existing project → GitHub → EmaMSanchez/Cabrales** y seleccioná `main`. El archivo `netlify.toml` configura Node 24, `npm run build` y el directorio `dist`. Astro usa el adaptador de Netlify en esa plataforma y conserva el de Node en local.
2. En **Project configuration → Environment variables**, cargá `STORYBLOK_PUBLIC_TOKEN` (token Public de Delivery API), `STORYBLOK_REGION=eu`, `SITE_URL` con el dominio HTTPS y `SITE_INDEXABLE=false` hasta aprobar la salida. Los valores para Astro deben estar disponibles en **Functions** si Netlify permite elegir el alcance. Volvé a desplegar después de cambiar variables.
3. Para el Visual Editor, cargá también `STORYBLOK_PREVIEW_TOKEN` y `STORYBLOK_SPACE_ID` en el entorno que se usará de vista previa. Agregá su URL base HTTPS como entorno adicional en Storyblok y elegilo desde `cabrales-home-v2`. El frontend solo entrega borradores a solicitudes firmadas. No subas `.env` ni configures el token de Management en Netlify.

La home consulta la versión publicada de Storyblok desde el servidor. Una vez desplegado el lector y configurado el token Public, no hace falta un nuevo build al publicar cambios de contenido; la respuesta pública admite caché compartido de 60 segundos. La vista previa no se cachea. Si se habilita la indexación, solo se indexa `/` cuando la Story publicada contiene el bloque de Cabrales.
