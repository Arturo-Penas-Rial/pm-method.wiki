# Evidencia y límites

**¿Cómo sabés que funciona?** Pruebas reproducibles hoy; el piloto en un proyecto real, todavía no.

[[/images/resumen-06-pruebas.png|alt=558 pruebas de regresión sin fallos, 5 de 5 recorridos y 0 hallazgos de seguridad altos]]

## Evidencia

Pruebas automáticas repetidas el 2026-10-31 con la versión 2.7.1
([informe de verificación](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/evaluacion/resultados/2026-10-31-difusion-v2.7.1.md)); las pruebas en vivo con
Claude Code son las registradas en [PRUEBAS](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PRUEBAS.md).

| Verificación | Resultado |
|---|---|
| Validación estructural (`validar_paquete.py`) | OK · 39 skills, listado de 6.966 caracteres (límite 7.500); sintaxis compatible con Python 3.9 |
| Regresión (`probar_paquete.py`) | 558 OK · 0 FALLO con Python 3.13 (554 con 3.9) |
| Integración cruzada (`scripts/pruebas/integracion/correr.py`) | 118 OK · 0 FALLO en 38 eslabones (cadenas 1–5); 122 OK en 40 eslabones con las seis cadenas, en la imagen Docker |
| Validación del plugin (`claude plugin validate .`) | aprobada (con el aviso esperado sobre `CLAUDE.md`) |
| Imagen Docker (`pm-pruebas`, sin red) | todas las pruebas OK sin red (dos corridas; regresión 561 OK con Python 3.14, con el caso DD y diagram-design; 5/5 recorridos E2E; 131 bloques Mermaid; webinar 5/5); imagen `pm-method:2.7.1` de 3,35 GB |
| Enrutamiento en vivo | 60/60 en la batería base; 27/28 con vocabulario de PRINCE2 y PMBOK en español; 25/25 con las skills de BMAD instaladas; 14/14 con el resumen de contexto del hook de inicio; 8/8 en mapas estratégicos; 28/28 en las frases de opciones, personas, radar, reuniones, impacto, auditoría, lecciones, productos, período y estimación; 11/11 en las frases de decisiones con sus frases de control (detalle en [PRUEBAS](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PRUEBAS.md)) |
| Diagramas y recorridos | 131 bloques Mermaid, 0 errores; guías E2E 5/5 OK (E2E-1 16 pasos, E2E-2 10, E2E-3 15, E2E-4 16, E2E-5 20; 66 imágenes), con evidencia e imágenes idénticas en dos corridas |
| pm-kb (opcional) | núcleo 39 OK y 116 OK con la base (portal, enlaces compartidos y tableros por actor incluidos); pantallas del portal 68 OK en claro, oscuro y móvil; consultas de oro 14/15 (MRR@5 0,75); `pm-kb verificar` 14 OK en Ubuntu 24.04 limpio y en Docker |
| Material de formación | 5 mazos del webinar sin errores: 10 clases de 90 minutos, 199 diapositivas de contenido, 125 términos de glosario |
| Guardarraíles, idioma y robustez en vivo | guardarraíles 4/4; idioma 5/5; inyección en fuentes, datos desordenados, escala y varias sesiones: todos los chequeos OK; controles permanentes 7/7; integración con BMAD instalado 12/12 |
| Skills externas en vivo | archify, diagram-design, visual-explainer, docx/xlsx/pptx: delegadas y funcionando |

Detalle de cada prueba y cómo repetirla: [PRUEBAS](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PRUEBAS.md).

## Límites conocidos

- El enrutamiento en lenguaje natural es probabilístico: el orquestador y los comandos `/pm-method:…` son la vía
  determinista.
- `cpm.py` cubre dependencias fin-a-comienzo con desfases; relaciones SS/FF/SF, calendarios y nivelación se completan en
  MS Project o ProjectLibre sobre el MSPDI exportado.
- BMAD cambia en casi cada versión menor: el puente está probado con v4, 6.11 y 6.12 (6.12.4 real); fuera de ese rango
  trabaja en modo degradado y lo avisa.
- Los conectores MCP de terceros no se probaron en vivo en este entorno; los contratos están documentados. Los envíos
  SMTP y por webhooks se probaron contra servidores locales, no contra servicios reales.
- Los controles permanentes se probaron con scripts (regresión, integración y guías E2E) y en vivo en un escenario
  (presupuesto de cambio excedido y calidad a volumen); con el presupuesto agotado, `registro.py` no deja que la
  autoridad delegada registre la aprobación y el cambio queda pendiente de la junta.
- Los escenarios de robustez en vivo no se repitieron con las versiones 2.4.0 a 2.6.2; con 2.6.2 se corrió la batería en
  vivo `suite.py todo` (enrutamiento 130/134, guardarraíles e idioma OK); la imagen Docker se construyó y probó con
  2.7.1, pero no con una sesión de Claude Code con credenciales ni en arm64; lo del lado de Windows de las dos guías
  de instalación queda por comprobar.
- Las decisiones con contexto se probaron con scripts (regresión, integración y las cinco guías E2E) y en vivo en el
  enrutamiento, no en una sesión completa que arme y puntúe una hoja; en pm-kb no se probó la respuesta con modelo de
  «Preguntar» ni los modelos de vectores y re-ranqueo.
- El perfil de comunicación solo adapta mensajes: no infiere emociones, personalidad ni datos sensibles; la guía cita
  las normas consultadas, pero no es asesoramiento jurídico.
- PRINCE2® y PMBOK® son marcas de sus titulares; el contenido está destilado en palabras propias.
