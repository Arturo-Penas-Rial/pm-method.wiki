# Valor diferencial y destinatarios

## Valor diferencial

1. **Gobierno real, no texto generado.** Cada puerta queda en `estado.json` y en `decisiones.csv` con quién decidió,
   cuándo y con qué condiciones. Los subagentes no pueden registrar decisiones de la junta.
2. **La especificación no se duplica.** pm-method no edita BMAD: lee, mide y devuelve decisiones con un documento de
   traspaso. Un requisito nuevo en el PRD sin cambio aprobado aparece como **ESP-10** y bloquea la puerta.
3. **Verificado, no solo diseñado.** 558 pruebas automáticas de regresión (incluida una instalación real de BMAD
   6.12.4 y envíos SMTP y por webhooks contra servidores locales), una suite de integración cruzada de 118 comprobaciones,
   cinco recorridos E2E reproducibles, validación del plugin con la CLI y pruebas en vivo con Claude Code real:
   enrutamiento, guardarraíles, idioma, robustez y skills externas.
4. **Degrada con elegancia.** Sin skills externas usa Mermaid y scripts propios; sin BMAD usa su propia especificación
   (`requisitos.md`, `backlog.csv`); sin MCP trabaja con archivos.
5. **Abierto y portable.** Licencia MIT; la fuente de verdad es una carpeta de Markdown, CSV y JSON que se versiona con
   git y se lee sin pm-method.

## Para quién

| Perfil | Qué obtiene |
|---|---|
| Gestor de proyectos | planes, registros, informes y puertas preparados con método; comunicados por interesado enviados con aprobación; menos trabajo administrativo |
| Ejecutivo y junta | decisiones claras con opciones, tolerancias y excepciones a tiempo |
| Product owner / equipo ágil | backlog sincronizado con BMAD, MoSCoW, release plan, avance por puntos |
| PMO / CoE de IA | un estándar reproducible de gestión asistida, con trazabilidad y controles |

Por dónde empezar según tu perfil: [Casos de punta a punta](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Casos-E2E).
