# Refinamiento SEO local, 21 de noviembre de 2026

Resultado listo para revisión, sin publicar. Firebase Hosting y el enfoque de productos son la referencia actual; las menciones históricas a Vercel y diagnóstico como entrada principal en PROGRESS no sustituyen README, configuración y código vigentes. No se encontró AGENTS.md aplicable. Se preservó `docs/perfil-google/`, ajeno a esta tarea.

## Cambios

- Blog: se eliminó el segundo listado y footer posterior al cierre de HTML. Quedan un documento, un main, cuatro tarjetas y un footer. Se conservan menú, scripts y enlaces; se corrigió una clase de espaciado inválida y el tratamiento formal del mensaje vacío.
- Recursos: descripción alineada con planilla, blog y FAQ.
- SPI Americas: enlace con nombre correcto del destino y enlace contextual al producto. DocFlow y su página jurídica enlazan al caso, distinguiendo la implementación histórica a medida del alcance que se cotiza hoy.
- Página jurídica: sección LegalTech centrada en requisitos, documentos y casos, con límites y revisión humana. Se conservan CTA, formulario y términos comerciales.
- Expense Buddy, guía y planilla, funciones, medición, URLs, sitemap, robots, canonicals y redirects sin cambios.

## Archivos de contenido modificados

- `index.html`
- `agent-buddy/index.html`
- `docflow-buddy/estudios-juridicos/index.html`
- `diagnostico/index.html`
- `recursos/index.html`
- `blog/index.html`
- `casos/spi-americas/index.html`
- `docflow-buddy/index.html`

## Metadatos antes y después

Título y descripción finales se sincronizaron con Open Graph y Twitter en las seis páginas. En home, la descripción social anterior añadía «Implementación, entrenamiento y adopción en Chile.»; el título social ya incluía la marca. En blog, Twitter decía «Blog — IA y Automatización | Growth Buddies» y «Artículos sobre IA, automatización legal y gestión del cambio para líderes en LATAM.». El resto coincidía con los valores principales anteriores.

### `index.html`

Identificar la marca y alinear texto social con la oferta operativa.

| Campo | Antes | Después |
|---|---|---|
| Título | Herramientas con IA para la operación de su empresa | Growth Buddies \| Herramientas con IA para empresas |
| Descripción | Expense Buddy, DocFlow Buddy y Agent Buddy: herramientas con IA para gastos, documentos y atención de clientes. | Herramientas con IA para empresas en Chile: gastos, documentos y atención de clientes con Expense Buddy, DocFlow Buddy y Agent Buddy. Implementación y adopción. |

### `agent-buddy/index.html`

Explicitar intención comercial y contexto chileno; conservar la guía informativa separada.

| Campo | Antes | Después |
|---|---|---|
| Título | Agent Buddy: asistentes y agentes de IA \| Growth Buddies | Agent Buddy: asistentes de IA para empresas \| Growth Buddies |
| Descripción | Agent Buddy: asistentes de IA para su sitio web y agentes a medida conectados a sus procesos. En vivo en menos de un mes, desde 20 UF + IVA. | Asistentes de IA para empresas en Chile: Agent Buddy Web para su sitio y agentes a medida conectados a sus procesos, con derivación a personas. |

### `docflow-buddy/estudios-juridicos/index.html`

Precisar requisitos, revisión humana y contexto chileno; conservar título documental.

| Campo | Antes | Después |
|---|---|---|
| Título | Gestión documental para estudios jurídicos \| DocFlow Buddy | Gestión documental para estudios jurídicos \| DocFlow Buddy |
| Descripción | Gestión documental para estudios jurídicos: reciba documentos, revise con IA y siga cada caso, con portal para sus clientes. Desde 60 UF. | Gestión documental para estudios jurídicos en Chile: requisitos por caso, revisión asistida por IA y portal de clientes. Su equipo mantiene la decisión final. |

### `diagnostico/index.html`

Resumir el propósito; precio, plazo y descuento siguen visibles en el cuerpo.

| Campo | Antes | Después |
|---|---|---|
| Título | Diagnóstico de automatización con IA \| Growth Buddies | Diagnóstico de automatización con IA \| Growth Buddies |
| Descripción | ¿No tiene claro por dónde empezar? Diagnóstico de automatización a valor fijo: CLP 490.000 + IVA en 10 a 15 días, con maqueta funcionando y 100% descontable de la implementación o capacitación contratada dentro de 90 días. | Identifique qué automatizar en su empresa con un diagnóstico de IA: oportunidades priorizadas y una maqueta funcionando para decidir cómo empezar. |

### `recursos/index.html`

Describir los tres recursos disponibles; retirar informe y guías retiradas.

| Campo | Antes | Después |
|---|---|---|
| Título | Recursos sobre automatización con IA \| Growth Buddies | Recursos sobre automatización con IA \| Growth Buddies |
| Descripción | Blog, guías, informe y planilla sobre automatización con IA para empresas. | Planilla de rendición de gastos, blog y preguntas frecuentes sobre herramientas con IA y automatización para empresas. |

### `blog/index.html`

Eliminar marca duplicada y describir los cuatro artículos actuales.

| Campo | Antes | Después |
|---|---|---|
| Título | Blog \| Growth Buddies \| Growth Buddies | Blog de IA y automatización para empresas \| Growth Buddies |
| Descripción | Artículos sobre inteligencia artificial, automatización legal y gestión del cambio para líderes en Latinoamérica. | Guías sobre agentes de IA, costos de automatización y rendición de gastos para empresas en Chile. |

## Verificación

- `npm run build`: correcto. Advertencia preexistente de Browserslist desactualizado; no se actualizaron dependencias.
- `npm run check -- http://127.0.0.1:8080`: 28/28 URLs del sitemap con 200; 37/37 redirects con 301 y destino 200; 28/28 canonicals propios; sin enlaces internos rotos en 31 HTML ni textos prohibidos en 32 archivos.
- El servidor temporal local resuelve clean URLs y simula los redirects desde firebase.json. Valida la configuración sin modificarla, no el comportamiento real de Firebase, certificados ni normalización www/HTTPS. No se usó producción para validar cambios sin publicar.
- `node scripts/checks/mobile.mjs http://127.0.0.1:8080 360`: 29 páginas sin desplazamiento horizontal.
- `node scripts/checks/contrast.mjs` en las ocho páginas afectadas: cero problemas AA.
- Playwright local a 1280 y 360 px: estructura, H1, canonicals, JSON-LD válido, cuatro tarjetas únicas del blog, menú móvil y capturas de blog y página jurídica. Analítica bloqueada. Sin envío de formularios ni correos.
- `git diff --check`: correcto. Se mantiene el conjunto de 28 URLs indexables; no fue necesario regenerar sitemap.

## Límites y próximos pasos

No se verificó indexación en Search Console ni se solicitó rastreo. Los datos históricos del prompt no demuestran recuperación, causalidad, canibalización ni indexación de productos. El rediseño del 1–2 de noviembre y los cambios de medición del 4 de noviembre deben separarse al evaluar resultados. No se redirige `/adopcion` para ocultar una exclusión histórica.

Checklist manual después de publicar:

- Inspeccionar `/expense-buddy`, `/docflow-buddy/estudios-juridicos`, `/agent-buddy` y `/recursos`.
- Confirmar estado de indexación, último rastreo y canonical seleccionado por Google.
- Solicitar indexación cuando corresponda tras publicar.
- Validar el problema histórico de redirect de `/servicios/` si sigue listado.
- Monitorear familias de URLs antiguas y nuevas juntas, separando búsquedas de marca de búsquedas comerciales sin marca, con atención a Chile.
- Obtener series temporales por página y consulta antes de atribuir cambios a este trabajo. Evaluar un artículo educativo LegalTech separado solo si demanda e intención informativa en Search Console lo justifican; no se creó otra URL.
