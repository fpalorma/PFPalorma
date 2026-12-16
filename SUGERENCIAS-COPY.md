# Sugerencias de copy y modificaciones: Saama Godoy Cruz

Revisión de las 5 páginas (`index.html`, `que-es-saama`, `servicios`, `donde-estamos`, `contacto`) con la skill de copywriting.

**Objetivo de la web:** que el visitante le escriba a la terapeuta (Sonia Mayor).
**Contexto:** consultorio individual en Godoy Cruz, Mendoza. Sin datos de años, clientes ni reseñas, así que no se inventa ninguno.
**Marca `[NEED: ...]`:** dato que solo vos o Sonia pueden aportar. Mientras no exista, esa línea no se escribe.

---

## 1. Diagnóstico

| Página | Situación | Qué significa |
|---|---|---|
| Inicio | **A** (casi en blanco) | Título + pregunta genérica + lista de temas. Hay que construir el argumento. |
| ¿Qué es Saama? | **B** (hay voz propia) | El texto tiene punto de vista ("El miedo paraliza, el conocimiento da alas"). Se conserva y se ordena. |
| Servicios | **B** | Descripciones con contenido pero vagas. Se afinan. |
| ¿Dónde estamos? | **C** | Funciona. Solo falta el paso siguiente. |
| Contacto | **B/C** | Texto correcto, pero el formulario no envía nada (ver punto 2). |

---

## 2. Lo más urgente (afecta directo a que te escriban)

Ordenado por impacto.

1. **El WhatsApp no es un link.** Está en el footer como texto (`2615138604`). En celular hay que copiarlo y pegarlo. Convertirlo en botón:
   ```html
   <a href="https://wa.me/5492615138604?text=Hola%20Sonia%2C%20quiero%20pedir%20un%20turno">
   ```
   Formato argentino de celular: `54` + `9` + característica sin 0 (`261`) + número sin el `15` (`5138604`). **Verificá que ese sea el número real antes de publicar.**
2. **El formulario de contacto no envía nada.** `<form action="">` no tiene destino y el campo de correo es `type="mail"` (debe ser `type="email"`). Alguien que lo complete cree que escribió y nadie recibe nada. Opciones: usar el WhatsApp como vía principal y dejar el formulario con un servicio como Formspree, o sacarlo.
3. **Ninguna página tiene un llamado a la acción.** Inicio, Qué es, Servicios y Dónde estamos terminan sin decirle al visitante qué hacer. Agregar un bloque final igual en todas (ver punto 4).
4. **Los botones "Más Info" de Servicios no hacen nada.** Reemplazarlos por un botón que abra WhatsApp con el servicio ya escrito (ver punto 5).
5. **Botón flotante de WhatsApp** visible en todas las páginas, sobre todo en celular.
6. **Claims de salud sin respaldo.** Ver punto 3. Es lo más delicado del sitio.

---

## 3. Claims que no se pueden sostener (y qué hacer)

El copy actual promete resultados médicos y de vida sin ninguna fuente. Además de bajar la confianza, en Argentina publicar curas o tratamientos sin matrícula puede traer problemas legales. No lo resuelvo yo: confirmalo con Sonia.

| Claim actual | Por qué falla | Alternativa que sí se sostiene | Qué lo desbloquearía |
|---|---|---|---|
| "Sintomatologías físicas", "mejorar la salud física, emocional y mental" | Sugiere tratar síntomas. Nada lo respalda. | Describir qué se hace en la sesión, no qué se cura. | Estudio citable o habilitación profesional que lo autorice. |
| "Fertilidad" | Promete un resultado médico. | Solo si Sonia confirma qué trabaja exactamente: "Bloqueos emocionales vinculados a la fertilidad" `[NEED: confirmar alcance]`. | Confirmación de Sonia + aviso de que no reemplaza tratamiento médico. |
| "Mejoras tanto en personas como en animales" | Afirmación sin evidencia. | Quitarla, o decir "también se aplica a animales" si es lo que Sonia ofrece. | Casos documentados con permiso. |
| "Desbloquear... fobias, adicciones" | Promesa clínica. | Quitar "adicciones" y "fobias" salvo respaldo. | Credencial clínica o estudio. |
| "de forma sencilla y rápida" | "Rápida" no tiene número ni fuente. | "No usa instrumental, fármacos, hipnosis ni manipulaciones musculares" (esto sí lo dice la fuente). | Duración típica `[NEED: cuántas sesiones, cuánto dura cada una]`. |
| "todo lo que vivimos es tan solo un reflejo de lo que pensamos" | Se lee como hecho. | Atribuirlo al método: "Para SAAMA, todo lo que vivimos refleja lo que pensamos." | Nada. Es una premisa del método y así queda honesto. |
| "Método de Pensamiento Cuántico" | Término científico usado fuera de la física. | Se puede mantener si es el nombre oficial del método. Ponerlo entre comillas o atribuirlo ("método SAAMA®, que se presenta como..."). | Material oficial del método. |

**Recomendado:** agregar una línea fija en el footer o en Servicios:
> "Las sesiones son un acompañamiento complementario y no reemplazan la consulta ni el tratamiento médico."

**Credenciales:** el sitio no dice quién es Sonia ni qué formación tiene. No escribo "experta", "certificada" ni "formada en" sin dato. `[NEED: formación en SAAMA y Access Bars, si tiene certificación y de qué entidad]`.

---

## 4. Inicio

### Qué falla hoy
- `¿Querés mejorar tu vida?` lo podría escribir cualquier terapeuta, coach o gimnasio del país. No pasa el test de "la competencia lo escribe igual".
- No dice dónde está ni quién atiende.
- La lista mezcla temas muy distintos sin explicar qué se hace en cada uno ("Abundancia", "Sintomatologías físicas").
- No hay botón.

### Propuesta

**Eyebrow:** Terapia Saama y Barras de Acceso en Godoy Cruz, Mendoza

**H1:** Terapia Saama

**H2, opciones:**
- **A (recomendada):** ¿Sentís que algo te frena y no sabés qué es?
  *Razón:* usa la situación que el propio sitio describe en "Qué es" ("situaciones que te angustian o que sentís que no merecés"). Reconocible y sin prometer un resultado.
- **B:** Trabajamos los bloqueos que se repiten en tu vida.
  *Razón:* dice qué hace el servicio, no qué logra.
- **C:** Sesiones personalizadas con Sonia Mayor, en Godoy Cruz.
  *Razón:* la más segura y local. Funciona como subtítulo.

**Subtítulo:** Sesiones personalizadas con Sonia Mayor, en su consultorio de Godoy Cruz.

**Lista "Podés consultar por"** (reemplaza la actual; usa palabras de la gente y lo que el sitio ya respalda):
- Dolores de cabeza, fatiga, estrés y desánimo
- Bloqueos que te frenan en el trabajo, la creatividad o el dinero
- Limpieza energética de tu casa, terreno o negocio
- Fertilidad `[NEED: confirmar alcance, ver punto 3]`

Cambios y razón:
| Hoy | Propuesta | Por qué |
|---|---|---|
| Sintomatologías físicas | Dolores de cabeza, fatiga, estrés y desánimo | Son los síntomas que ya nombra la página de Servicios. Concreto y visualizable. |
| Revisión energética | (unir con limpieza energética) | Es el mismo servicio que en Servicios. Dos nombres confunden. |
| Bloqueos personales para alcanzar el éxito | Bloqueos que te frenan en el trabajo, la creatividad o el dinero | "Éxito" es abstracto. Servicios ya habla de éxito laboral, creatividad y dinero. |
| Limpieza de espacios (viviendas, terrenos, negocios, etc) | Limpieza energética de tu casa, terreno o negocio | Mismo nombre que Servicios, sin "etc". |
| Abundancia | (quitar o decir "dinero") | Palabra vaga. Ya queda cubierta por "dinero". |

**CTA principal (botón):** `Pedir turno por WhatsApp`
**Alternativas:** `Escribile a Sonia` · `Consultar por WhatsApp`
*Razón:* dice la acción y el canal. Evita "Contacto" o "Enviar".

**Microcopy bajo el botón:** `Respondemos de [NEED: días y horarios]`. Si no se puede prometer, omitir.

**Title:** `Terapia Saama y Barras de Acceso en Godoy Cruz, Mendoza | Sonia Mayor`
**Meta description:** `Sesiones de Terapia Saama, Barras de Acceso y limpieza energética con Sonia Mayor en Godoy Cruz, Mendoza. Pedí tu turno por WhatsApp.` (139 caracteres)

---

## 5. Servicios

### Qué falla hoy
- Títulos y descripciones usan el mismo molde: "herramienta... muy útil", "muchas cosas más". Vago.
- Cada tarjeta describe sin decir cómo es la sesión ni cómo se pide.
- `Más Info` no tiene destino.
- Falta duración, modalidad y valor `[NEED: duración de cada sesión, precio o rango, si hay primera consulta, si se paga seña]`. Si Sonia prefiere no publicar precio, decirlo: "El valor se consulta por WhatsApp".

### Propuesta por tarjeta

**Terapia Saama**
> Una sesión para ver de dónde vienen las situaciones que se repiten en tu vida y trabajar las emociones que las sostienen. Se aplica a vínculos, trabajo, creatividad, dinero, fobias y adicciones. También se usa con animales.

- Mantiene todo lo que dice hoy el sitio pero sin "muy útil" ni "integral".
- **Atención:** fobias, adicciones y animales siguen sin respaldo (ver punto 3). Si Sonia no puede sostenerlo, quitar esos tres.
- CTA: `Consultar por Terapia Saama`

**Barras de Acceso** (usar "Access Bars" una vez, entre paréntesis)
> Access Bars (Barras de Acceso) consiste en tocar suavemente una serie de puntos de la cabeza con la intención de soltar tensiones. Sesión tranquila, sin instrumental.
- Se quita "mejorar la salud física, emocional y mental" y "mayor sentido de paz y felicidad" (promesas sin fuente).
- CTA: `Consultar por Barras de Acceso`

**Limpieza energética**
> Sesión para detectar lo que debilita tu cuerpo energético y eliminarlo. La gente suele consultar por dolores de cabeza, fatiga, estrés y desánimo. También se hace en casas, terrenos y negocios.
- "Existen muchos síntomas que se presentan con frecuencia en la sociedad" es relleno. Se reemplaza por quién consulta y para qué.
- Unificar el nombre con Inicio ("Limpieza energética", no "Revisión energética").
- CTA: `Consultar por limpieza energética`

**Cada botón debe abrir WhatsApp con el servicio escrito**, por ejemplo:
`https://wa.me/5492615138604?text=Hola%20Sonia%2C%20quiero%20consultar%20por%20Barras%20de%20Acceso`

**Title:** `Servicios: Terapia Saama, Barras de Acceso y limpieza energética | Godoy Cruz`
**Meta description:** `Terapia Saama, Barras de Acceso y limpieza energética en Godoy Cruz, Mendoza. Elegí tu sesión y escribile a Sonia por WhatsApp.`

---

## 6. ¿Qué es Saama?

**Diagnóstico B:** hay voz y hay una línea muy buena. Se conserva el vocabulario y se ordena, no se reescribe de cero.

### Qué falla hoy
- Un único párrafo de ~140 palabras. En celular nadie lo lee entero.
- Mezcla tres ideas: qué es, cómo se trabaja, qué vas a lograr.
- Cambia entre voseo ("Querés", "Seguinos") y tuteo ("aprenderás"). Unificar en voseo, que es lo que se habla en Mendoza.
- Errores: `orígen` (origen), `identifcarlos` (identificarlos), `refejo` (reflejo), título de pestaña `Qúe es`.

### Propuesta (3 bloques con subtítulo)

**H1:** ¿Qué es Saama?

**Qué es**
> SAAMA® es un método de Pensamiento Cuántico que se aplica en el día a día. No usa instrumental, fármacos, hipnosis ni manipulaciones musculares.

**Cómo se trabaja**
> En la sesión vas a ver de dónde vienen las situaciones que te angustian o que sentís que no merecés. Aprendés a identificarlas, a reconocerlas y después a cambiarlas. Para SAAMA, todo lo que vivimos refleja lo que pensamos, y por eso trabajamos las emociones bloqueadas en tu inconsciente.

**Qué te llevás**
> El miedo paraliza, el conocimiento da alas. En SAAMA te damos las herramientas para que explores y hagas tuyo un cambio de forma de vivir.

- "El miedo paraliza, el conocimiento da alas" se conserva. Es lo más memorable del sitio.
- Se quita "para alcanzar todas tus metas" ("todas" es absoluto sin respaldo) y "sencilla y rápida".
- Se cambia "conseguimos que tu realidad cambie" (promesa) por una descripción de lo que se trabaja.

**CTA al final:** `Escribile a Sonia y contale qué querés trabajar`

**Title:** `¿Qué es la terapia Saama? | Godoy Cruz`
**Meta description:** `Conocé el método SAAMA®: cómo se trabaja una sesión y qué podés consultar con Sonia Mayor en Godoy Cruz, Mendoza.`

**Falta, y vale más que cualquier reescritura:** una sección "Quién es Sonia" con foto y 2-3 líneas en primera persona. Con cero reseñas, la persona es la única prueba de confianza disponible. `[NEED: foto, cómo llegó a SAAMA, desde cuándo atiende (solo si lo quiere decir)]`.

---

## 7. ¿Dónde estamos?

**Diagnóstico C:** el contenido funciona. Solo falta el siguiente paso.

- Hoy: `El consultorio se encuentra ubicado en la calle Paula Albarracín 606 de Godoy Cruz, Mendoza.`
- Propuesta: `Paula Albarracín 606, Godoy Cruz, Mendoza.` (más corto, mismo dato)
- Agregar debajo del mapa: `Atendemos con turno previo. Pedilo por WhatsApp.` + botón.
  - Solo si es cierto que se atiende con turno. `[NEED: confirmar]`
- Agregar `[NEED: horarios de atención, referencias para llegar, si hay estacionamiento, si hay colectivo cerca]`.
- Link `Cómo llegar` que abra Google Maps (mejor para quien está en el celular).
- **Title:** `Dónde estamos | Consultorio en Paula Albarracín 606, Godoy Cruz`
- **Meta description:** corregir "En está página" por "En esta página". Propuesta: `Consultorio de Sonia Mayor en Paula Albarracín 606, Godoy Cruz, Mendoza. Mirá el mapa y pedí tu turno.`

---

## 8. Contacto

### Qué falla hoy
- Dos caminos (teléfono y formulario) y el formulario no funciona.
- Mezcla de trato: "Contactanos" (voseo) y "Su mensaje" (usted).
- "Escribirnos", "Contactanos": hay una sola terapeuta. Hablar en singular suena más cercano. Ojo: el sitio también usa "Saama Godoy Cruz" como "nosotros". Decidir una persona y mantenerla: la recomendación es Sonia en tercera persona o primera persona, pero consistente.
- Placeholder `sonia@saamagodoycruz.com` parece un correo real. Si no existe, usar uno claramente de ejemplo (`tunombre@correo.com`).
- Botón de envío sin texto (`<input type="submit">` muestra "Enviar" del navegador). Poner `Enviar consulta`.

### Propuesta

**H1:** Pedí tu turno
*(Alternativa: "Escribile a Sonia")*

**Texto:**
> Escribile a Sonia por WhatsApp al 2615138604 y coordinan tu turno. Si preferís, dejá tu consulta acá abajo.

**Botón principal, grande y primero:** `Pedir turno por WhatsApp`

**Formulario (secundario):**
- Labels: `Correo` · `Nombre y apellido` · `Tu mensaje`
- Placeholder del mensaje: `Hola Sonia, quiero consultar por...`
- Botón: `Enviar consulta`
- Mensaje después de enviar: `Gracias, Sonia te responde [NEED: plazo real]`. No prometer plazo sin confirmarlo.

**Title:** `Contacto y turnos | Saama Godoy Cruz`
**Meta description:** `Pedí tu turno con Sonia Mayor por WhatsApp o dejá tu consulta. Terapia Saama y Barras de Acceso en Godoy Cruz, Mendoza.`

---

## 9. Footer y elementos en todas las páginas

- **Footer:** `Terapeuta: Sonia Mayor` + WhatsApp como link con ícono + `Paula Albarracín 606, Godoy Cruz`. Hoy el footer no dice dónde es.
- **Aviso:** línea complementaria (ver punto 3).
- **Nombre del sitio:** "Saama Godoy Cruz es un centro de atención personalizada" (en la meta description) sugiere un centro con equipo. Es un consultorio con una terapeuta. Cambiar a: `Consultorio de terapia Saama en Godoy Cruz, a cargo de Sonia Mayor.`
- **`<meta name="keywords">`:** los buscadores lo ignoran. Se puede borrar. Sí vale usar esas palabras ("Access Bars", "Godoy Cruz", "terapia alternativa") dentro de títulos y textos.
- **`<html lang="en">`** en las 5 páginas: cambiar a `lang="es-AR"`.

---

## 10. Prueba social sin inventar nada

Hoy no hay datos, y eso está bien. Lo que se puede hacer de forma honesta:

1. **Pedir a 3 o 4 personas atendidas que escriban una frase** y autoricen publicarla con su nombre o iniciales. Eso es una reseña real. Hasta entonces, no hay sección de testimonios.
2. **Mostrar el Instagram** (`@saama.godoycruz`), que ya está enlazado, con 3 publicaciones recientes incrustadas.
3. **Foto de Sonia y del consultorio.** Una persona real y un lugar real reemplazan la falta de reseñas.
4. **Cómo es la primera sesión** (paso a paso, 3 líneas): reduce el miedo a pedir turno. `[NEED: relato de Sonia de cómo transcurre]`.
5. **Preguntas frecuentes**, solo con respuestas reales: ¿cuánto dura?, ¿cuánto cuesta?, ¿hace falta experiencia previa?, ¿se puede ir con alguien?

---

## 11. Datos que necesito de Sonia (resumen de `[NEED]`)

- [ ] Número de WhatsApp confirmado y formato final
- [ ] Formación y certificación en SAAMA y Access Bars
- [ ] Qué trabaja exactamente en "fertilidad"
- [ ] Si trabaja fobias, adicciones y animales y cómo lo describe ella
- [ ] Duración de cada sesión, cantidad típica de sesiones, valor o si se consulta
- [ ] Horarios de atención y plazo real de respuesta
- [ ] Si se atiende solo con turno previo
- [ ] Foto de Sonia, 2-3 líneas sobre cómo llegó a SAAMA
- [ ] Si existe el correo `sonia@saamagodoycruz.com`
- [ ] Confirmación de que el aviso "no reemplaza tratamiento médico" va en el sitio

---

## 12. Orden sugerido de trabajo

1. Link de WhatsApp en footer + botón flotante (15 min, mayor impacto).
2. Botones de Servicios con mensaje prefijado.
3. Reescribir Inicio (eyebrow, H2, lista, CTA).
4. Arreglar o quitar el formulario.
5. Bajar claims de salud + agregar aviso.
6. Reordenar "Qué es" en 3 bloques y corregir typos.
7. CTA final en Dónde estamos y Qué es.
8. Meta titles y descriptions, `lang="es-AR"`.
9. Sección "Quién es Sonia" cuando haya foto y texto.
