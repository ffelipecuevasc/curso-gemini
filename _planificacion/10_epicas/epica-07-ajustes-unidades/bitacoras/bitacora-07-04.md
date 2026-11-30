# Bitácora 07-04 · Unidad 4: crea tu habilidad, gtd-visual y producto final en HTML

- **Fecha:** 2026-11-30
- **Agente:** Claude Code (Claude Opus 5.5)
- **Rama:** iteracion/07-04-unidad-4 (creada por el agente desde `main` en `20cb2fe`, con aprobación del desarrollador; incluye los 7 archivos nuevos de `public/descargas/`, que no tenían commit)
- **Estado final:** En revisión

## Resumen

La U4 dice ahora lo que el instructor enseñará el 2026-12-02:

- crear una habilidad (skill) propia en Gemini con la cuenta corporativa de GTD;
- es una clase de 55 min de explicación y demostraciones y 65 min de práctica, sin holgura;
- cada práctica remite a su ejercicio de `u4-guia-completa.pdf`;
- publica 3 prompts idénticos al PDF, 9 descargas y 6 recursos;
- la entrega es por correo, solo al instructor, con el ZIP, el HTML y la reflexión.

Salen las 3 skills obligatorias, optimizador-prompts y gtd-visual como bloques propios, Canvas, Calendar, Deep Research, «Editar con Gemini», el «/» y los carriles extra. No hay cambios de diseño, componentes, JavaScript, dependencias ni esquema. En la misma pasada la 07-03 quedó Terminada (dicho por el desarrollador el 2026-11-25).

## Archivos creados o modificados

| Archivo | Cambio |
| :------ | :----- |
| `public/descargas/u4-guia-completa.pdf`, `gtd-visual.zip`, `plantilla-en-blanco.zip`, `analista-planillas.zip`, `resumen-ejecutivo.zip`, `plan-semanal.zip`, `optimizador-prompts.zip` | Entran a git con esta iteración (los entregó el desarrollador) |
| `public/descargas/plantillas-alumnos/` | Borrados los 4 `SKILL.md` y sus carpetas; la carpeta quedó vacía y se borró (decisión del desarrollador) |
| `src/content/unidades/u4.yaml` | `objetivo`, `objetivoBreve`, `miniProyecto`, `entregable`, `terminadoCuando` (6), 6 recursos, 9 descargas y `notaDescargas` nueva. El título no cambia |
| `src/content/bloques/u4/*.md` | Los 7 archivos con títulos, minutos (55 + 65), cuerpos y síntesis aprobados; 3 prompts con `<div data-prompt>`; «Profundiza» en los bloques 1 a 3 |
| `src/content/descargas.yaml` | Plantillas apuntan a los ZIP de la raíz; «Libre» pasa a «Plantilla en blanco»; sale `plantilla-mi-semana-laboral`; entran `plantilla-plan-semanal`, `u4-guia-completa`, `gtd-visual` y `optimizador-prompts` |
| `src/content/recursos.yaml` | Sale `crear-skills-gemini-cli` (solo lo usaba la U4); entra `transicion-gems-habilidades-ayuda` |
| `_planificacion/…/iteracion-07-04-unidad-4.md` | Iteración nueva con el contenido aprobado |
| `_planificacion/…/iteracion-07-03-unidad-3.md` | Estado Terminada |
| `_planificacion/…/definicion-epica-07.md` | 07-03 Terminada, 07-04 En revisión y decisión de la U4 |
| `_planificacion/00_producto/registro-pendientes.md`, `registro-archivo.md` | Encabezado, filas 07-03 y 07-04, backlog 33, decisiones, propuesta e historial; la fila más antigua del historial pasa al archivo |

## Verificación

Método: `pnpm build`, `pnpm preview` en el puerto 4329 y `playwright-core` 1.49.1 instalado solo en el scratchpad, con el Chrome del sistema y movimiento reducido. Las palabras se miden con el fragmento F3 de la 06-06 (`innerText`).

| Medición | Línea base | Después |
| :------- | :--------: | :-----: |
| `pnpm build` / `pnpm astro check` | sin errores | sin errores ni advertencias / 0 errores, 0 advertencias, 0 sugerencias |
| Guardia de marcadores | 0 | 0 |
| Palabras U1 / U2 / U3 / U4 | 297 / 325 / 349 / 305 | 297 / 325 / 349 / **281** |
| Alto de cada unidad en 1440 × 900 | 823 px | 823 px (claro y oscuro) |
| Alto de la U4 en 360 px | 2411 px | 2266 px (claro y oscuro) |
| `<dialog>` | 56 | 57 |
| Prompts (`data-copiar`) | 29 | 28 |
| `h1` | 1 | 1 |
| Descargas en la U4 | 4 | 9 |

- **Minutos:** `microcharlaMin` suma 55 y `practicaMin` 65 en los 7 archivos.
- **Grep del criterio:** sin resultados (código de salida 1).
- **Prompts contra el PDF:** `pdftotext -enc UTF-8` y espacios normalizados: 3 de 3 idénticos (`prueba-gtd-visual`, `inicio-crear-con-gemini`, `producto-final`), y los 3 aparecen tal cual en `dist/index.html`.
- **`<dialog>` +1:** antes había 2 modales de prompts en la U4 (bloque 2 con 3 prompts y bloque 3 con 1); ahora hay 3 (bloques 1, 3 y 5, uno cada uno).
- **Descargas:** «Descargas (9)» en el orden aprobado, cada una con formato y peso (PDF 425,5 KB; ZIP 66,4 KB; PDF 192,9 KB; PDF 370,0 KB; ZIP 1,1 / 1,4 / 1,2 / 1,3 / 1,6 KB). Las 9 responden 200 en `pnpm preview`; las 4 rutas antiguas de `plantillas-alumnos/<carpeta>/SKILL.md` responden 404.
- **Recursos:** «Recursos (6)»; la URL nueva aparece 2 veces (ficha y «Profundiza» del bloque 1); 0 enlaces a geminicli.com.
- **Teclado:** los 3 «Ver prompt» de la U4 abren su modal con Enter, cada uno con 1 botón «Copiar»; Escape lo cierra y el foco vuelve al botón.
- **Capturas:** U4 en 1440 px y 360 px, en claro y oscuro: misma estructura que las otras unidades, sin cambios de diseño.
- **`git diff --stat`:** solo `src/content/`, `public/descargas/` y `_planificacion/`.

## Criterios de aceptación

- [x] Build y check sin errores ni advertencias, con 0 marcadores.
- [x] Minutos 55 + 65 = 120.
- [x] Grep sin resultados.
- [x] 3 prompts idénticos al PDF; 28 en el sitio.
- [x] «Descargas (9)» en orden, 200 con formato y peso; 4 rutas antiguas en 404.
- [x] 6 recursos con la URL nueva.
- [x] Sin cambios de diseño.
- [x] Métricas reportadas (tabla).

## Diferencias entre lo planificado y lo encontrado

- **Rutas de las plantillas:** el encargo las ubicaba en `/descargas/plantillas-alumnos/`; los ZIP llegaron a la raíz de `public/descargas/`. El desarrollador decidió publicarlos desde ahí, sin moverlos.
- **Fecha:** el encargo decía 2026-11-26 y plazo el 29-11; la fecha real es 2026-11-30 y el plazo pasó al martes 2026-12-01.
- **`<dialog>`:** 57 en vez de 56, por el tercer modal de prompt (ver arriba).
- **Palabras:** la U4 baja de 305 a 281 sin recortar contenido aprobado; cumple la meta de 300 (backlog 33).

## No se pudo verificar

- Las 9 descargas en producción (las comprueba el desarrollador después del merge).
- Revisión con lector de pantalla.
- Que la instalación de los ZIP funcione en Gemini con la cuenta de GTD (fuera del sitio).

## Revisión manual del desarrollador

- Abrir los modales de los 7 bloques de la U4 y probar «Copiar» en los 3 prompts.
- Descargar un ZIP y una plantilla desde `pnpm preview` y comprobar que se suben a Gemini sin descomprimir.

## Decisiones tomadas

Todas del desarrollador:

- 2026-11-25 y 2026-11-26: foco, cuenta, término, botones, salida en HTML, entrega, estructura, filtros, reflexión, prompts, descargas y recursos (iteración, hallazgos U4-1 a U4-9).
- 2026-11-30: rutas en la raíz y borrado de `plantillas-alumnos/`; nuevo plazo 01-12; rama aprobada; todos los textos aprobados, sin renombrar `transicion-gems-skills`.

## Pendientes y riesgos

- **Propuesta:** la excepción `SKILL.md` de la expresión `rutaDescarga` de `src/content.config.ts` (P-007) y el comentario de `TarjetaDescarga.astro` sobre subcarpetas quedan sin uso. No se tocaron (sin cambios de esquema en esta épica); se pueden retirar en una corrección aparte.
- Backlog 33: U4 cumple (281); quedan U2 (325, desviación aceptada) y U3 (349).
- Nombres de botones de Gemini: el sitio usa los del PDF; si cambian antes de la clase, es una corrección menor.

## Revisión

- **Resultado frente al objetivo:** cumplido. La U4 sigue la Guía completa, mantiene 823 px en 1440 × 900 y baja de 300 palabras.
- **Qué aprendimos:** el hook de documentos también bloquea archivos `.md` en el scratchpad; los borradores de trabajo van en `.txt`. El conteo F3 se puede estimar antes de aplicar reconstruyendo el texto visible (dio 305 sobre la línea base y 281, igual que la medición final).
- **Qué cambia para lo que sigue:** la épica 07 queda con sus 4 iteraciones; el cierre lo pide el desarrollador aparte.

## Commit sugerido

`Épica 7 - Iteración 07-04: U4 con habilidad propia, gtd-visual y producto final en HTML, 3 prompts de la Guía completa, 9 descargas, 6 recursos y entrega por correo`
