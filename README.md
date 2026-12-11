# Feliz cumpleaños Isa

Web de cumpleaños con diseño estilo Windows 11. Cada sección es una **carpeta del escritorio** que se abre en su propia ventana:

| Ícono | Qué muestra | Carpeta del repositorio |
|---|---|---|
| Inicio | Es el fondo de la web (no una ventana): banderines en el borde superior, cartel "Feliz cumpleaños Isa", pastel con velas, globos y confeti. El botón de la casa en la barra minimiza las ventanas y vuelve a él | |
| Fotos | Las fotos de Isa, separadas por categorías (subcarpetas) | `fotos/` |
| Videos | Los videos, separados por categorías (subcarpetas) | `videos/` |
| Dedicatorias | Las dedicatorias, separadas por categorías (subcarpetas). Cada archivo `.txt` es una carta que se abre en pantalla completa, sin combinación; también puedes subir videos o fotos | `dedicatorias/` |
| Carta especial | Muestra directamente el sobre; al tocarlo, la carta se abre en pantalla completa (`carta.txt`) | `carta-especial/` |
| Audio | Canción de fondo del reproductor de Inicio | `audio/` |

Ya no hace falta ningún `lista.json`: la web lee sola los archivos de cada carpeta. En la página no existe la opción de subir archivos: solo se muestra lo que está guardado en las carpetas.

```
index.html
minijuegos.html        (la versión anterior con los minijuegos)
fotos/          tus fotos y videos
videos/         tus videos
dedicatorias/   archivos .txt (y videos/fotos)
carta-especial/ carta.txt
audio/          cancion.mp3
```

## Música del inicio
Coloca el archivo MP3 dentro de `audio/` con el nombre exacto `cancion.mp3` (`audio/cancion.mp3`). El reproductor de la pantalla de Inicio lo reproduce directamente en la web con los botones de Play y Pausa; ya no utiliza YouTube. No hace falta activar reproducción automática: el visitante toca Play para iniciar.

## Cómo agregar archivos
Solo sube el archivo a su carpeta (por ejemplo, `fotos/foto1.jpg`). Aparece solo, ordenado por nombre, y el nombre que se ve sale del archivo (`con-las-amigas.jpg` → "Con las amigas").

- **Fotos y videos:** cualquier imagen (jpg, png, webp, gif, avif, svg) o video (mp4, webm, mov) que subas a `fotos/` o `videos/` se muestra solo, con su miniatura. Por la web de GitHub el límite es de 25 MB por archivo; con git llega a 100 MB.
- **Dedicatorias y carta:** archivos `.txt`. Separa los párrafos con una línea en blanco. Si el último párrafo empieza con `—`, se muestra como firma.

## Categorías en Dedicatorias
Funcionan igual que en Fotos y Videos: cada **subcarpeta** de `dedicatorias/` es una categoría y los `.txt` sueltos quedan en **General**.

```
dedicatorias/
  Familia/   de-mama.txt  de-abuela.txt
  Amigas/    de-cami.txt
  suelta.txt   (queda en "General")
```

- Cada dedicatoria se ve como un sobre; al tocarlo se abre como carta en pantalla completa (igual que la carta especial) pero **sin contraseña**. Se cierra con la ✕ o con Esc.
- Los párrafos se separan con una línea en blanco; si el último empieza con `—`, se alinea a la derecha como firma.

## Categorías en Fotos y Videos
Dentro de `fotos/` y `videos/` puedes crear **subcarpetas**: cada una es una categoría. Por ejemplo:

```
fotos/
  Cumpleaños 2026/   foto1.jpg  foto2.jpg
  familia_y_amigos/  foto3.jpg
  foto-suelta.jpg    (queda en "General")
videos/
  La fiesta/         video1.mp4
```

- Arriba de la ventana aparecen botones con cada categoría y su cantidad de archivos. Al tocar uno se ven solo los archivos de esa categoría (al abrir la ventana se muestra la primera).
- El nombre de la categoría sale del nombre de la carpeta (`familia_y_amigos` → "Familia y amigos").
- Los archivos que estén sueltos en `fotos/` o `videos/` (sin subcarpeta) se agrupan en **General**. Si no hay ninguna subcarpeta, la ventana se ve como siempre, sin categorías.
- Al abrir una foto o un video, las flechas ← → y el deslizado recorren solo la categoría que se está viendo.
- Las categorías se detectan solas, igual que los archivos: se actualizan cada 30 segundos sin recargar. Una carpeta vacía no aparece (Git tampoco guarda carpetas vacías).
- Al subir por la web de GitHub, escribe `Nombre-de-la-carpeta/` antes del nombre del archivo en "Add file > Create new file", o arrastra la carpeta completa en "Upload files".

## Publicar en GitHub Pages
Repositorio: https://github.com/IamFenixDesign/web
Web publicada: **https://iamfenixdesign.github.io/web/**

1. Sube al repositorio todo el contenido de este zip, con sus carpetas.
2. Ve a **Settings > Pages**, elige **GitHub Actions** (o **Deploy from a branch**, rama **main**, carpeta **/ (root)**).
3. En uno o dos minutos la web estará en la dirección de arriba.

Al subir un archivo, la web lo muestra sola en uno o dos minutos, incluso con la web abierta: se revisa cada 30 segundos y sin recargar la página. La lista se obtiene de la API pública de GitHub (límite de 60 consultas por hora por visitante, más que suficiente para esta web).

## Abrir la web con doble clic (desde tu PC)
Un navegador no deja que una página lea sola las carpetas de tu PC; hay que darle permiso una vez:
1. Abre `index.html` y toca el botón **"Elegir la carpeta de la web"**. Elige la carpeta que contiene `index.html`, `fotos`, `videos`...
2. Listo: se muestran los archivos y, mientras la web esté abierta, se actualiza sola cada 30 segundos al agregar o quitar archivos. No hay que ejecutar nada más.
3. Al volver a abrir la web, el primer toque en cualquier parte pide de nuevo el permiso (o usa "Reconectar la carpeta"). Si el navegador ofrece "Permitir en cada visita", elígelo.
Funciona en Chrome, Edge y Opera.

## En GitHub Pages
Aquí no hay que dar ningún permiso: la web lee las carpetas del repositorio y se actualiza sola. El repositorio debe tener las carpetas con tus archivos (`fotos/foto1.jpg`, no solo `index.html`) y el `index.html` de esta versión. Al subir, usa "Add file > Upload files" y arrastra las carpetas completas. Pasados 1 o 2 minutos aparecen solas.

## De dónde sale el contenido
Todo lo que se ve sale únicamente de los archivos que están dentro de cada carpeta (`fotos/`, `videos/`, `dedicatorias/`, `carta-especial/` y `audio/`). La web ya no trae textos ni fotos de ejemplo guardados dentro de `index.html`: si borras `carta.txt` o `para-isa.txt`, dejan de verse.

## Cambiar de foto o video sin cerrar el visor
Al abrir una foto o un video puedes pasar al siguiente o al anterior con las flechas ← → del teclado, con los botones ‹ › a los lados, o deslizando el dedo (o el mouse) hacia la izquierda o la derecha. Al llegar al final vuelve al principio.
Las fotos y los videos siempre se abren en pantalla completa, con la imagen entera visible sobre fondo oscuro. Se cierran con la ✕ de arriba a la derecha o con Esc.

## Combinación de la carta especial
Al tocar el sobre se pide una combinación de 8 números. Solo con la correcta se abre la carta; si se falla, el teclado se sacude y se puede volver a intentar. Se pide cada vez que se toca el sobre. Se puede escribir con el teclado numérico o con los botones en pantalla.
### Minijuego de pistas (opcional)
Debajo del teclado aparece el botón **"¿No recuerdas la clave? Juega por pistas"** cuando existe el archivo `carta-especial/pistas.txt`. Cada línea es una pista que, al responderla bien, revela una cifra de la clave (en orden, de la 1 a la 8). Al completar las 8, el botón **"Escribir la clave"** la teclea sola. El progreso se guarda en el navegador.

Formato de cada línea: `cifra | pregunta | respuesta (varias con /) | ayuda extra (opcional)`. Copia `carta-especial/pistas-EJEMPLO.txt`, renómbralo a `pistas.txt` y pon tus pistas. Tras un error se muestra la ayuda extra y, desde el segundo, con qué letra empieza la respuesta y cuántas letras tiene. Si no existe `pistas.txt`, el minijuego no aparece.

Nota: es un candado de la experiencia, no una protección real. El archivo `carta-especial/carta.txt` sigue siendo público en el repositorio de GitHub, así que quien lo busque ahí puede leerlo sin la combinación.

## Confeti al abrir la web
Al abrir la web cae confeti por toda la pantalla y salen dos cañones desde las esquinas de abajo. Dura unos 7 segundos y se limpia solo. Al tocar el pastel sale otra ráfaga.

## Cuenta regresiva al 21 de diciembre
En la pantalla de inicio, bajo el saludo, hay una cuenta regresiva (días, horas, minutos y segundos) hasta el 21 de diciembre a las 00:00, con la hora del dispositivo de quien mira la web. Ese día el contador se reemplaza por "¡Hoy es el gran día!" y salen confetis: al abrir la web y una tanda nueva cada 9 segundos mientras siga abierta. Si la web está abierta cuando llegan las 00:00, el cambio ocurre solo. Pasado el 21, la cuenta apunta al 21 de diciembre del año siguiente.

## Música en la pantalla de Inicio
Coloca tus canciones (mp3, m4a, ogg, wav, flac...) en la carpeta `audio/`, con cualquier nombre: ya no hace falta que se llamen `cancion.mp3`. Se detectan solas, igual que las fotos.
- **Play/pausa:** toca o haz clic en el botón.
- **Elegir canción:** pasa el mouse por el botón y aparece la lista; en el celular, mantén el dedo sobre el botón y deslízalo hasta la canción (o toca una de la lista).
- **Al terminar:** si hay varias canciones pasa a la siguiente; si hay una sola, se repite.
- **Minireproductor:** bajo el botón de play/pausa, centrado en el Inicio, hay botones de canción anterior y siguiente, el título y una barra con el tiempo. Toca o arrastra la barra para adelantar o atrasar (también con las flechas ← → del teclado). "Anterior" vuelve al inicio de la canción si ya pasaron 3 segundos.
