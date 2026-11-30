# Planificador Inclusivo — Resumen Anclado

## Propósito
App web (sin backend/build) para planificación inclusiva en educación superior. Genera recomendaciones de apoyo pedagógico según condiciones de estudiantes, usando matriz CIF-OMS.

## Stack
- HTML + CSS (`styles.css`, ~4900 líneas) + JS vanilla (`supports.js`, `data.js`, `report.js`, `pdf.js`)
- Sin framework. Sin bundler. Dependencias runtime por CDN: pdfmake (PDF) y Chart.js (radar).

## Convenciones
- Al cambiar un `.css` o `.js`, actualizar el `?v=` de todos los archivos locales en `index.html`
- Usar `window.UiePlannerNotice.showNotice` / `askConfirm` en lugar de `alert` / `confirm`
- Escapar con `escapeSupportHtml` todo texto escrito por el usuario antes de insertarlo como HTML
- No subir datos reales de estudiantes al repositorio (fichas, nombres, RUT)
- Código legacy: `var` en lugar de `const/let`, funciones nombradas vs arrow
- Mantener ese estilo en el archivo donde se trabaje
- No agregar comentarios a menos que se solicite
- Las recomendaciones vienen de `recommendationsData` o `accommodationsData`

## Decisiones técnicas clave

### 0. Flujo de adecuaciones por barrera (adecuaciones.js, vigente)
- `adecuaciones.js` (`window.UiePlannerAdecuaciones`) maneja toda la sección «Adecuaciones curriculares» dentro de `#adecuaciones-app`
- Paso 1: 9 preguntas que el asesor responde con el docente, una vez por sección (valen para todos los estudiantes). Filtran por modalidad (teórica, práctica, práctica profesional, online), marcan «Revisar con el docente» si un apoyo cambia un formato que se evalúa, y «Requiere coordinar» si falta un apoyo humano
- Paso 2: estudiantes (máx. 8). La matriz CIF se digita igual que la ficha de psicopedagogía (PAEDIS), escala 4 a 1. Nivel de barrera = 4 − valor (0 sin barrera, 1 leve, 2 moderada, 3 significativa). Condición opcional, varias permitidas; solo sugiere el origen de la barrera
- Actividades derivadas (no están en la matriz): trabajo en grupo, aula virtual, salidas a terreno. Se activan con las preguntas y toman el nivel más alto de sus actividades relacionadas
- Paso 3: apoyos de `catalogo.js` agrupados por actividad con barrera. Ninguno viene marcado: el asesor marca los acordados con el docente
- Dos PDF: «Plan para el docente» (sin condición, matriz ni origen) y «Ficha de coordinación» (uso interno, datos sensibles)
- `catalogo.js` se genera con `node docs/catalogo/generar-catalogo-js.js` desde `docs/catalogo/catalogo-por-barrera-borrador.json`. No editarlo a mano
- Diseño pensado primero para PC: desde 1180 px, Adecuaciones usa dos columnas (preguntas y estudiantes a la izquierda; apoyos y documentos fijos a la derecha) y DUA muestra el panel «Cobertura DUA 3.0» al costado. Bajo ese ancho todo se apila. No eliminar la versión estrecha: WCAG 1.4.10 exige que funcione a 320 px (zoom al 400 %)
- `#apoyos` y `#planificar` usan `overflow: clip` para que las columnas fijas (`position: sticky`) funcionen; no volver a `overflow: hidden`
- Conexión con DUA: `duaCatalogLinks` (data.js) relaciona acciones DUA con apoyos del catálogo. Si la acción está marcada, el apoyo aparece como «Ya está en la base DUA». Los apoyos acordados para 2+ estudiantes se muestran en «Para todo el curso», van una sola vez en el plan para el docente y aparecen en el panel de DUA. Si se regenera el catálogo y cambian los códigos `apNNN`, revisar esa tabla
- Eventos entre módulos: `uie-dua-change`, `uie-adecuaciones-change`, `uie-theme-change`

### 0a. Recorrido y modos (navigation.js)
- Inicio es solo una puerta de entrada con tres caminos: «Planificar mi clase» (docente), «Reunión de acompañamiento» (asesor y docente) y «Consultar un tema». Diagrama en `docs/diagramas/flujo-planificador.svg`
- El modo se guarda en `body[data-mode]` y en sessionStorage (`uie-modo`). En modo `reunion` aparece la barra `#meeting-bar` (1 Diseño de la clase → 2 Casos particulares → 3 Documentos) en las vistas DUA y Adecuaciones, y se oculta la nota para docentes solos (`#solo-note`)
- Menú: «Diseño de la clase» (DUA) y «Casos particulares» (adecuaciones). Dentro de la sección se mantienen los términos «Base DUA» y «Adecuaciones curriculares de acceso»
- Evitar texto que repita lo que la herramienta ya aplica. Antes de agregar una sección nueva, revisar si ya existe en Apoyos adicionales
- Las preguntas y cada estudiante (datos y matriz) tienen un botón «Listo» que se activa al completarlos y los deja como un resumen con «Editar». No se cierran solos: varias preguntas admiten más de una respuesta
- No volver a numerar los bloques internos de Adecuaciones: la única numeración visible es la de la barra de reunión

### 0c. Apoyos adicionales
- Alcance: barreras de aprendizaje asociadas a condiciones de salud o discapacidad. No incluir prevención del suicidio ni protocolos de salud mental general; se derivan a los canales de la sede
- Menú sin números, en este orden: Accesibilidad digital, Lectura fácil, Desregulación y crisis de salud en clase, Práctica profesional y empleo, Estudiantes cuidadores, Vocabulario y glosario, Referencias
- Cada tema cita su fuente en una nota breve (WCAG 2.2 y W3C WAI, UNE 153101 e Inclusion Europe, Orientaciones DEC Mineduc 2022, Epilepsy Foundation, leyes 21.015, 21.690 y 21.790). Si se cambia una cifra legal, verificarla en BCN Ley Chile
- Las fuentes de `docs/catalogo/apoyos-nuevos.json` (campo `fuentes`) están en `referencesData` con la fuente «Catálogo de apoyos». Si se agrega una fuente al catálogo, agregarla también ahí
- La Gem de lectura fácil es externa: mantener el aviso de no pegar datos de estudiantes
- La metodología reutilizable para adaptar evaluaciones de educación superior mediante Lectura Fácil está en `skills/lectura-facil-evaluaciones/SKILL.md`; aplicar sus criterios de equivalencia académica, no infantilización, economía comunicativa y fidelidad visual

### 0b. DUA (dua.js)
- Acciones redactadas como lo que se planifica hacer (infinitivo), con `when` por etapa (antes, durante o después de la clase)
- Cada acción tiene su principio DUA 3.0 en `principles` (compromiso, representación, acción y expresión, o «base» para conocer y revisar). DUA funciona como un menú (CAST 3.0 habla de «consideraciones», no de casillas): el panel muestra cuántas acciones se eligieron por principio, sin totales ni metas, y si un principio queda vacío plantea una pregunta en vez de un déficit. No volver a mostrar «X de Y» ni niveles tipo «base parcial»
- Cada etapa muestra cuántas acciones tiene marcadas, un punto rojo si aún no se ha abierto y un botón «Continuar con…» al final. El panel de cobertura lista las etapas sin revisar
- Los índices de `checklist` son la clave guardada en el navegador (`etapa-índice`, clave `dua-checklist-state-v2`): agregar acciones solo al final de cada etapa. Si se reordenan, cambiar la versión de la clave y actualizar `duaCatalogLinks`
- Escrito para docentes sin formación pedagógica: los principios se muestran como Motivación, Comprensión y Expresión (el término de CAST va solo como dato secundario en `duaPrinciples[].term`). Evitar jerga en las acciones («metacognitivo», «capital cultural», «elección auténtica»). Arriba de la sección hay una definición de DUA en una frase y un «Cómo funciona» de una línea
- Menú revisado contra las 36 consideraciones DUA 3.0 (noviembre de 2026): 27 acciones, 10 de compromiso, 6 de representación, 6 de acción y expresión y 5 de conocer y revisar
- El flujo antiguo por condición en `supports.js` (tarjetas, reglas, modal de plan) quedó sin uso en la página; se conserva solo lo que usan otras partes (checklist DUA, buenas prácticas)


### 1. Recomendaciones viven en data.js
- `recommendationsData` tiene catálogo de apoyos clasificados por condición y dimensión
- `matrixRecommendationRules` asigna reglas específicas según puntajes CIF
- `accommodationsData` es el respaldo/legado

### 2. Chart CIF (renderCIFBarChart)
- Muestra actividades CIF vs estudiantes en tabla compacta (filas=actividades, columnas=estudiantes)
- Sin matriz: usa perfiles de barrera de referencia (`barrierProfiles`) con opacidad reducida
- Leyenda única al pie en lugar de etiquetas repetidas
- Botón toggle para ocultar/mostrar
- También se renderiza en PDF descargable vía `renderCIFChartPdfSection` (tabla nativa pdfmake con barras vectoriales)
- Se incluye en vista de impresión `updatePrintableRecommendations`

### 2b. Panel «Mapa de barreras CIF» (web)
- `renderCIFChartPanel` + `activateCIFChartPanel`: un solo panel con vistas «Comparar» (radar, máx. 3 estudiantes) y «Detalle» (barras). Por defecto: radar si hay 2+ estudiantes con matriz, barras si hay 1
- La casilla «Incluir en el gráfico» de cada ficha elige qué estudiantes entran; si ninguna está marcada, entran todos los que tienen matriz

### 2c. Contexto para decidir apoyos (por estudiante)
- Campos opcionales en la tarjeta: «¿Qué evalúa la asignatura?», formatos que son parte de lo evaluado (oral, escrito, tiempo, práctico) y «Lo que el estudiante dice que le funciona». Van al PDF
- `FORMAT_PATTERNS` + `formatConflictNote`: si un apoyo cambia un formato marcado, el PDF agrega «Revisar». Basado en la distinción estándar de competencia vs. método de evaluación (EHRC 2024)
- Tiempo adicional: referencia de 25 %, solo si la evaluación exige rapidez en la habilidad afectada (Harrison, Pollock y Holmes, 2022)

### 3. Recomendaciones sin matriz
- `renderProfileGroup` usa `getReferenceScores` para asignar scores basados en perfiles de barrera
- Esto permite mostrar badges de prioridad incluso sin datos de matriz
- Scores de referencia se calculan con `barrierProfiles[condición]` × dimensiones CIF

### 4. Prioridades (niveles de barrera)
- Colores: escala secuencial de un solo tono (gris → rojo claro → rojo → rojo oscuro), legible para daltonismo y en blanco y negro. Variables `--lvl-0` a `--lvl-3` en CSS y `UiePlannerPdf.LEVELS` en PDF. Siempre acompañar el color con número o texto
- Severidad 0 → score 4 → Sin ajuste
- Severidad 1 → score 3 → Observación
- Severidad 2 → score 2 → Recomendado
- Severidad ≥3 → score 1 → Prioritario

### 5. Archivos principales
- `data.js`: Datos de condiciones, matriz CIF, reglas, recomendaciones y referencias
- `supports.js`: Lógica de UI, renderizado, cálculos de prioridad
- `report.js`: Resumen imprimible y PDF del diálogo de reporte
- Vista previa de PDF: si el navegador no puede mostrar PDF dentro de la página (marcos aislados, algunos móviles), `pdf.js` dibuja las páginas con pdf.js de Mozilla (jsDelivr, versión fija 6.2.108)
- `pdf.js`: Estilo común de los PDF (`window.UiePlannerPdf`), carga de pdfmake y vista previa antes de descargar. Todo PDF nuevo debe pasar por `UiePlannerPdf.preview(docDef, archivo, { title })`
- `privacy.js`: Nota emergente de protección de datos (Ley 21.719)
- `notice.js`: Avisos y confirmaciones en diálogo accesible
- `index.html`: Punto de entrada

### 6. Privacidad
- Sin analítica ni contadores externos
- Los datos de estudiantes no se guardan en el navegador ni se envían a servidores

### 7. Fuentes
- Índice y enlaces oficiales en `docs/fuentes/README.md`
- Respaldo de todos los PDF y su versión en Markdown (OneDrive Duoc UC): https://duoccl0-my.sharepoint.com/:f:/g/personal/jperezas_duoc_cl/IgAr9EYQbJg_S72MOb0hDQFNAZ57BycOLUHV272CYYwA68M?e=TjNrmv
- Para extraer texto de una fuente, usar primero ese respaldo en Markdown

### 8. Respaldo
- Los respaldos se guardan fuera de este repositorio, con fecha
- No eliminar respaldos antiguos
