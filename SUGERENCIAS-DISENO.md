# Sugerencias de diseño: Saama Godoy Cruz

Revisión visual de las 5 páginas en escritorio (1440 px) y celular (390 px), con capturas reales, más lectura de `css/estilo.css`.
Complementa a `SUGERENCIAS-COPY.md`. Los textos propuestos allá son los que se usan acá.

**Sujeto:** consultorio de una sola terapeuta (Sonia Mayor) en Godoy Cruz, Mendoza. Terapia Saama, Barras de Acceso, limpieza energética.
**Público:** personas de la zona que sienten que algo las frena y dudan en escribirle a alguien que no conocen.
**Trabajo de la web:** que el visitante abra WhatsApp. Cada decisión de diseño se mide contra eso.

---

## 1. Qué se ve hoy (hallazgos con captura)

| # | Hallazgo | Dónde | Por qué importa |
|---|---|---|---|
| 1 | La home es una lista centrada sobre un degradé, sin imagen, sin botón y con ~250 px vacíos debajo. | Inicio | Es la página de entrada y no tiene nada que mirar ni nada que tocar. |
| 2 | Todos los `h1` van subrayados y en `Forum`. El subrayado achata la tipografía más linda del sitio. | Todas | Parece un link, no un título. |
| 3 | Todos los `<a>` van en MAYÚSCULA y negrita (regla global `a`). Incluye ítems de menú y cualquier link futuro dentro de un párrafo. | Todas | Mayúscula sostenida cansa y "grita". El botón de WhatsApp que falta heredaría ese estilo. |
| 4 | Menú: pastillas lilas con borde negro, texto gris-violeta sobre lila. El activo es violeta saturado con texto oscuro. | Header | El contraste del texto es bajo en ambos estados. El activo casi no se lee. |
| 5 | Los títulos cambian de alineación: centrados en Inicio, Servicios y Dónde estamos; a la izquierda en Qué es y Contacto. | Todas | La página se siente armada por partes distintas. |
| 6 | "Qué es Saama": párrafo justificado a 1.5rem, ~110 caracteres por línea, con ríos de espacio entre palabras. El logo toca el borde izquierdo del navegador y se corta. | Qué es | Línea demasiado larga para leer cómodo. La justificación abre huecos. |
| 7 | Tarjetas de Servicios: borde negro de 1 px + sombra violeta de 10 px / 50 px al pasar el mouse. Las imágenes no tienen la misma altura, así que títulos y botones quedan a alturas distintas entre tarjetas. | Servicios | Parece formulario antiguo. La desalineación se nota en la fila de 3. |
| 8 | Texto de tarjetas centrado, 8 a 10 líneas. | Servicios | El centrado cansa a partir de 3 líneas. |
| 9 | Formulario: campos de ~190 px de ancho, fuente del navegador (no Montserrat), botón dice `Submit` en inglés. Ilustración de buzón genérica a la derecha, que no tiene relación con la terapia. | Contacto | Lo único que el visitante tiene que usar es lo más chico y descuidado de la página. |
| 10 | Foco de campos: fondo rosa. Sin `outline` visible para teclado en botones y links. | Contacto | Accesibilidad. Además el rosa sobre rosa se confunde con el degradé. |
| 11 | Mapa al 70 % del ancho, 450 px de alto, texto de dirección en 2rem dentro de una columna de 350 px. | Dónde estamos | Es el único dato útil de la página y ocupa menos de la mitad de la pantalla. |
| 12 | Footer: `position: absolute` + `padding-bottom: 100px` en el body como parche. Los íconos de Instagram y Facebook no tienen texto accesible. | Todas | Se rompe si el contenido cambia de alto. Un lector de pantalla dice "link" sin más. |
| 13 | El teléfono del footer es texto, no botón. | Todas | Ver `SUGERENCIAS-COPY.md`, punto 2.1. |
| 14 | Montserrat se carga **sin pesos** (`family=Montserrat`). La negrita que se ve es sintética. | Todas | Se ve más tosca de lo que debería y no se puede usar 500 o 600. |
| 15 | `header { width: 100vw }` produce scroll horizontal. El parche es `overflow-x: hidden` en el body. | Todas | Esconde el problema en vez de resolverlo. |
| 16 | Los textos del hero y las tarjetas son iguales en celular que en escritorio: mucho espacio en blanco arriba y abajo, nada guía el ojo. | Inicio (móvil) | En celular, la mayoría del tráfico de un consultorio local, la home no tiene CTA a la vista. |

Lo que sí funciona y hay que conservar:
- La paleta lavanda/rosa del degradé es reconocible y es de la marca.
- `Forum` es una buena elección para títulos (inscripción romana, serena).
- Las fotos de Servicios son buenas: luz natural, tonos oliva y grises cálidos, personas reales.
- El logo del colibrí con anillo de rayos es único.

---

## 2. Dirección propuesta

### Idea

**"Atardecer sobre la cordillera".**
El anillo de triángulos del logo SAAMA es un sol con rayos, y los triángulos son picos. Mendoza vive de cara a los Andes. La web se arma con ese cruce: un cielo de crepúsculo (índigo a rosa, que es el degradé actual llevado a su versión más intencional), una silueta de cordillera, y el anillo del logo saliendo detrás como un amanecer o atardecer.

Es la **única jugada arriesgada**: una cabecera oscura y teatral en un rubro donde casi todo es pastel y arco. Todo lo demás se mantiene calmo.

### Revisión del plan (qué descarté y por qué)
- *Primera idea:* foto en arco sobre pastel con serif elegante. Es el molde de "sitio de bienestar" y serviría para cualquier terapeuta de cualquier ciudad. Descartada.
- *Segunda idea:* modo oscuro total con un acento verde. Genérico, y duro para un servicio que busca calma. Descartada.
- *Elegida:* cabecera de crepúsculo con motivo propio (anillo del logo + cordillera) y el resto claro y sereno. La silueta de picos repite la geometría del logo, así que no es decoración suelta: es el mismo dibujo en otra escala.

### Paleta (valores salidos del logo y de las fotos)

| Nombre | Hex | Uso |
|---|---|---|
| Noche | `#1E1744` | Fondo del hero y del footer |
| Tinta | `#2F2A5E` | Texto principal y títulos sobre fondo claro (es el color de la "S" del logo) |
| Alba | `#F0B6DA` | Horizonte del degradé del hero, detalles pequeños |
| Niebla | `#F4EFFA` | Fondo general de página (reemplaza el degradé de lavanda a rosa a pantalla completa) |
| Verde cumbre | `#0E7C5A` | **Único color de acción**: botón de WhatsApp. Sale del verde de los triángulos del logo y funciona como verde WhatsApp reconocible. |
| Papel | `#FFFFFF` | Tarjetas y campos |

Reglas:
- Verde = "escribile a Sonia". Nada más va en verde. Así el ojo encuentra el botón en cualquier página.
- Texto blanco sobre verde `#0E7C5A`: ≈ 5:1, cumple AA. **Verificar con una herramienta de contraste antes de publicar.**
- Tinta sobre Niebla: ≈ 12:1.
- El degradé lila actual se conserva solo dentro del hero (Noche a Alba), no en toda la página.

### Tipografía

| Rol | Fuente | Detalle |
|---|---|---|
| Títulos | **Forum** (la actual) | Sin subrayado, sentence case, `clamp(2.4rem, 6vw, 4.5rem)` en el hero, 400. Continuidad con la marca. |
| Texto | **Albert Sans** (400, 500, 600) | Más cálida y humana que Montserrat, mejor en párrafos, legible a 17-18 px. |
| Utilidad | Albert Sans 500, 0.85rem, `letter-spacing: .04em` | Eyebrow y etiquetas ("Sesiones individuales"). |

**Alternativa con menos cambios:** conservar Montserrat pero cargarla con pesos (`family=Montserrat:wght@400;500;600`) y pasar el menú a sentence case.

Escala (móvil a escritorio):
- Hero H1: 2.6rem a 4.5rem
- H2 de sección: 1.8rem a 2.6rem
- H3 (tarjeta): 1.4rem
- Texto: 1.0625rem (17 px), interlineado 1.65
- Medida de línea: máx. `62ch` (arregla el hallazgo 6)

---

## 3. Layout por página

### Inicio

```
┌──────────────────────────────────────────────────┐
│ [logo] Saama Godoy Cruz      Inicio Qué es ... ● │  header (fondo Noche)
├──────────────────────────────────────────────────┤
│  Terapia Saama y Barras de Acceso · Godoy Cruz   │  eyebrow
│                                                  │
│  Terapia Saama                       ◌ ◌ ◌ ◌     │  H1 (Forum, grande)
│  ¿Sentís que algo te frena...?     ◌   ☼   ◌     │  anillo de rayos del logo
│                                     ◌ ◌ ◌ ◌     │  detrás de la cordillera
│  [ Pedir turno por WhatsApp ]                    │  botón verde
│  ▲▲▲▲▲▲ silueta de cordillera ▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲▲  │  (SVG, color Niebla)
├──────────────────────────────────────────────────┤  fondo Niebla
│  Podés consultar por                             │
│  [Dolores, fatiga, estrés] [Bloqueos] [Limpieza] │  3 a 4 ítems con ícono simple
├──────────────────────────────────────────────────┤
│  [foto sesión]   Sesiones con Sonia Mayor        │  presentación corta + foto
│                  [ Escribile por WhatsApp ]      │  [NEED: foto y texto de Sonia]
└──────────────────────────────────────────────────┘
```

- La lista de temas pasa de ser un listado centrado a una fila de 3-4 ítems con descripción corta, sobre Niebla. Texto en `SUGERENCIAS-COPY.md`, punto 4.
- En celular: hero a una columna, anillo más chico y recortado detrás del título, botón **ancho completo** a la vista sin scroll (hoy no hay botón).

### Qué es Saama
- Dos columnas en escritorio: texto a la izquierda (`max-width: 62ch`, alineado a la izquierda, no justificado), logo grande a la derecha con margen interno. El logo ya no toca el borde.
- Los 3 bloques de `SUGERENCIAS-COPY.md` punto 6, cada uno con H2 corto. Es una secuencia de ideas, no hace falta numerarla.
- La frase "El miedo paraliza, el conocimiento da alas" va **sola, en Forum grande**, como cita entre bloques. Es lo más memorable del texto y hoy está enterrado.
- Cierre con CTA verde.

### Servicios

```
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│    foto 4:3   │ │    foto 4:3   │ │    foto 4:3   │   misma proporción (object-fit: cover)
├───────────────┤ ├───────────────┤ ├───────────────┤
│ Terapia Saama │ │ Barras de ... │ │ Limpieza ...  │   alineados a la izquierda
│ 3-4 líneas    │ │ 3-4 líneas    │ │ 3-4 líneas    │
│               │ │               │ │               │
│ Consultar →   │ │ Consultar →   │ │ Consultar →   │   siempre abajo (margin-top: auto)
└───────────────┘ └───────────────┘ └───────────────┘
```

- Tarjetas sin borde negro: fondo Papel, radio 6 px, sombra apenas visible (`0 1px 2px rgba(30,23,68,.08)`).
- Hover: la foto hace `scale(1.03)` dentro de su caja (150-200 ms) y el link subraya. Se elimina la sombra violeta de 50 px.
- El botón pasa a link de texto con flecha: "Consultar por Terapia Saama →" abre WhatsApp con el mensaje armado (copy, punto 5). El verde se reserva para el CTA global del cierre de la página.
- Texto alineado a la izquierda, 4 líneas como máximo gracias a la reescritura de copy.
- Grilla: `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`.

### Dónde estamos
- Mapa a **ancho completo**, 55-60 vh.
- Tarjeta blanca sobre el mapa (esquina inferior izquierda en escritorio, debajo del mapa en celular) con: dirección, horario `[NEED]`, botón "Cómo llegar" y botón WhatsApp.
- Se elimina el párrafo en 2rem de columna angosta.

### Contacto
- Columna izquierda: **bloque WhatsApp primero**, grande, con el número visible y el botón verde. Es el camino de menor esfuerzo y debe ser lo primero que se ve.
- Columna derecha: formulario como alternativa, campos al 100 % de la columna, `font: inherit`, mínimo 16 px (evita el zoom en iOS), `autocomplete` en nombre y correo.
- Se reemplaza la ilustración del buzón por una foto del consultorio o de Sonia `[NEED]`. Si no hay foto, dejar la columna libre: es mejor que una ilustración sin relación.
- Botón de envío secundario (borde Tinta, fondo transparente) para que no compita con el verde.

### Footer (todas)
- Fondo Noche, texto Niebla. Tres columnas en escritorio (Sonia + WhatsApp / dirección / redes), una columna en celular.
- Íconos de redes con `aria-label="Instagram de Saama Godoy Cruz"` y `aria-label="Facebook de Saama Godoy Cruz"`, área táctil 44 px.
- Aviso médico en una línea chica (copy, punto 3).

### Header y menú (todas)
- Fondo Noche. Ítems en Niebla, sentence case, 500. Estado activo con **subrayado de 2 px en Alba**, no pastilla rellena. El texto activo conserva buen contraste.
- Botón "Pedir turno" siempre visible a la derecha del menú, en verde. En celular queda fuera de la hamburguesa.
- Logo 56 px (hoy 80 px).

---

## 4. Movimiento

Poco, y con un único momento orquestado.

| Dónde | Qué | Detalle |
|---|---|---|
| Hero | El anillo de rayos gira muy lento | `animation: spin 180s linear infinite`. Ambiente, no protagonista. |
| Hero | Entrada al cargar: eyebrow, título, subtítulo y botón suben 12 px con fade | 500 ms, escalonado 80 ms. Una vez. |
| Tarjetas | Foto con `scale(1.03)` al pasar el mouse | 200 ms `ease-out`. |
| Botones | Cambio de fondo | 150 ms. |

- Todo bajo `@media (prefers-reduced-motion: reduce) { * { animation: none; transition: none; } }`.
- Sin parallax, sin animaciones de scroll, sin partículas. En este rubro se busca calma, y el exceso de efectos da la sensación de "hecho en serie".

---

## 5. Calidad mínima de accesibilidad y responsive

- **Foco visible** en links, botones y campos: `outline: 3px solid #0E7C5A; outline-offset: 2px` (sobre fondo oscuro, Alba).
- **Áreas táctiles** de al menos 44 × 44 px (íconos del footer, ítems del menú móvil).
- **Contraste:** revisar todo par texto/fondo nuevo. Eliminar texto gris-violeta sobre lila del menú.
- **Imágenes:** agregar `width` y `height` (o `aspect-ratio`) para evitar saltos de layout. `loading="lazy"` en las que quedan bajo el fold.
- **`alt`:** los actuales describen bien; mantenerlos.
- **Breakpoints:** 600 px (una columna), 900 px (dos columnas), 1200 px (ancho máximo del contenido en `1100px`, centrado).
- **Contenedor:** `max-width: 1100px; margin-inline: auto; padding-inline: clamp(1rem, 4vw, 2rem)`. Hoy el contenido se pega al borde izquierdo en Qué es y Contacto.

---

## 6. Limpieza técnica que habilita el rediseño

El sitio usa SCSS (`scss/`). **Editar los `.scss` y recompilar**; el `estilo.css` se pisa.

1. `_variables.scss`: definir los 6 colores y la escala de tipografía como variables (hoy los colores están sueltos en cada archivo). Pasar a custom properties de CSS si se quiere cambiar tema sin recompilar.
2. Quitar `!important` de las fuentes. Resolver con `body { font-family }` y `h1, h2, h3 { font-family }`.
3. Reemplazar `* { margin: 0; padding: 0 }` por un reset más acotado. Hoy anula el espaciado de Bootstrap y obliga a recrearlo a mano.
4. Eliminar la regla global `a { text-transform: uppercase; font-weight: bold }`. Aplicarla solo a `.nav-link` si se quiere conservar en el menú.
5. `header { width: 100% }` en vez de `100vw`, y sacar `overflow-x: hidden` del body.
6. Footer: `body { display: flex; flex-direction: column; min-height: 100vh }` y `main { flex: 1 }`; quitar `position: absolute` y el `padding-bottom: 100px`.
7. Cargar fuentes con pesos y `display=swap`:
   `https://fonts.googleapis.com/css2?family=Forum&family=Albert+Sans:wght@400;500;600&display=swap`
   Quitar las líneas `preconnect` duplicadas (aparecen dos veces en cada página).
8. Unificar el bloque del header y footer: hoy se repite idéntico en 5 archivos HTML. Si no se quiere pasar a un generador, al menos mantener un solo conjunto de clases (`footerTerapeutaBootsrap` tiene un typo y se duplica con `footerTerapeuta`).
9. `<html lang="es-AR">` (hoy `en`).
10. Cordillera: un SVG inline de ~1 KB (polígono de picos) en el hero. Sin imagen extra, sin peso de carga. El anillo sale de `img/logo-saama.png`; ideal pedir el original en SVG para que gire sin pixelarse.

---

## 7. Orden de trabajo sugerido

| Paso | Qué | Esfuerzo | Efecto |
|---|---|---|---|
| 1 | Variables, fuentes con pesos, quitar subrayado de `h1`, quitar mayúsculas globales, `max-width` en textos | Bajo | Mejora visible en todas las páginas |
| 2 | Header y menú nuevos con CTA verde, footer en flex con 3 columnas | Medio | Estructura común y botón siempre a mano |
| 3 | Hero de Inicio (crepúsculo, anillo, cordillera, botón) | Medio | La jugada principal |
| 4 | Tarjetas de Servicios alineadas, link con mensaje de WhatsApp | Bajo | Corrige hallazgos 7 y 8 |
| 5 | Contacto: bloque WhatsApp + formulario al 100 % | Bajo | Corrige 9 y 10 |
| 6 | Dónde estamos: mapa ancho + tarjeta | Bajo | Corrige 11 |
| 7 | Qué es Saama: columnas, cita destacada | Bajo | Corrige 5 y 6 |
| 8 | Movimiento, foco, contraste, revisión en celular | Bajo | Calidad final |

---

## 8. Material que hace falta

- [ ] Logo en **SVG** (o PNG grande sin fondo) para el anillo del hero
- [ ] Foto de Sonia y, si se puede, del consultorio (para Inicio y Contacto)
- [ ] Horarios y detalle de cómo llegar (para la tarjeta de Dónde estamos)
- [ ] Confirmar el verde `#0E7C5A` con el color real de los triángulos del logo
- [ ] Confirmar si se prefiere mantener Montserrat (menos cambio) o pasar a Albert Sans
