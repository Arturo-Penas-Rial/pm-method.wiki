# pm-method · gestión de proyectos asistida por IA, con método, gobierno y trazabilidad

**¿Cuántas decisiones de tu cartera dependen de que alguien se acuerde?** Tres resultados de los casos de prueba de punta
a punta (corrida reproducible, proyecto ficticio):

- **Un cambio de 15.000 aprobado de palabra** por quien tenía un límite de 10.000 no se puede registrar: el análisis de
  impacto del mismo día lo eleva a la junta ([guía E2E-2](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/guias/E2E-2-alcance-roadmap.md), «Por qué importa» y paso 10).
- **La reserva de riesgo pasa del 18 % al 94 %** en cinco corridas de la sanidad; al cruzar el 80 %, el aviso sale solo
  ([guía E2E-1](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/guias/E2E-1-riesgos.md), «Indicadores que vas a ver»).
- **Una sola palabra cambiada** en una copia del expediente de auditoría: la verificación la delata y la bitácora (142
  escrituras) muestra que no salió de los scripts ([guía E2E-4](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/guias/E2E-4-producto-bmad.md), paso 9b).

[[/images/resumen-01-portada.png|alt=Portada del resumen ejecutivo: tres resultados de los casos de prueba]]

pm-method convierte a Claude Code (y a Cowork o Hermes) en un **equipo de gestión de proyectos que trabaja con
PRINCE2 7**, usa las técnicas de PMBOK 8 cuando hacen falta, produce los artefactos con plantillas profesionales y
gobierna el producto **sobre la especificación BMAD sin duplicarla**: el equipo de producto especifica, pm-method
gobierna, y cada decisión queda registrada y verificada.

pm-method es un plugin de código abierto (licencia MIT) para Claude Code, también usable en Cowork y Hermes. **El modelo
prepara, la persona decide y los scripts verifican y registran.** Versión 2.7.1.

## Cómo está organizada esta wiki

| Página | Qué encontrás |
|---|---|
| [El problema](https://github.com/Arturo-Penas-Rial/pm-method/wiki/El-problema) | lo que hoy se controla a mano, una sola vez o nunca, y qué cambia |
| [Capacidades](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Capacidades) | cómo funciona y qué ofrece, capacidad por capacidad |
| [Valor diferencial y destinatarios](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Valor-diferencial) | por qué es distinto y para quién es |
| [Portal del proyecto](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Portal-del-proyecto) | cartera, historial de cada puerta y enlaces de solo lectura (opcional) |
| [Caso de ejemplo](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Caso-de-ejemplo) | un cambio de 15.000 aprobado de palabra con un límite de 10.000 |
| [Evidencia y límites](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Evidencia-y-limites) | cómo se verificó y qué no hace o no probó |
| [Comparativo con PMI Infinity](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Comparativo-con-PMI-Infinity) | pm-method, PMI Infinity y la gestión tradicional, con fuentes |
| [Primeros pasos](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Primeros-pasos) | instalar, probar con una guía y adoptarlo con un piloto en paralelo |
| [Instalar pm-method](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Instalar-pm-method) | los dos caminos: WSL2 o Linux, y Docker |
| [Casos de punta a punta](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Casos-E2E) | las cinco guías paso a paso y por dónde empezar según tu perfil |
| [Webinar y talleres](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Webinar) | el material de las diez clases de 90 minutos |
| [Contacto y colaboración](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Contacto) | cómo sumarte al desarrollo y a quién consultar |

## El resumen completo para presentar o enviar

- [PDF](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/resumen-ejecutivo/resumen-ejecutivo-pm-method.pdf) (31 páginas: 9 ejecutivas y un anexo),
  [PowerPoint](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/resumen-ejecutivo/resumen-ejecutivo-pm-method.pptx) y
  [HTML](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/resumen-ejecutivo/resumen-ejecutivo-pm-method.html) (para verlo en el navegador, descargalo y abrilo).
- [Spot de 63 segundos](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/resumen-ejecutivo/spot/pm-method-spot.mp4) y su
  [versión corta](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/resumen-ejecutivo/spot/pm-method-spot-corto.mp4).
- [Resumen ejecutivo en Markdown](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/RESUMEN-EJECUTIVO.md), la fuente de estas páginas.
