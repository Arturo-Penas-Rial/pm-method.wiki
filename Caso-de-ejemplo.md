# Caso de ejemplo: un cambio de 15.000 aprobado de palabra con un límite de 10.000

**¿Lo frena tu proceso o lo ves al cerrar la etapa?**

[[/images/resumen-05-caso.png|alt=Caso E2E-2: el cambio C-002 aprobado de palabra fuera de la autoridad delegada]]

**El problema.** El alcance se define bien una vez y se controla mal después. Los cambios se aprueban «porque son
razonables» y nadie suma lo comprometido.

**Qué pasó en el caso** (proyecto ficticio de la [guía E2E-2](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/guias/E2E-2-alcance-roadmap.md)):

| Fecha | Hecho |
|---|---|
| 17/2 | La autoridad de cambio, que puede aprobar hasta 10.000 por cambio, aprueba de palabra un cambio obligatorio de 15.000. |
| 19/2 | Al registrarlo, el sistema rechaza esa aprobación: supera el límite y el saldo del presupuesto de cambio (9.000 + 15.000 = 24.000 de 12.000). |
| 19/2 | El análisis de impacto del mismo día lo eleva a la junta, con las opciones y la recomendación de pedir un plan de excepción. |
| 26/2 | La junta amplía el presupuesto de cambio a 32.000 y aprueba el cambio y el plan de excepción; el VAN sigue positivo: 30.939. |

C-002 usaría el 200 % del presupuesto de cambio, el 150 % del límite de quien lo aprobó de palabra y el 143 % de la
tolerancia de tiempo de la etapa: no lo puede decidir la autoridad de cambio, lo decide la junta (paso 10).

La guía tiene 10 pasos y se reproduce con el proyecto de prueba del repositorio: [Casos de punta a punta](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Casos-E2E).
