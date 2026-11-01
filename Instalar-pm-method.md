# Instalar pm-method

Dos caminos separados, cada uno con su guía paso a paso, sus comandos verificados y lo que deberías ver en cada paso:

| Camino | Guía | Para quién |
|---|---|---|
| WSL2 o Linux | [INSTALACION-WSL2](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION-WSL2.md) | Windows con WSL2 y Ubuntu, o Linux; con Claude Code (recomendado) o con Hermes |
| Docker | [INSTALACION-DOCKER](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION-DOCKER.md) | Docker Desktop o Docker Engine sobre WSL2: todo en un contenedor, con las pruebas del paquete sin red |

La [guía general](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/INSTALACION.md) cubre credenciales, BMAD, skills externas, conectores MCP y verificación. La
imagen Docker está descrita en [DOCKER](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/DOCKER.md).

## Lo mínimo

```bash
claude plugin marketplace add Arturo-Penas-Rial/pm-method
claude plugin install pm-method@pm-method
```

Luego, en una sesión de Claude Code: `/pm-method:pm-nuevo "Mi proyecto"` y «¿qué sigue?». Requiere un plan pago de
Claude o la API ([costos en el comparativo](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Comparativo-con-PMI-Infinity)).

## pm-kb (opcional)

La búsqueda citada en los proyectos y el portal se suman en cualquiera de los dos caminos (§8 de cada guía). Referencia
técnica: [PM-KB](https://github.com/Arturo-Penas-Rial/pm-method/blob/main/docs/PM-KB.md). Qué muestra: [Portal del proyecto](https://github.com/Arturo-Penas-Rial/pm-method/wiki/Portal-del-proyecto).
