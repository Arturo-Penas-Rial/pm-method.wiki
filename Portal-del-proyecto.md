# Portal del proyecto

**La junta ve el estado sin pedirlo: cartera, historial de cada puerta y enlaces de solo lectura.**

[[/images/resumen-04-portal.png|alt=Portal de pm-kb: cartera, historial de cada puerta y enlace compartido]]

El portal de pm-kb, un componente opcional, publica el tablero que genera pm-method. Cada persona entra con su token y
nada se escribe en la carpeta del proyecto.

- **Cartera:** primero lo que pide acción: excepciones, bloqueos de la próxima puerta y decisiones pendientes.
- **Historial:** una instantánea congelada en cada puerta decidida, con quién decidió, y el tablero actual, en vivo.
- **Enlace compartido:** solo lectura, con vencimiento y revocable; puede mostrar solo lo de una persona según la RACI.

Las capturas son recortes de la corrida de referencia de la [guía E2E-3](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/guias/E2E-3-interesados-okr-avance.md)
(paso 15), con un proyecto ficticio.

| Capacidad | Cómo lo hace | Beneficio |
|---|---|---|
| **Búsqueda citada (opcional)** | pm-kb, componente aparte del plugin: índice en PostgreSQL de las carpetas de los proyectos, búsqueda en español o inglés con versiones vigente y aprobada y relaciones por ids que siguen funcionando si un archivo se mueve; MCP de solo lectura; se instala sobre WSL2 o con Docker y se mantiene al día solo | La respuesta a «por qué se decidió esto» llega en segundos y con la cita de dónde sale |
| **Portal del proyecto (opcional)** | la web de pm-kb, con token por persona: cartera de proyectos con lo que pide acción primero, el tablero que genera pm-method con una instantánea por cada puerta decidida, artefactos clave y diagramas en un marco aislado, la ficha de cada tarjeta; enlaces de solo lectura que vencen y se revocan, también para un solo actor según la RACI | La junta y quien no usa Claude ven el estado y su historia en el navegador, sin pedir un informe; nada se escribe en la carpeta del proyecto |

pm-kb se instala aparte, sobre WSL2 o con Docker: referencia en [PM-KB](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PM-KB.md) y paso a paso en el §8 de
cada guía de instalación ([Instalar pm-method](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Instalar-pm-method)).
