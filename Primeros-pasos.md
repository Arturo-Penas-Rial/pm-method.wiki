# Primeros pasos

[[/images/resumen-08-como-empezar.png|alt=Cómo empezar: un piloto en paralelo de cuatro semanas]]

```bash
claude plugin marketplace add Arturo-Penas-Rial/pm-method
claude plugin install pm-method@pm-method
```

Luego, en una sesión: `/pm-method:pm-nuevo "Mi proyecto"` y "¿qué sigue?". Guía paso a paso según el camino elegido:
[INSTALACION-WSL2](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION-WSL2.md) (sobre WSL2 o Linux, con Claude Code o Hermes) o
[INSTALACION-DOCKER](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION-DOCKER.md) (contenedor Docker); guía general: [INSTALACION](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION.md). pm-kb, la
búsqueda citada en los proyectos, se suma en cualquiera de los dos caminos (§8 de cada guía; referencia en [PM-KB](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PM-KB.md)).

Para probar las capacidades paso a paso, como usuario y con prompts: [guías de recorrido E2E](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/guias/README.md) (riesgos con
opciones y contingencia; alcance, cambio, impacto y mapa de ruta; interesados, OKR, radar y avance; producto de la idea
al producto con BMAD, con el ciclo de las lecciones y el expediente de auditoría; de la idea al proyecto diseñado). Cada guía tiene la tabla "Del uso único al control continuo" y su material de webinar en
[docs/webinar/](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/webinar/README.md).

Para adoptarlo en una organización: un **piloto en paralelo** de 4 semanas (1 de preparación + 3 de uso), en el que el
proyecto se sigue gestionando como siempre y pm-method produce lo mismo en una carpeta aparte para comparar; métricas
semanales, revisión experta, prueba de usabilidad y criterio de adopción escrito antes de empezar ([PILOTO](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PILOTO.md)).

## El piloto en paralelo

| Fase | Semana | Qué se hace | Para avanzar |
|---|---|---|---|
| 0 · Instalación | 1 | instalar en el equipo de quien lidera y correr la lista de aceptación | 13/13 puntos de la lista o desvíos explicados |
| 1 · Arranque | 1 | crear el proyecto, cargar mandato, roles y riesgos, y elegir tres productos para comparar | carpeta del proyecto con sanidad 0 ERROR |
| 2 · Uso semanal | 2–4 | actas, registros, highlight y controles cada semana; una puerta si corresponde | registro semanal completo |
| 3 · Evaluación | 4 | revisión experta, usabilidad, costo y decisión de adopción | informe de piloto con decisión |

Qué se mide cada semana: tiempo por producto, correcciones, incidentes, integridad, trazabilidad, costo y adopción.

**Cuándo adoptarlo (criterio escrito antes de empezar):** 0 incidentes bloqueantes en las últimas 2 semanas, rúbrica
promedio ≥ 3 sin criterios bloqueantes, ahorro de tiempo ≥ 30 %, usabilidad SUS ≥ 68. Plan completo, rúbrica de
revisión experta y prueba de usabilidad: [PILOTO](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PILOTO.md).
