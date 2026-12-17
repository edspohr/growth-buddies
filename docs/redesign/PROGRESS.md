# Rediseño growthbuddies.cl: progreso

Repo de trabajo: ~/dev/growth-buddies (fuera de iCloud). No usar ~/Documents/web-growth-buddies/growth-buddies.

## Estado de etapas
| Etapa | Estado |
|---|---|
| 0 Setup | Completa |
| 1 Hosting Firebase | Completa; falta certificado de www |
| 2 Correcciones | Completa; ver preguntas abiertas |
| 3 Sistema visual | Completa |
| 4 Home y navegación | Completa |
| 5 Páginas de producto | Completa; capturas DocFlow esperan aprobación |
| 6 Formulario | Completa |
| 7 Landing Expense Buddy | Completa |
| 8 Nicho y QA | Completa |

## Decisiones
- 2026-11-01. Git se colgaba porque iCloud evictó 2.344 archivos de .git, incluido el pack principal. Se clonó en ~/dev/growth-buddies. La carpeta original queda intacta porque conserva ramas locales que no están en GitHub.
- 2026-11-01. admin/ se publica: es el panel de leads, protegido por Firebase Auth, noindex y bloqueado en robots.txt.
- 2026-11-01. Las páginas origen de redirects siguen en public/. Firebase las redirige antes de servirlas, y mientras Vercel siga en producción no deben dar 404. Eliminarlas en Etapa 2.
- 2026-11-01. Destinos de redirect sin slash final para cumplir un solo salto. Se agregó /soluciones/catalogo porque cleanUrls lo genera.
- 2026-11-01. dist/output.css deja de versionarse. CSS se compila en public/dist/. npm run watch sigue escribiendo dist/ para desarrollo local.
- 2026-11-01. scripts/generate-sitemap.js no existe, aunque sitemap.xml lo cita. Crearlo antes de la Etapa 5.
- 2026-12-16. La página de Edmundo enlaza a spohr.cl, su sitio de capacitaciones: un párrafo visible («También capacita y acompaña a equipos de empresas y universidades en el uso de la IA: spohr.cl») y spohr.cl en el sameAs de su Person, aquí y en el fundador del home. Pedido de Edmundo («Agrega el enlace a spohr.cl en Growth Buddies»). Razón: que buscadores y asistentes de IA reconozcan a la misma persona en ambos sitios; spohr.cl ya enlaza a esta página. El texto viene de spohr.cl, ya aprobado. El enlace no lleva nofollow.

## Preguntas abiertas
4. Revisar en Etapa 5 las páginas que aún hablan de devolución o garantía, y el enfoque de diagnóstico en /servicios, /colombia, /peru y /ecuador.
1. El PDF del informe no existe. El formulario envía la versión web. La página aún dice PDF en sus títulos.
2. From de correos sigue en edmundo@growthbuddies.cl (dominio verificado en Resend), con Reply-To edmundo@spohr.cl.
3. Desconectar Vercel: www verificado el 2026-11-01.

## Autorizaciones
- 2026-11-01. Edmundo autorizó el deploy live de Etapa 1 pese al control de textos prohibidos, que falla por contenido ya presente en producción. Vale solo para este deploy.

- 2026-11-01. Etapa 2: leads y calculator_leads quedan con create cerrado porque ningún formulario las escribe; Etapa 6 reabre leads.
- 2026-11-01. Se adelantó de Etapa 4 la eliminación de contadores (home y tres países) y de Fundación Katy Summer (logo, caso e imagen), para que el control pase sin excepción. El home queda con 5 casos.
- 2026-11-01. Fuentes con {{calendly}} y {{whatsapp}}: se rellenan desde src/cta.config.json en el build.

- 2026-11-01. Etapa 3: /admin no se migró, es interno y no usa output.css. Instrument Serif se mantiene en citas. Terracota aplicada a cifras de 24px o más con porcentaje o tiempo.

- 2026-11-01. Etapa 4: BrokerIA eliminado por pedido de Edmundo: página con 301 a /soluciones, artículo ia-corretaje con 301 a automatizacion-ia-corredoras-propiedades-chile.
- 2026-11-01. H1 elegido: Herramientas con IA que su equipo realmente usa. Se creó /recursos porque la navegación lo exige.
- 2026-11-01. Logo SPI fuera del home, porque el caso se presenta anónimo. Se quitó aggregateRating del JSON-LD al salir las reseñas del home. Se quitó HowTo.
- 2026-11-01. Enlaces de producto apuntan a /soluciones, /servicios/agentes-ia-chatbots-empresas y /metodologia hasta la Etapa 5.

- 2026-11-01. Etapa 5: Fundación Summer se permite como logo de cliente en el home por pedido de Edmundo; el control exime solo ese alt y esa imagen. Logo de La Charcutería en texto: el archivo del repo es una emulación provisoria. ETFA Ruido y Consultora Focus con sus archivos reales.
- 2026-11-01. El contenido antiguo de rendición no se traspasó porque prometía ERP, WhatsApp y otras funciones prohibidas.
- 2026-11-01. /expense-buddy invita a probar el demo en hero, sección propia y cierre, por pedido de Edmundo, con utm_content distinto.

- 2026-11-01. Etapa 6: el formulario usa la función submitLead en /api/lead, no escribe directo en Firestore: las reglas no pueden limitar por IP. leads sigue cerrada al público. Límite 5 envíos por hora por IP. Destinatarios de alerta en LEAD_ALERT_TO, por defecto edmundo@spohr.cl.

- 2026-11-01. Etapa 7: en repo spi-smart-expense, COP y TRM pasaron a BASE_CURRENCY y FX_RATE_LABEL; el tenant SPI conserva COP y TRM. Se cambió también "RUT validado", la promesa de compartir foto y "miles de empresas".

- 2026-11-01. Etapa 8: se quitó la promesa de devolución del diagnóstico en todo el sitio, incluido JSON-LD. Sesión de devolución (reunión de entrega) se mantiene. Quedó el texto de garantía de adopción para decisión de Edmundo.

- 2026-11-01. El CSS lleva ?v=<hash> en el build: se cachea un día y, sin versión, un visitante recurrente recibía HTML nuevo con estilos viejos. Logos: se suma SPI, Potenciarte con nombre, La Charcutería con su logo provisorio; salen Ingeglobal y Dra. Corral.

- 2026-11-01. Bloques 1 y 2: llms.txt reescrito; Diagnóstico pasa a Proyecto a medida en todo el sitio; CTA antiguos van al formulario; se quitan reserva, cupos y afirmaciones de unicidad Prosci. Formulario en dos pasos, sin captura parcial.

- 2026-11-01. Bloque 3: tres artículos publicados sin cuerpo (CONTENT PLACEHOLDER) quedan escritos. FAQ con JSON-LD en 11 artículos, recuadro de producto en los artículos, SoftwareApplication en tres productos, índice del blog con todos los artículos, guías enlazadas desde el footer, títulos hasta 62 caracteres y descripciones hasta 160.

- 2026-11-01. Search Console: 8 ene a 30 oct 2026, 232 clics, 7.930 impresiones, posición 8,7. Redirects corregidos hacia DocFlow Buddy y Proyecto a medida. Título de Expense Buddy orientado a sistema de rendición de gastos.

- 2026-11-01. Bloque 4: guía de compra de sistemas de rendición, planilla Excel sin registro y refuerzo de agentes. En Search Console se envió el sitemap, se quitó el de www y se pidió indexar 11 páginas. Vercel desconectado del repositorio.

- 2026-11-01. GA4: conservación de eventos a 14 meses, flujo apuntando al apex, multidominio con expense-buddy-demo.web.app, dimensiones Producto, Tipo de CTA y Rol del demo; contact y calendly_click como eventos clave.

## Registro de deploys
| Fecha | Destino | Referencia |
|---|---|---|
| 2026-11-01 | Canal stage-1 (expira 2026-12-01) | https://growth-buddies--stage-1-wpiwpcyy.web.app |
| 2026-11-01 14:16 | Live growth-buddies.web.app | ded03de desde la rama. Release anterior: 2026-04-02 15:05. Rollback: Firebase Console, Hosting, historial de versiones, o redeploy del commit anterior |
| 2026-11-01 | Live vía GitHub Actions + functions y rules | bddb96b, run 41337759100 |
| 2026-11-01 | Live vía GitHub Actions + functions | Etapa 4 |
| 2026-11-01 | Live vía GitHub Actions + functions | Etapa 5, d28fc76 |
| 2026-11-01 | Live vía GitHub Actions + functions | Etapa 6, 6225abb |
| 2026-11-01 | Live expense-buddy-demo, solo hosting | Etapa 7; release anterior 2026-10-26 |
| 2026-11-01 | Live vía GitHub Actions | Etapa 8, a907d51 |
| 2026-11-01 | Live vía GitHub Actions | Hero y responsive, 6e1cd88 |
| 2026-11-01 | Live + notifyNewLead + demo | Promesa de 24 horas sin "hábiles" |
| 2026-11-01 | Live vía GitHub Actions | CSS versionado y logos de clientes |
| 2026-11-01 | Live vía GitHub Actions | +500 personas y llms.txt sin garantía |
| 2026-11-01 | Live vía GitHub Actions | Bloque 3 SEO |
| 2026-11-01 | Live vía GitHub Actions | Ajustes por Search Console |
| 2026-11-01 | Live vía GitHub Actions, PR 6 | Bloque 4 |
| 2026-11-01 | Live + functions | Sin garantía de adopción ni USD 500 |
| 2026-11-01 | Live + rules + functions | Quiz y PDF retirados; propuesta en 24 horas como conversión principal |
| 2026-11-01 | Live + functions | Proyecto a medida pasa a Diagnóstico de automatización en /diagnostico |
| 2026-11-01 | Live + functions | Diagnóstico descontable de la implementación; 24 horas; sin devolución; README al día |
| 2026-11-01 | Live + functions | Descuento incluye capacitación; informe web; sin newsletter; alertas con mejor contraste |
| 2026-11-02 | Live | Reseñas: sin 5,0, botón a Google; ficha en vivo programada y apagada |
| 2026-11-02 | Live | Revisión editorial: perfiles corregidos, 20 páginas retiradas con 301, países, metodología, nosotros y FAQ reescritos |
| 2026-11-04 | Live | Google Ads cuenta solo formularios; el clic en WhatsApp queda como evento contact en GA4 |
| 2026-12-16 | Live vía GitHub Actions, PR 10 | Enlace a spohr.cl en la página de Edmundo y en su sameAs; aprobado por Edmundo («Sí, únelo y publica») |

## Punto de partida para evaluar (registrado el 2026-11-04)

Evaluar contra estas cifras a inicios de enero de 2027. El sitio quedó congelado el 2026-11-04.

**Search Console, del 2026-08-02 al 2026-11-01 (3 meses):**
- Clics: 130. Impresiones: 5.440. CTR medio: 2,4%. Posición media: 9,4.
- Consultas principales: "growth buddies" (31 clics), "edmundo spohr" (7), "spi americas" (2), "rendicion de gastos" (2, posición 18,8).
- Unos 35 de los 130 clics llegaron a páginas que hoy redirigen con 301. Las que más aportaban: /servicios/ia-corporativa (11), /soluciones/rendicion-gastos-ia (12, ya redirigida antes), el blog del chatbot (4) y el de legal tech (4).
- Sitemap reenviado el 2026-11-04 con 28 URL.

**GA4 (propiedad SitioWeb), últimos 90 días al 2026-11-04:**
- Usuarios activos: 407. Usuarios nuevos: 414. Eventos: 2.200. Eventos clave: 1.
- Ojo: la última semana está inflada por tráfico interno desde Valparaíso (Edmundo y pruebas automáticas). Desde el 2026-11-04 las pruebas automáticas bloquean la analítica.

**Medición desde el 2026-11-04:** Google Ads cuenta solo los formularios enviados. El clic en WhatsApp queda como evento `contact` en GA4.
