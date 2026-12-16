# SPEC 01 — Rediseño "Atardecer sobre la cordillera"

> **Estado:** Implemented · **Depende de:** ninguna · **Fecha:** 2026-12-16
> **Objetivo:** Rediseñar las 5 páginas del sitio según `SUGERENCIAS-DISENO.md` y `SUGERENCIAS-COPY.md` para que cada página lleve al visitante a abrir WhatsApp.

**Documentos de origen:** `SUGERENCIAS-DISENO.md` (diseño) y `SUGERENCIAS-COPY.md` (textos y número de WhatsApp `5492615138604`, que ahí figura como "verificar").

---

## Alcance

**Dentro:**

- Variables SCSS y custom properties con la paleta (Noche, Tinta, Alba, Niebla, Verde cumbre, Papel) y la escala tipográfica.
- Fuentes Forum + Albert Sans (400, 500, 600) con `display=swap`, sin `preconnect` duplicados. `<html lang="es-AR">`.
- Limpieza técnica del SCSS (punto 6 del informe, ítems 2 a 7 y 9): sin `!important`, reset acotado, sin `text-transform` global en `a`, `header` a `width: 100%`, footer con flex en lugar de `position: absolute`.
- Header y menú nuevos en las 5 páginas: fondo Noche, estado activo con subrayado Alba, logo de 56 px, botón verde "Pedir turno" siempre visible (fuera de la hamburguesa en celular).
- Footer nuevo en las 5 páginas: 3 columnas, WhatsApp como link, dirección, redes con `aria-label`, aviso médico. Textos tomados de `SUGERENCIAS-COPY.md`.
- Inicio: hero de crepúsculo con anillo del logo, cordillera en SVG inline y botón verde, más la sección de temas en fila.
- Qué es Saama: dos columnas, texto a `62ch` alineado a la izquierda, logo con margen, cita destacada en Forum.
- Servicios: tarjetas con foto 4:3, texto a la izquierda, link inferior alineado que abre WhatsApp con el servicio escrito.
- Contacto: bloque de WhatsApp primero y formulario al 100 % de su columna (`font: inherit`, 16 px mínimo, `autocomplete`, `type="email"`, botón "Enviar" secundario).
- Dónde estamos: mapa a ancho completo y tarjeta con dirección, "Cómo llegar" y WhatsApp.
- Movimiento (giro lento del anillo, entrada del hero, hover de fotos, `prefers-reduced-motion`), foco visible, áreas táctiles de 44 px, contraste, breakpoints 600/900/1200 y contenedor de 1100 px.
- Etiquetas funcionales nuevas que el diseño necesita (botones, eyebrow, "Consultar →", "Cómo llegar"), con la redacción de `SUGERENCIAS-COPY.md`.

**Fuera de alcance (para otras specs):**

- Reescribir los textos de cuerpo de las páginas (Inicio, Qué es Saama, Servicios, Contacto, Dónde estamos). Se conservan tal como están hoy, salvo las etiquetas funcionales de arriba.
- Meta descriptions y SEO del copy.
- Botón flotante de WhatsApp.
- Que el formulario de contacto envíe datos (Formspree o similar). Se arregla el HTML y el estilo, pero el envío sigue sin destino.
- Fotos nuevas de Sonia o del consultorio y el logo en SVG. Si no están, se usa `img/logo-sin-fondo.png` y la columna de foto queda libre.
- Horarios en "Dónde estamos": se omite esa línea hasta tener el dato.
- Generador de sitio o includes para header y footer. Se mantienen copiados en los 5 HTML.
- Migrar o quitar Bootstrap.

---

## Modelo de datos

Esta spec no introduce estructuras de datos. Define tokens de diseño en `scss/_variables.scss`, expuestos también como custom properties en `:root` (en `scss/_base.scss`).

```scss
// Color
$noche:  #1E1744;   // fondo de hero, header y footer
$tinta:  #2F2A5E;   // texto y títulos sobre claro
$alba:   #F0B6DA;   // horizonte del hero, activo del menú, foco sobre oscuro
$niebla: #F4EFFA;   // fondo general de la página
$verde:  #0E7C5A;   // ÚNICO color de acción (WhatsApp)
$papel:  #FFFFFF;   // tarjetas y campos

// Tipografía
$fuente-titulo: "Forum", serif;
$fuente-texto:  "Albert Sans", sans-serif;
// h1 hero clamp(2.4rem, 6vw, 4.5rem) · h2 1.8rem→2.6rem · h3 1.4rem
// texto 1.0625rem, interlineado 1.65 · medida máxima 62ch

// Layout
$contenedor: 1100px;
$bp-movil: 600px;  $bp-tablet: 900px;  $bp-desktop: 1200px;
```

Constantes de contenido que se repiten en las 5 páginas:

- WhatsApp: `https://wa.me/5492615138604?text=` + mensaje codificado
- Mensaje genérico: `Hola Sonia, quiero pedir un turno`
- Mensaje por servicio: `Hola Sonia, quiero consultar por {servicio}`

Convenciones:

- Verde solo en botones que abren WhatsApp.
- Los componentes usan los tokens, nunca hex sueltos.
- Los textos de los links de WhatsApp van codificados con `%20` y `%2C`.

---

## Plan de implementación

Compilar tras cada paso: `npx sass scss/estilo.scss css/estilo.css` (o la extensión Live Sass Compiler).
Verificación manual en 1440 px y 390 px salvo que se indique otra cosa.

1. **Fuentes y `lang`.** En las 5 páginas: `<html lang="es-AR">`, un solo `<link>` de Google Fonts (`Forum` + `Albert+Sans:wght@400;500;600`, `display=swap`) y un solo par de `preconnect`.
   Prueba: el texto se ve en Albert Sans y la consola no muestra errores.

2. **Tokens.** Definir los tokens de la sección "Modelo de datos" en `scss/_variables.scss` y exponerlos en `:root` (`scss/_base.scss`). Aún no se usan.
   Prueba: el CSS compilado contiene `--noche`, `--tinta`, `--alba`, `--niebla`, `--verde`, `--papel`.

3. **Base y limpieza.** En `_base.scss`, `_fuentes.scss`, `_main.scss`: fuentes sin `!important`, reset acotado en lugar de `* { margin: 0; padding: 0 }`, fondo Niebla en lugar del degradé de página completa, `h1` sin subrayado, texto a 1.0625rem / 1.65, párrafos a `62ch` y alineados a la izquierda, contenedor `max-width: 1100px`. Quitar `text-transform: uppercase` y `bold` de la regla global `a`.
   Prueba: ningún título subrayado, ningún link en mayúscula, ningún párrafo justificado.

4. **Footer con flex.** `body` en columna con `min-height: 100vh` y `main { flex: 1 }`. Quitar `position: absolute` del footer, `padding-bottom: 100px` del body, `overflow-x: hidden` del body y `width: 100vw` del header (pasa a `100%`).
   Prueba: el footer queda abajo en una página corta y no aparece scroll horizontal en ninguna.

5. **Header y menú.** Fondo Noche, ítems en Niebla, sentence case, peso 500, activo con subrayado de 2 px en Alba, logo de 56 px, botón verde "Pedir turno" fuera de la hamburguesa en celular. Mismo HTML en las 5 páginas, con `aria-current="page"` en la página actual.
   Prueba: el botón abre WhatsApp con el mensaje armado y el menú se despliega en 390 px.

6. **Footer nuevo.** Fondo Noche, texto Niebla, 3 columnas (Sonia + WhatsApp / dirección / redes) y una en celular, aviso médico, íconos con `aria-label` y área táctil de 44 px. Unificar las clases `footerTerapeuta` y `footerTerapeutaBootsrap` en una sola.
   Prueba: el WhatsApp del footer es un link y los íconos se leen con nombre en el inspector.

7. **Hero de Inicio.** En `index.html` y `_inicio.scss`: degradé Noche a Alba, eyebrow, `h1`, subtítulo, botón verde "Pedir turno por WhatsApp", anillo del logo detrás y cordillera en SVG inline (color Niebla). En celular, una columna y botón ancho completo visible sin scroll.
   Prueba: el botón se ve sin hacer scroll en 390 × 844.

8. **Temas en Inicio.** Los temas actuales pasan a una fila de 3 o 4 ítems sobre Niebla, con ícono (Font Awesome, ya cargado) y el texto existente.
   Prueba: una fila en 1440 px y una columna en 390 px.

9. **Qué es Saama.** En `html/que-es-saama.html` y `_que-es-saama.scss`: dos columnas en escritorio, texto a `62ch`, logo con margen interno, la frase "El miedo paraliza, el conocimiento da alas" sola en Forum grande entre bloques, cierre con botón verde.
   Prueba: el logo no toca el borde del navegador.

10. **Servicios.** En `html/servicios.html` y `_servicios.scss`: tarjetas sin borde negro, fondo Papel, radio 6 px, sombra mínima, fotos 4:3 con `object-fit: cover`, texto a la izquierda, link inferior "Consultar por {servicio} →" con `margin-top: auto` que abre WhatsApp con el servicio escrito. Grilla `repeat(auto-fit, minmax(280px, 1fr))`.
    Prueba: los 3 links quedan a la misma altura en 1440 px.

11. **Contacto.** En `html/contacto.html` y `_contacto.scss`: bloque de WhatsApp primero con número visible y botón verde; formulario al 100 % de su columna con `font: inherit`, 16 px mínimo, `type="email"`, `autocomplete` en nombre y correo, botón "Enviar" secundario. Se quita la ilustración del buzón y la columna queda libre.
    Prueba: los campos ocupan toda la columna y el correo no acepta texto sin `@`.

12. **Dónde estamos.** En `html/donde-estamos.html` y `_ubicacion.scss`: mapa a ancho completo de 55 a 60 vh y tarjeta blanca con dirección, botón "Cómo llegar" y botón de WhatsApp (sobre el mapa en escritorio, debajo en celular). Sin línea de horario.
    Prueba: el mapa ocupa todo el ancho de la ventana.

13. **Movimiento.** Giro del anillo (`spin 180s linear infinite`), entrada escalonada del hero (500 ms, 80 ms entre elementos, una vez), `scale(1.03)` de las fotos al pasar el mouse, transición de 150 ms en botones, y bloque `@media (prefers-reduced-motion: reduce)` que lo anula todo.
    Prueba: con "reducir movimiento" activado en el sistema, nada se anima.

14. **Accesibilidad y carga.** `outline: 3px solid` en foco (verde sobre claro, Alba sobre oscuro), `width` y `height` en todas las `<img>`, `loading="lazy"` en las de debajo del primer pantallazo.
    Prueba: con Tab se ve el foco en cada link, botón y campo.

15. **Revisión final.** Recorrer las 5 páginas en 390, 900 y 1440 px, verificar contraste de cada par texto/fondo nuevo y recompilar el CSS. Corregir lo que se encuentre.

---

## Criterios de aceptación

**Técnicos**

- [ ] `npx sass scss/estilo.scss css/estilo.css` compila sin errores ni advertencias.
- [ ] La consola del navegador no muestra errores en ninguna de las 5 páginas.
- [ ] Las 5 páginas tienen `<html lang="es-AR">` y una sola carga de Google Fonts, con `Forum` y `Albert Sans` 400, 500 y 600.
- [ ] `css/estilo.css` no contiene `!important` en reglas de fuente, `position: absolute` en el footer ni `100vw` en el header.
- [ ] Ninguna página tiene scroll horizontal en 390, 900 y 1440 px.
- [ ] Todas las `<img>` tienen `width` y `height`, y las que quedan bajo el primer pantallazo tienen `loading="lazy"`.

**Diseño**

- [ ] Ningún `h1` está subrayado ni ningún link va en mayúscula sostenida (salvo que el texto esté escrito así).
- [ ] Ningún párrafo está justificado ni supera `62ch` de ancho.
- [ ] Las 5 páginas tienen el mismo header y el mismo footer, con fondo Noche.
- [ ] El verde `#0E7C5A` aparece solo en botones que abren WhatsApp.
- [ ] En Inicio, a 390 × 844 px, el botón "Pedir turno por WhatsApp" se ve sin hacer scroll.
- [ ] En Servicios, a 1440 px, los 3 links "Consultar por…" quedan a la misma altura.
- [ ] En Contacto, el bloque de WhatsApp aparece antes que el formulario y los campos ocupan el 100 % de su columna.
- [ ] En Dónde estamos, el mapa ocupa el ancho completo de la ventana.
- [ ] En Qué es Saama, el logo no toca el borde del navegador en 1440 px.
- [ ] El footer queda pegado abajo en la página más corta.

**WhatsApp**

- [ ] Todos los botones de WhatsApp abren `wa.me/5492615138604` con un mensaje ya escrito.
- [ ] Cada link de Servicios abre WhatsApp con el nombre de su servicio en el mensaje.

**Accesibilidad**

- [ ] Con Tab se ve un `outline` de 3 px en cada link, botón y campo de las 5 páginas.
- [ ] Los íconos de Instagram y Facebook tienen `aria-label` y un área táctil de al menos 44 × 44 px.
- [ ] Todo par texto/fondo nuevo tiene contraste mínimo de 4.5:1, medido con una herramienta (por ejemplo el verificador de contraste de las DevTools de Chrome), incluido blanco sobre `#0E7C5A`.
- [ ] Con `prefers-reduced-motion: reduce` activo, nada se anima.
- [ ] El campo de correo tiene `type="email"` y los campos de nombre y correo tienen `autocomplete`.

**Revisión manual del dueño (no se cierra sin esto)**

- [ ] REVISAR MANUALMENTE EL VERDE #0E7C5A CONTRA EL COLOR REAL DE LOS TRIÁNGULOS DEL LOGO. Si no coincide, se decide si se deja o se rehace.
- [ ] REVISAR MANUALMENTE QUE EL NÚMERO 5492615138604 SEA EL REAL DE SONIA.
- [ ] Al terminar la implementación, Claude avisa de estos dos puntos con este mismo texto en mayúsculas.

---

## Decisiones

**Alcance y proceso**

- **Sí:** una sola spec para todo el rediseño. Lo pidió el dueño del proyecto.
- **No:** dividirla en 4 specs (cimientos, hero, páginas, pulido). La skill lo recomendaba por tamaño; queda descartado por decisión del usuario. Consecuencia: el plan tiene 15 pasos, cada uno commiteable por separado para poder pausar.
- **Sí:** definición con clarificación previa (Fase 2 completa). No se usó la definición rápida.

**Dirección visual**

- **Sí:** "Atardecer sobre la cordillera": hero oscuro de crepúsculo con el anillo del logo y una silueta de picos, y el resto claro y sereno. Los picos repiten la geometría del logo y remiten a Mendoza.
- **No:** foto en arco sobre pastel con serif elegante. Es el molde de "sitio de bienestar" y serviría para cualquier terapeuta.
- **No:** modo oscuro total con un acento verde. Es genérico y duro para un servicio que busca calma.
- **Sí:** verde `#0E7C5A` como único color de acción, reservado a WhatsApp. Se acepta provisoriamente y se revisa contra el logo al final.
- **No:** otro color de acento para botones secundarios. Los secundarios usan borde Tinta y fondo transparente, para que el verde siga siendo la única señal de "escribile a Sonia".

**Tipografía**

- **Sí:** Forum para títulos (continuidad con la marca) y Albert Sans 400, 500 y 600 para el texto, por ser más cálida y legible en párrafos.
- **No:** quedarse con Montserrat con pesos. Era la alternativa de menor cambio y se descartó por la calidez de Albert Sans.

**Técnica**

- **Sí:** variables SCSS y custom properties en `:root`. Permiten cambiar tema sin recompilar.
- **Sí:** editar los `.scss` y recompilar. `css/estilo.css` es generado y no se toca a mano.
- **Sí:** header y footer copiados en los 5 HTML, con clases unificadas. Es lo más simple y no agrega herramientas.
- **No:** generador de sitio o includes. Es una mejora real, pero no vale el cambio de proceso para 5 páginas.
- **Sí:** cordillera como SVG inline (~1 KB). No agrega peticiones ni peso.
- **No:** parallax, animaciones de scroll ni partículas. En este rubro suman ruido y sensación de "hecho en serie".
- **Sí:** mantener Bootstrap 5.3 por CDN. Quitarlo es otra tarea.
- **Sí:** footer con flexbox en lugar de `position: absolute` y `padding-bottom: 100px`. Los parches se rompen cuando el contenido cambia de alto.

**Contenido**

- **Sí:** copy nuevo solo en header y footer, más las etiquetas funcionales que el diseño exige (botones, eyebrow, "Consultar →", "Cómo llegar"). Los textos de cuerpo de las páginas quedan como están.
- **No:** reescribir todos los textos de página. Es trabajo de copy y va en otra spec.
- **Sí:** el número `5492615138604` y los mensajes de WhatsApp del `.md`, con revisión manual al final.
- **No:** botón flotante de WhatsApp. Está en `SUGERENCIAS-COPY.md` y queda para otra spec, porque el botón del header ya queda siempre visible.
- **No:** hacer funcionar el envío del formulario. Necesita un servicio externo y otra decisión.
- **No:** foto de Sonia, logo en SVG ni horarios. No hay material. El hero usa `img/logo-sin-fondo.png` y la tarjeta del mapa omite el horario.
- **Sí:** en Contacto, si no hay foto, la columna queda libre. Una ilustración sin relación es peor que el espacio vacío.

---

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| El verde `#0E7C5A` no coincide con el de los triángulos del logo, o no llega a 4.5:1 con texto blanco. | Está definido una sola vez en `$verde` y `--verde`, así que cambiarlo es un solo cambio. Revisión manual obligatoria al final (criterio de aceptación). |
| `img/logo-sin-fondo.png` se ve pixelado al agrandarlo y girarlo en el hero. | Limitar el tamaño del anillo al de la imagen original. Si se nota, pedir el logo en SVG y reemplazar el archivo, sin tocar el CSS. |
| El número `5492615138604` es incorrecto: los botones llevarían a un chat ajeno. | Está repetido en muchos links. Después de implementar, buscar el número con `grep` y confirmar que aparece solo en `wa.me/…` y con el mismo valor. Revisión manual obligatoria. |
| Quitar el reset global `* { margin: 0; padding: 0 }` desplaza espacios que hoy dependen de él. | Paso 3 antes de los cambios por página, y revisión de las 5 páginas tras ese paso. |
| Quitar `overflow-x: hidden` y `100vw` deja ver otro desborde que hoy está oculto (imágenes, mapa, tarjetas). | Paso 4 incluye el chequeo de scroll horizontal en 390, 900 y 1440 px. Si aparece, se corrige la causa, no se vuelve a ocultar. |
| El header y el footer copiados en 5 archivos se desincronizan. | Tras los pasos 5 y 6, comparar el bloque de cada archivo con `diff`. Solo puede diferir la página activa del menú. |
| El formulario de Contacto sigue sin enviar nada y el visitante cree que escribió. | El bloque de WhatsApp pasa a ser lo primero de la página y el formulario queda como alternativa. El envío real queda para otra spec. |
| El hero oscuro y el texto Niebla/Alba pierden contraste en algún punto del degradé. | Medir contraste del título y del subtítulo sobre las zonas más claras del degradé, no solo sobre Noche (criterio de aceptación). |
| Las animaciones marean o cargan en celulares lentos. | Un solo giro lento, entrada única y `prefers-reduced-motion`. Sin librerías. |
| `npx sass` no está disponible porque falta Node. | Alternativa: compilar con la extensión Live Sass Compiler. El criterio de compilación vale con cualquiera de los dos. |

---

## Qué **no** está en esta spec

- Reescribir los textos de cuerpo de las páginas ni las meta descriptions.
- Botón flotante de WhatsApp.
- Envío real del formulario de contacto.
- Fotos de Sonia o del consultorio, logo en SVG y horarios de atención.
- Generador de sitio o includes para header y footer.
- Migración o eliminación de Bootstrap.

Cada uno, si se hace, va en su propia spec.
