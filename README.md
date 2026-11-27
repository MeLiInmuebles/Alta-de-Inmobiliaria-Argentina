# Mercado Libre Inmuebles Argentina — sitio para QR

## Contenido
- `index.html`: página responsive para publicar en GitHub Pages.
- `styles.css` y `script.js`: estilos, buscador, acordeones y controles de video.
- `assets/alta-inmobiliaria.mp4`: el mismo video usado en Uruguay, archivo independiente, reproducible.
- `assets/portada-video.jpg`, `assets/isotipo.png`, `assets/favicon.svg`: elementos gráficos.
- `vista_previa.html`: vista preliminar con CSS y JS incorporados; el video sigue necesitando la carpeta `assets` al lado.
- `enlaces_argentina.md`: enlaces cargados y procedencia.

## Cómo probarla en tu computadora
**Descomprimí todo el ZIP** en una sola carpeta; no abras `index.html` directamente desde dentro del ZIP.
Abrí `index.html` con Chrome, Edge o Safari. Mantené el subdirectorio `assets` al lado; de lo contrario faltará el MP4.
La opción `Abrir video aparte` permite revisar el archivo de manera independiente.

## Publicar por QR
1. Creá un repositorio **público** de GitHub para Argentina (no modifiques el repositorio de Uruguay).
2. Subí **todo el contenido de la carpeta** a la raíz de `main` (no subas solamente el HTML).
3. En `Settings → Pages`, seleccioná `Deploy from a branch → main → /(root)`.
4. Una vez publicada, abrí la URL HTTPS de GitHub Pages desde un celular y probá el reproductor y todos los enlaces.
5. Generá un QR de la URL pública final; ese es el vínculo que debe recibir la gente.

## Importante sobre los enlaces y contenidos
- Los cuatro enlaces del alta fueron proporcionados directamente por la usuaria.
- Los demás enlaces se obtuvieron **sustituyendo `.com.uy` por `.com.ar`** en la página de Uruguay, tal como se solicitó.
- **No se pudo verificar automáticamente que todas las páginas de destino existan**: Mercado Libre bloquea algunas consultas automatizadas. Revisá cada enlace antes de compartir el QR.
- Se eliminaron los precios en pesos uruguayos y las afirmaciones claramente exclusivas de Uruguay. Como no se entregó una guía específica de Argentina, confirmá el contenido operativo y comercial local antes de utilizar la web públicamente.
- El MP4 no cambia y no menciona ningún país.
