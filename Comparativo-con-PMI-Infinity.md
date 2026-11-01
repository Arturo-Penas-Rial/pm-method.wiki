# Comparativo: pm-method, PMI Infinity y la gestión tradicional

[[/images/resumen-07-comparativo.png|alt=Comparativo entre pm-method, PMI Infinity y la gestión tradicional]]

Consulta de las fuentes de terceros: **2026-10-29**. Comparativo propio, sin relación ni aval de PMI; PMI Infinity™,
PRINCE2® y PMBOK® son marcas de sus titulares y se nombran solo como texto.

**Son categorías distintas.** PMI Infinity es un asistente y coach de IA que responde con el contenido de PMI (web y
app móvil, para miembros de PMI). pm-method es un sistema que gestiona un proyecto concreto dentro de un agente de IA:
lleva el estado, los registros, las puertas y los controles en una carpeta propia. La gestión tradicional es la
práctica establecida: plantillas, planillas, herramientas de cronograma y una PMO. **Infinity responde con el contenido
de PMI; pm-method gestiona el proyecto con su método, sus datos y sus puertas.** No se excluyen: se pueden combinar.

## Tabla completa

Leyenda: [n] = fuente de la sección «Fuentes» de esta página (primaria o secundaria, según se indica allí); R = este repositorio; **[verificar]** = dato
no confirmado en una fuente primaria.

| Criterio | pm-method | PMI Infinity | Gestión tradicional |
|---|---|---|---|
| Qué es | sistema de gestión de un proyecto dentro de un agente de IA: Claude Code, también Cowork y Hermes (R) | "your AI that speaks project management": asistente y coach de IA "grounded in global standards from PMI" [1] | práctica con plantillas, planillas, herramientas de cronograma, trackers y una PMO |
| Método y ciclo de vida | PRINCE2 7 manda (etapas, tolerancias, gestión por excepción); PMBOK 8 solo aporta técnicas (R) | estándares de PMI [1]; contenido de PRINCE2 no documentado **[verificar]** | el que defina la organización; depende de la PMO |
| Puertas y autoridad | las decide una persona con nombre y rol; solo `pm-director` las registra y un hook lo impone; la autoridad delegada se controla con un script (R) | no descritas en las fuentes públicas consultadas; la beta para organizaciones habla de agentes que actúan "under your governance" [2] **[verificar]** | actas y firmas de la junta; control manual |
| Fuente de verdad y trazabilidad | `estado.json` y registros CSV que solo cambian scripts que validan; bitácora encadenada; trazabilidad requisito → historia → paquete con BMAD (R) | historial de chats, carpetas ("Folders") y proyectos ("Projects") en la app [9][10]; qué guarda "Projects" **[verificar]** | archivos y herramientas; la trazabilidad depende de la disciplina |
| Generación de artefactos | plantillas propias e informes desde un solo cálculo; exportación a Word, Excel, PowerPoint y MSPDI (R) | agentes para actas de constitución, RACI y planes de interesados y de riesgos; plantillas; creación y descarga de documentos [1][9][10] | manual, sobre plantillas |
| Datos propios del proyecto | trabaja sobre la carpeta del proyecto y BMAD; lee y escribe los registros (R) | carga de documentos para analizar [1][9]; la guía de uso pide no compartir datos confidenciales, sensibles o no públicos [7] | sin restricciones de IA |
| Controles continuos | sanidad con 104 códigos en 15 familias y radar en cada sesión; bloqueos antes de cada puerta (R, [Capacidades](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Capacidades)) | no descritos en las fuentes públicas consultadas | revisiones periódicas de la PMO |
| Integraciones | MCP genérico (Jira, Slack, Teams, etc.) documentado, sin prueba en vivo con servicios reales; envíos SMTP y por webhooks probados contra servidores locales (R, [Límites](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Evidencia-y-limites)) | para organizaciones, las integraciones empresariales figuran como función futura de la beta [2]; una nota de un capítulo de PMI menciona Jira, Trello y MS Project [12] **[verificar]**; API pública no confirmada **[verificar]** | nativas entre las herramientas del mercado |
| Base de conocimiento | destilación propia de PRINCE2, PMBOK y plantillas; no es contenido oficial (R) | contenido oficial de PMI, con citas ("Infinity provides clear references and source visibility") [1]; al lanzarse, "more than 14,000 pieces" de contenido de PMI [8] | manuales, formación y experiencia |
| Privacidad y dónde viven los datos | archivos en la máquina o el repositorio del usuario; lo que el modelo lee va al proveedor del modelo según su política y el plan contratado (R) **[verificar la política de cada plan]** | modelos de OpenAI, Google y Cohere; "PMI does not train or fine-tune the models" y los proveedores no usan los datos para mejorar sus modelos [5]; las entradas se almacenan [7]; residencia y retención no publicadas **[verificar]** | donde la organización decida |
| Costo | plugin libre (MIT); requiere un plan pago de Claude (Pro: USD 20 por mes, o 17 por mes con pago anual; "Claude Code is included in all paid plans") o la API [16][17]; costo semanal en un proyecto real sin medir (R) | incluido en la membresía Professional de PMI, no en la cuenta gratuita; prueba de 30 días sin tarjeta [3][4]; el monto de la membresía no aparece en pmi.org (USD 154 + 10 de inscripción el primer año según un tercero [15]) **[verificar]**; para organizaciones, beta con lista de espera y sin precio publicado [2] | licencias de herramientas y horas de personas |
| Instalación y adopción | técnica: GitHub, terminal, WSL2 o Docker en Windows; Python (R) | ninguna: web y app móvil "PMI Official" [1][10][11] | conocida; requiere formación en el método |
| Idioma | español e inglés: responde en el idioma del usuario y escribe los artefactos en el del proyecto; idioma en vivo 5/5 (R, [Evidencia](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Evidencia-y-limites)) | no declarado en las fuentes leídas; la app figura solo en inglés en el App Store [10]; si responde en español **[verificar]** | el de la organización |
| Madurez y evidencia | pruebas de laboratorio amplias ([Evidencia](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Evidencia-y-limites)); **sin piloto en un proyecto real**: el plan existe ([PILOTO](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PILOTO.md)) y no hay resultados (R) | en el mercado desde el 22 de enero de 2024 [8]; la app supera las 50.000 descargas en Google Play [11]; sin métricas de resultados publicadas **[verificar]** | décadas de uso y aceptación institucional |
| Soporte | un solo autor, código abierto, sin soporte comercial (R) | institución PMI | proveedores de herramientas y PMO |
| Exactitud | cálculos y validaciones con scripts deterministas; el texto del modelo requiere revisión humana (R) | "Output may not always be accurate" [6]; la guía deja la verificación a cargo de quien usa [7]; críticas de terceros sobre versiones de 2024 y 2025 [13][14] | depende de la persona |

## Dónde PMI Infinity o la gestión tradicional son mejores

- **PMI Infinity:** contenido oficial de PMI con citas; nada que instalar; web y móvil; apto para cualquier miembro sin
  perfil técnico; respaldo institucional y un programa de seguridad propio [2][5]; costo ya cubierto para quien es
  miembro; muy bueno para aprender, consultar el estándar y redactar un primer borrador.
- **Gestión tradicional:** madurez y aceptación institucional (auditores, juntas, contratos); cronogramas con
  calendarios, nivelación, relaciones SS/FF/SF y carteras; ningún proveedor de IA en el medio; datos sin restricción;
  sin riesgo de contenido generado inventado.

## Cuándo conviene cada uno

| Situación | Conviene |
|---|---|
| Aprender o consultar el estándar de PMI y redactar un primer borrador de acta o RACI, también desde el móvil | PMI Infinity |
| PMO madura, cronogramas con calendarios y nivelación, carteras o auditorías que exigen herramientas establecidas | gestión tradicional (pm-method exporta a ella en MSPDI) |
| Proyecto con junta y tolerancias PRINCE2 que necesita trazabilidad requisito → entrega, decisiones auditables y controles que corran solos | pm-method, tras un piloto en paralelo |
| Equipo de producto que ya especifica con BMAD | pm-method |
| Datos confidenciales que no pueden salir de la organización | gestión tradicional; pm-method solo con un plan o proveedor de IA aprobado por la organización; PMI Infinity desaconseja cargarlos [7] |
| Personas sin perfil técnico y sin apoyo para instalar | PMI Infinity o gestión tradicional; pm-method necesita a alguien que lo instale |

Se combinan: PMI Infinity para consultar el estándar, pm-method para llevar el proyecto y la herramienta corporativa
para el cronograma detallado.

**Lo que pm-method no hace o no probó:** no es contenido oficial de PMI ni de PeopleCert ni está avalado por ellos; no
reemplaza a MS Project o Primavera en calendarios, nivelación o carteras; no tiene app móvil ni web propia (salvo el
portal opcional de pm-kb, para consultar y compartir en modo lectura); no tiene un piloto en un proyecto real, así que el ahorro de tiempo y la usabilidad con
líderes no técnicos están sin medir; depende de un proveedor de modelos (política de datos, precio y límites de uso);
exige instalación técnica, y Windows nativo, Cowork y arm64 tienen partes sin verificar; tiene un solo autor y no tiene
soporte comercial; el texto del modelo puede equivocarse y los borradores requieren revisión humana, como en cualquier
asistente.

## Mensajes clave

1. **"Infinity responde; pm-method gestiona."** PMI Infinity es un asistente de consulta y redacción sobre el
   contenido de PMI; pm-method lleva el proyecto: estado, registros, puertas y controles en archivos propios.
2. **"La persona decide y queda escrito."** En pm-method las puertas las decide una persona con autoridad, un hook
   impide que las registre otro agente y cada escritura queda en una bitácora verificable.
3. **"Complementa, no reemplaza."** Convive con la PMO y sus herramientas (exporta a Word, Excel, PowerPoint y MS
   Project) y con PMI Infinity como fuente de consulta del estándar.
4. **"Probado en laboratorio, listo para piloto."** Pruebas reproducibles y recorridos E2E ([Evidencia](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Evidencia-y-limites)); el ahorro de tiempo
   se mide en un piloto en paralelo de 4 semanas ([PILOTO](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PILOTO.md)) antes de prometerlo.
5. **"Abierto y portable, con un costo de entrada técnico."** Licencia MIT y datos en Markdown, CSV y JSON; requiere
   Claude Code (u Hermes) con una cuenta paga y alguien que lo instale.

Sin cifras de ahorro: no hay en las fuentes consultadas un dato confiable del tiempo administrativo de un gestor, y el
de pm-method sale del piloto.

## Fuentes (consultadas el 2026-10-29)

| # | Fuente | Tipo | Fecha del contenido |
|---|---|---|---|
| 1 | https://www.pmi.org/infinity | primaria | sin fecha |
| 2 | https://www.pmi.org/business-solutions/commercial-partners/pmi-infinity-for-organizations | primaria | beta 2026 |
| 3 | https://www.pmi.org/membership | primaria | sin fecha (sin precios) |
| 4 | https://www.pmi.org/Free-Trial | primaria | sin fecha |
| 5 | https://www.pmi.org/trust-center | primaria | sin fecha |
| 6 | https://www.pmi.org/infinity-terms-of-use | primaria | sin fecha |
| 7 | https://www.pmi.org/-/media/pmi/documents/public/pdf/membership/user_guidelines_and_disclaimer_pmi_infinity_1.pdf | primaria (guía de uso) | sin fecha |
| 8 | https://www.pmi.org/about/press-media/2024/pmi-introduces-pmi-infinity-the-all-new-ai-powered-resource-for-project-professionals | primaria (comunicado) | 22-01-2024 |
| 9 | https://www.projectmanagement.com/blog-post/80673/accomplish-more-with-ai-powered-pmi-infinity- | primaria (sitio de PMI) | 31-08-2026 |
| 10 | https://apps.apple.com/us/app/pmi-official/id6744980359 | primaria (ficha del editor) | versiones de 2025 y 2026 **[verificar el año de las últimas]** |
| 11 | https://play.google.com/store/apps/details?id=org.pmi.mobileapp&hl=en_US | primaria (ficha del editor) | actualizada el 14-10-2026 |
| 12 | https://pmi-gc.de/en/news-eng/1283-pmi-infinity-2-0---the-ultimate-ai-powered-project-management-coach | secundaria (capítulo de PMI) | sin fecha visible |
| 13 | https://www.projectmanagement.com/discussion-topic/197400/pmi-infinity-launches-today--thoughts-on-the-new-ai-powered-tool-/?pageNum=5 | secundaria (foro) | enero de 2024 |
| 14 | https://www.scottgraffius.com/blog/files/pmi-infinity-ai-gets-the-basics-of-team-development-alarmingly-and-repeatedly-wrong---by-scott-m-graffius.html | secundaria (opinión) | 17-06-2025 |
| 15 | https://pmstudycircle.com/pmi-membership-fee/ | secundaria | 04-04-2026 |
| 16 | https://claude.com/pricing | primaria (proveedor del modelo) | vigente al 2026-10-29 |
| 17 | https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan | primaria (proveedor del modelo) | vigente al 2026-10-29 |
| R | este repositorio: [Capacidades](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Capacidades), [Evidencia y límites](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Evidencia-y-limites), [PILOTO](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PILOTO.md), [PRUEBAS](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PRUEBAS.md), [INSTALACION](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION.md) | repositorio | 2026-10-29 |

**Por verificar:** precio vigente de la membresía de PMI en pmi.org; si PMI Infinity responde en español; qué guarda
la función "Projects" de la app; integraciones y API de PMI Infinity (la página de PMI las presenta como futuras y un
capítulo menciona Jira, Trello y MS Project); precio y disponibilidad general de Infinity for Organizations; residencia
y retención de datos de PMI Infinity; si incluye contenido de PRINCE2; año de las versiones recientes de la app;
política de datos del proveedor del modelo según el plan con que se use pm-method; y, del lado de pm-method, resultados
del piloto, Windows nativo, Cowork, Docker Desktop, arm64 y conectores MCP de terceros en vivo.
