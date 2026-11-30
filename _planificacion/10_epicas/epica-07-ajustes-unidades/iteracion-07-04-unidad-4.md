# Iteración 07-04 · Unidad 4: crea tu habilidad, gtd-visual y producto final en HTML

- **Épica:** 07 · Ajustes de contenido por unidad
- **Estado:** En revisión
- **Rama sugerida:** iteracion/07-04-unidad-4
- **Depende de:** 07-03 (Terminada; U3 publicada completa, dicho por el desarrollador el 2026-11-25)
- **Especificación:** —
- **RDA relacionadas:** RDA-004 (identidad visual), RDA-009 (contenido en colecciones), RDA-010 (descargas), RDA-012 (síntesis con límites)
- **Hallazgos que cierra:** U4-1 a U4-9 de esta iteración (abajo)

## Objetivo

Que la Unidad 4 del sitio diga lo mismo que el instructor enseñará el miércoles 02-12-2026: crear una habilidad (skill) propia en Gemini con la cuenta corporativa de GTD y presentarla a la jefatura en 3 diapositivas en HTML con gtd-visual, siguiendo el PDF único `u4-guia-completa.pdf`, con sus 9 descargas publicadas. Sin cambiar el diseño. El sitio queda listo para publicar a más tardar el martes 01-12-2026.

## Hallazgos de la preparación de la U4 (2026-11-25 y 2026-11-26)

Decisiones dichas por el desarrollador; mandan sobre el contenido actual de `u4.yaml` y `bloques/u4`.

1. **U4-1 · Foco.** Crear una habilidad (skill) en Gemini. La demostración central es gtd-visual creada en vivo. El proyecto integrador es la habilidad propia del participante, elegida desde su Mapa de oportunidades de la U1 con 5 filtros y combinada con gtd-visual en unas 3 diapositivas en HTML para su jefatura. Salen las «3 skills obligatorias», optimizador-prompts y gtd-visual como bloques propios, la herramienta de investigación del integrador y Calendar.
2. **U4-2 · Cuenta.** Cuenta corporativa de GTD en gemini.google.com, desde el navegador, en equipos Windows.
3. **U4-3 · Término y botones.** «Habilidad (skill)» la primera vez y luego «habilidad». Se invoca con «@» (el «/» ya no existe). Ruta: barra lateral «Personalizar» → pestaña «Habilidades»; «Crear» ▾ ofrece «Crear con Gemini», «Crear manualmente» y «Subir». Menú «⋯»: Usar ahora, Editar con Gemini, Editar manualmente, Compartir habilidad, Descargar, Sustituir habilidad, Desinstalar, Eliminar. Los ajustes del participante se hacen con «⋯» → «Editar manualmente»; «Editar con Gemini» no se enseña.
4. **U4-4 · Salida.** Las habilidades no funcionan con Canvas. Todo pedido a gtd-visual termina en «Entrégala en HTML». El sitio no menciona Canvas, Google Slides, Deep Research ni imprimir a PDF.
5. **U4-5 · optimizador-prompts.** Solo descarga opcional, sin bloque ni ejercicio.
6. **U4-6 · Entrega.** Por correo, solo a contacto@felipecuevas.dev, con el ZIP de la habilidad, el HTML de las diapositivas y la reflexión de 4 preguntas en el cuerpo. Nadie comparte enlaces.
7. **U4-7 · Datos y carriles.** Sin carriles extra. Solo datos ficticios o públicos; la tarea se describe en genérico (sin nombres de clientes, colegas, empresas ni datos internos).
8. **U4-8 · Descargas.** Pasan de 4 `SKILL.md` a 9 (guía, gtd-visual, Mapa, Banco, 4 plantillas en ZIP y optimizador opcional). Salen la plantilla `mi-semana-laboral` y los 4 `SKILL.md` antiguos con sus carpetas.
9. **U4-9 · Recursos.** Sale `crear-skills-gemini-cli`; entra la página de ayuda «Transición de Gems a habilidades».

El título de la unidad se mantiene: «Gemini Skills & Proyecto Integrador».

## Punto de partida

Verificado en el repositorio el 2026-11-30, en `main` (`20cb2fe`):

- `u4.yaml`: `objetivo`, `objetivoBreve`, `miniProyecto` («Mi caja de herramientas IA», 3 skills), `entregable` y 6 ítems de `terminadoCuando` con optimizador, Canvas implícito y calendario; 6 recursos (incluye `crear-skills-gemini-cli`); 4 descargas `SKILL.md`; `notaDescargas` sobre las 4 carpetas. Sin `holguraMin`.
- Bloques: 2+3, 3+9, 3+20, 3+22, 3+22, 2+23, 0+5 = 120. Contenido con «/», Canvas, Calendar, Editar con Gemini, carriles extra y Deep Research.
- 4 prompts en la U4 (`prompt-a-la-rapida`, `regla-propia-ingles`, `regla-propia-tono`, `presentacion-gtd-visual`), ninguno insertado con `<div data-prompt>`; 29 en el sitio.
- `crear-skills-gemini-cli` solo lo usa la U4 (ficha y «Profundiza» del bloque 4).
- `src/lib/descargas.ts` ya acepta `.zip`.
- Los 7 archivos nuevos están en la raíz de `public/descargas/`, sin commit: `u4-guia-completa.pdf`, `gtd-visual.zip`, `plantilla-en-blanco.zip`, `analista-planillas.zip`, `resumen-ejecutivo.zip`, `plan-semanal.zip` y `optimizador-prompts.zip`. Cada ZIP trae `SKILL.md` en su carpeta principal; `gtd-visual.zip` suma `assets/` con el logo en SVG y PNG.
- Línea base (Chrome del sistema, movimiento reducido, F3 con `innerText`): palabras U1/U2/U3/U4 297/325/349/305; cada unidad 823 px en 1440 × 900 (claro y oscuro); U4 2411 px en 360 px; 56 `<dialog>`; 29 prompts; 1 `h1`; build con 0 marcadores.

## Alcance y entregables

1. **Minutos.** Tabla de «Contenido aprobado» (55 + 65 = 120, sin `holguraMin`).
2. **Ficha (`u4.yaml`).** `objetivo`, `objetivoBreve`, `miniProyecto`, `entregable`, `terminadoCuando`, `recursos`, `descargas` y `notaDescargas`. El título no cambia.
3. **Bloques.** Los 7 archivos se reescriben según la estructura aprobada: «Conceptos clave» breve y «Práctica» corta que remite a «Guía completa, ejercicio N», sin repetir los pasos del PDF.
4. **Prompts.** Salen los 4 actuales; entran `prueba-gtd-visual` (bloque 1), `inicio-crear-con-gemini` (bloque 3) y `producto-final` (bloque 5), insertados con `<div data-prompt>` y con texto idéntico al PDF. El sitio queda con 28.
5. **Descargas.** 9 en la U4, en el orden aprobado; entradas nuevas en `descargas.yaml`; sale `plantilla-mi-semana-laboral`; se cambian las rutas de las 3 plantillas que se mantienen al ZIP de la raíz; se borran los 4 `SKILL.md` antiguos y la carpeta `public/descargas/plantillas-alumnos/` si queda vacía (decisión del desarrollador).
6. **Recursos.** Sale `crear-skills-gemini-cli` (de `u4.yaml`, de «Profundiza» y de `recursos.yaml`); entra `transicion-gems-habilidades-ayuda`. La U4 queda con 6. «Profundiza» se reasigna por bloque con aprobación.
7. **Síntesis.** Se proponen las de los 7 bloques con su conteo y se publican solo con aprobación (RDA-012). Meta: la U4 en 300 palabras o menos (línea base 305, backlog 33).

## Contenido aprobado (copiar tal cual)

> Aprobado por el desarrollador el 2026-11-30 («Aprobado todo, sin renombrar el recurso»).

### Minutos por bloque (decididos por el desarrollador; suman 120, sin holgura)

| Archivo | Título | `microcharlaMin` | `practicaMin` | `minutos` | Ejercicio de la Guía |
| :------ | :----- | ---: | ---: | ---: | :--- |
| bloque-0 | Repaso, brief y paso a la práctica | 6 | 0 | 6 | — |
| bloque-1 | De Gems a habilidades e instala gtd-visual | 6 | 8 | 14 | 1 |
| bloque-2 | Anatomía de una habilidad y tu tarea candidata | 6 | 8 | 14 | 2 |
| bloque-3 | Crea tu habilidad | 32 | 14 | 46 | 3 |
| bloque-4 | Prueba, ajusta y descarga | 0 | 12 | 12 | 4 |
| bloque-5 | Combina dos habilidades: producto final | 5 | 15 | 20 | 5 |
| cierre | Cierre del curso | 0 | 8 | 8 | Correo |
| **Total** | | **55** | **65** | **120** | |

### Prompts (texto del PDF, entregado por el desarrollador)

- `prueba-gtd-visual` · «Prueba de gtd-visual» (bloque 1): «Crea una presentación de 3 diapositivas con la marca GTD para la jefatura sobre este informe ficticio: Red Sur inspeccionó 42 de 48 nodos en el trimestre, hubo 2 cortes no programados que sumaron 95 minutos y el presupuesto se ejecutó en un 87 %. Entrégala en HTML.»
- `inicio-crear-con-gemini` · «Prompt de inicio · Crear con Gemini» (bloque 3): «Quiero crear una habilidad para esta tarea que repito en mi trabajo: [describe la tarea en genérico, sin nombres de clientes, colegas ni empresas]. La hago [cada cuánto]. Antes de crearla, hazme las preguntas que necesites sobre qué información recibe, qué pasos sigue, qué formato debe entregar y qué nunca debe hacer. El nombre debe ir en minúsculas y con guiones. Para probarla usaré solo datos ficticios.»
- `producto-final` · «Producto final» (bloque 5): «Crea una presentación de 3 diapositivas con la marca GTD para mi jefatura que presente mi habilidad: (1) qué tarea resuelve y por qué la elegí, (2) cómo funciona, con un ejemplo de resultado usando datos ficticios, y (3) cuánto tiempo estimo ahorrar por semana y el próximo paso. Usa solo esta información: tarea: [ ]; pasos: [ ]; ejemplo ficticio: [ ]; ahorro estimado: [ ]. Entrégala en HTML.»

Descripciones aprobadas:

- `prueba-gtd-visual`: «Primer pedido a gtd-visual: 3 diapositivas para la jefatura con un informe ficticio. Pégalo después de elegir gtd-visual con «@».»
- `inicio-crear-con-gemini`: «Pégalo en «Crear con Gemini» y completa los corchetes: Gemini te hará preguntas sobre tu tarea antes de redactar la habilidad.»
- `producto-final`: «Pégalo después de elegir con «@» tu habilidad y gtd-visual, y completa los corchetes con tu información, en genérico y con datos ficticios.»

### Descargas (9, en este orden)

| # | id | Título | Archivo |
| ---: | :- | :----- | :------ |
| 1 | `u4-guia-completa` | Guía completa · Sección Práctica U4 | `/descargas/u4-guia-completa.pdf` |
| 2 | `gtd-visual` | gtd-visual · habilidad con la marca GTD | `/descargas/gtd-visual.zip` |
| 3 | `u1-mapa-oportunidades` (existente) | Mapa de oportunidades | `/descargas/u1-mapa-oportunidades.pdf` |
| 4 | `u1-banco-tareas` (existente) | Banco de tareas | `/descargas/u1-banco-tareas.pdf` |
| 5 | `plantilla-en-blanco` | Plantilla en blanco | `/descargas/plantilla-en-blanco.zip` |
| 6 | `plantilla-analista-planillas` | Analista de planillas | `/descargas/analista-planillas.zip` |
| 7 | `plantilla-resumen-ejecutivo` | Resumen ejecutivo | `/descargas/resumen-ejecutivo.zip` |
| 8 | `plantilla-plan-semanal` | Plan semanal | `/descargas/plan-semanal.zip` |
| 9 | `optimizador-prompts` | Optimizador de prompts (opcional) | `/descargas/optimizador-prompts.zip` |

Rutas en la raíz de `public/descargas/` (decisión del desarrollador del 2026-11-30).

`notaDescargas`: «Los ZIP se suben a Gemini tal como los descargas, sin descomprimirlos: «Personalizar» → «Habilidades» → «Crear» → «Subir». Las 4 plantillas son puntos de partida para el camino B, y `optimizador-prompts` es opcional, para después del curso.»

### Recursos (6) y «Profundiza»

- Nuevo: `transicion-gems-habilidades-ayuda` · documento · «Transición de Gems a habilidades (Ayuda de Gemini)» · `support.google.com` · https://support.google.com/gemini/answer/18560919. `transicion-gems-skills` no se renombra.
- Se mantienen `crear-administrar-skills`, `skills-app-gemini-workspace`, `transicion-gems-skills`, `anuncio-skills` y `formato-skill-md-gemini-enterprise`.
- «Profundiza»: bloque 1 → `transicion-gems-habilidades-ayuda`, `transicion-gems-skills`, `skills-app-gemini-workspace`, `anuncio-skills`; bloque 2 → `formato-skill-md-gemini-enterprise`; bloque 3 → `crear-administrar-skills`; bloques 0, 4, 5 y cierre, sin «Profundiza».

### Ficha (`u4.yaml`)

- `objetivoBreve`: «Crear tu propia habilidad (skill) en Gemini, probarla y presentarla a tu jefatura con gtd-visual.»
- `objetivo`: «que cada participante entienda qué es una habilidad (skill) de Gemini y por qué reemplaza a los Gems, instale gtd-visual, elija una tarea de su trabajo con 5 filtros, la convierta en su propia habilidad, la pruebe y la ajuste, y la presente a su jefatura en 3 diapositivas en HTML con la marca GTD.»
- `miniProyecto.titulo`: «Mi propia habilidad de Gemini»
- `miniProyecto.descripcion`: «Cada participante elige una tarea que repite en su trabajo, la convierte en una habilidad de Gemini, la prueba con datos ficticios y la combina con gtd-visual para presentarla a su jefatura en 3 diapositivas en HTML con la marca GTD.»
- `entregable`: «Habilidad propia en ZIP y 3 diapositivas en HTML con gtd-visual, enviadas por correo con tu reflexión»
- `terminadoCuando`:
  1. «Explico en 2 frases qué es una habilidad (skill) y por qué reemplaza a los Gems.»
  2. «Instalé gtd-visual y generé una presentación en HTML con el logo oficial.»
  3. «Elegí mi tarea candidata con los 5 filtros y la escribí en genérico.»
  4. «Creé mi habilidad, la probé 3 veces, la ajusté y la descargué en ZIP.»
  5. «Combiné mi habilidad con gtd-visual en 3 diapositivas en HTML.»
  6. «Envié por correo el ZIP, el HTML y mi reflexión, y usé solo datos ficticios o públicos.»

### Síntesis (RDA-012)

| Bloque | `resumen` | `haras` | `claves` |
| :----- | :-------- | :------ | :------- |
| 0 | Repasa lo que hiciste en las tres unidades anteriores, conoce la meta del día, las reglas y cómo usar la Guía completa. | Conoce la meta: tu propia habilidad, presentada a tu jefatura. | Hoy conviertes una tarea que repites en una habilidad. · Solo datos ficticios o públicos y entrega por correo. |
| 1 | Qué es una habilidad (skill), en qué se diferencia de un Gem, cómo se llama con «@» y qué pasa con los Gems de empresa. | Instala gtd-visual y genera tu primera presentación en HTML. | Una habilidad se llama con «@» en cualquier conversación. · Todo pedido a gtd-visual termina en «Entrégala en HTML». |
| 2 | Cómo se arma una habilidad por dentro (nombre, descripción, instrucciones y archivos) y cómo elegir la tarea que conviene convertir. | Elige tu tarea candidata con los cinco filtros. | La descripción decide cuándo Gemini activa la habilidad. · Elige una tarea que puedas probar hoy. |
| 3 | Mira cómo se crea gtd-visual en vivo, conoce las tres formas de crear una habilidad y crea la tuya con la lista de revisión. | Crea tu habilidad con Gemini o desde una plantilla. | El logo va copiado dentro: la IA nunca lo dibuja. · Revisa el nombre y la descripción antes de pulsar «Crear». |
| 4 | Prueba tu habilidad con tres casos ficticios, ajústala según lo que falló y descárgala como ZIP para tu entrega. | Prueba tu habilidad tres veces, ajústala y descárgala. | Probar, ajustar y volver a probar. · Lo que más se corrige: la descripción y el formato. |
| 5 | Combina tu habilidad con gtd-visual en un mismo pedido y presenta tu habilidad a tu jefatura en tres diapositivas en HTML. | Crea tus tres diapositivas en HTML con gtd-visual. | Tu habilidad aporta el contenido; gtd-visual, la marca. · Sin «Entrégala en HTML», Gemini puede inventar el logo. |
| Cierre | Envía tu habilidad y tus diapositivas por correo al instructor, con tu reflexión, y repasa el recorrido de las cuatro clases. | Enviarás por correo tu habilidad, tus diapositivas y tu reflexión. | La IA no reemplaza tu talento, lo multiplica. · Las habilidades que descargaste son tuyas. |

### Cuerpos de los bloques

Aprobados tal como se propusieron el 2026-11-30 y publicados literalmente en `src/content/bloques/u4/` (bloque-0 a bloque-5 y cierre): repaso, meta, reglas y Guía (bloque 0); conceptos de habilidad, «@», «Personalizar» → «Habilidades», Gems de empresa no antes del 1-03-2027, práctica del ejercicio 1 y regla de oro (bloque 1); anatomía de `SKILL.md`, los 5 filtros y práctica del ejercicio 2 (bloque 2); demostración de gtd-visual, 3 formas de crear, lista de revisión y práctica del ejercicio 3 (bloque 3); ciclo probar-ajustar y práctica del ejercicio 4 con «Editar manualmente» y «Descargar» (bloque 4); dos habilidades en un pedido, «Entrégala en HTML» y práctica del ejercicio 5 (bloque 5); entrega por correo, reflexión de 4 preguntas, recorrido, compromiso, «son tuyas» y el lema (cierre). No se repiten aquí para no duplicar el texto publicado.

## Decisiones del desarrollador

- 2026-11-25 y 2026-11-26 · Hallazgos U4-1 a U4-9 (arriba), estructura y minutos, 5 filtros, reflexión de 4 preguntas, 3 prompts, 9 descargas y 6 recursos.
- 2026-11-30 · Las 5 plantillas y el optimizador se publican desde la raíz de `public/descargas/`; no se mueven. Al borrar los 4 `SKILL.md` antiguos se borra también `public/descargas/plantillas-alumnos/` si queda vacía.
- 2026-11-30 · La excepción `SKILL.md` de la expresión regular de `src/content.config.ts` queda sin uso y no se toca; se anota como propuesta.
- 2026-11-30 · Nuevo plazo de publicación: martes 01-12-2026; la clase sigue el miércoles 02-12-2026.
- 2026-11-30 · La 07-03 queda Terminada (U3 publicada completa, dicho por el desarrollador el 2026-11-25; no verificado por el agente).
- 2026-11-30 · Rama `iteracion/07-04-unidad-4` aprobada.
- El cierre de la épica 07 no se hace en esta entrega: el desarrollador lo pide aparte.

## Tareas

1. Medir la línea base (hecho, ver «Punto de partida»).
2. Proponer en un solo mensaje ficha, bloques, síntesis, descripciones de prompts, nota y títulos de descargas, título del recurso y «Profundiza», con su conteo de palabras; esperar aprobación y copiarla en «Contenido aprobado».
3. Aplicar la ficha (`u4.yaml`).
4. Aplicar los 7 bloques con los 3 prompts insertados con `<div data-prompt>`.
5. Aplicar `descargas.yaml` y borrar los 4 `SKILL.md` antiguos y su carpeta vacía.
6. Aplicar `recursos.yaml` y «Profundiza».
7. Verificar: build, `astro check`, grep, prompts contra el PDF, descargas y rutas antiguas en `pnpm preview`, `git diff --stat` y métricas.
8. Escribir `bitacora-07-04.md`, actualizar `registro-pendientes.md` y la definición, y sugerir el commit.

## Tareas del desarrollador

1. Dejar los 7 archivos nuevos en `public/descargas/` (hecho).
2. Aprobar textos, síntesis y títulos.
3. Revisar en `pnpm preview`, hacer commit, push y merge, y comprobar las 9 descargas en producción a más tardar el martes 01-12-2026.

## Criterios de aceptación

- [x] `pnpm build` y `pnpm astro check` sin errores ni advertencias, y guardia de marcadores en 0.
- [x] Los minutos suman 120 = 55 + 65 (suma de `microcharlaMin` y `practicaMin` de los 7 archivos).
- [x] `grep -rniE "canvas|calendar|mi-semana-laboral|carril|editar con gemini|deep research|google ai plus|cuenta personal|demo day|tres skills|3 skills|/optimizador|/gtd-visual|/analista|/resumen" src/content/bloques/u4 src/content/unidades/u4.yaml` no devuelve resultados dirigidos al participante.
- [x] Los 3 prompts de la U4 son idénticos al PDF (`pdftotext`, espacios normalizados) y el sitio tiene 28 prompts.
- [x] La U4 muestra «Descargas (9)» en el orden aprobado; las 9 responden 200 en `pnpm preview` con formato y peso; las 4 rutas antiguas de `SKILL.md` responden 404.
- [x] La U4 muestra 6 recursos, con la URL nueva.
- [x] Sin cambios de diseño: `git diff --stat` solo toca `src/content/`, `public/descargas/` y `_planificacion/`.
- [x] Métricas reportadas: palabras por unidad, alto de la U4 en 1440 × 900 (claro y oscuro) y en 360 px, `<dialog>`, prompts y `h1`.

## Riesgos

- **La U4 pasa de 300 palabras:** con 9 descargas y 3 prompts nuevos el texto visible puede crecer; se avisa y no se recorta contenido aprobado.
- **9 tarjetas de descarga cambian el alto de la U4:** se mide en 1440 × 900 y 360 px y se avisa.
- **Botones de Gemini que cambien antes de la clase:** el sitio usa los nombres del PDF; si cambian, es una corrección menor.
- **La excepción `SKILL.md` del esquema queda sin uso:** no se toca; queda como propuesta.

## Fuera de alcance

- Cierre de la épica 07 y propuesta de la épica siguiente (el desarrollador las pide aparte).
- U1, U2 y U3, salvo el cierre documental de la 07-03; backlog 37.
- Cambios de diseño, componentes, estilos, JavaScript, dependencias o esquema (`src/content.config.ts`).
- Generar o editar los ZIP y el PDF: los entrega el desarrollador.

## Datos requeridos

### Del cliente

- Ninguno nuevo.

### Del desarrollador

- Aprobaciones de la tarea 2.
