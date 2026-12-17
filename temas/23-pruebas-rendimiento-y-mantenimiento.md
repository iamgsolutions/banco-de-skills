[← Todos los temas](../README.md) · [Cómo cargar un ZIP en Claude](../GUIA.md) · [Créditos](../FUENTES.md)

# Pruebas, rendimiento y mantenimiento

**20 fichas** · **11 ZIP individuales** · [Descargar los ZIP de este tema](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/paquetes/23-pruebas-rendimiento-y-mantenimiento.zip)

Descomprime el paquete del tema una vez. Elige un ZIP interior para subirlo a Claude. Si prefieres una sola skill, pulsa su enlace **ZIP** directamente.

## Empieza con MG Solutions

### Pruebas de una función

Prepara pruebas funcionales a partir de un comportamiento esperado y sus límites.

- **Qué aportar** · Función, reglas y datos ficticios.
- **Qué obtienes** · Una tabla de pruebas propuestas, ordenadas por riesgo, con entrada, acción y resultado comprobable.
- **Cómo probarla** · «Usa la habilidad mg-pruebas. Un campo acepta entre 1 y 50 caracteres.»
- **Qué comprobar** · Incluye 0, 1, 50 y 51 caracteres sin afirmar que se ha ejecutado.

[**Descargar mg-pruebas.zip**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/mg/mg-pruebas.zip) · [Leer instrucciones](https://github.com/iamgsolutions/banco-de-skills/blob/main/skills-mg/mg-pruebas/SKILL.md)

## Skills de otros autores

El título describe una tarea y la segunda columna indica qué puedes pedir. El enlace del autor abre las instrucciones originales de la versión elegida. Revisa los requisitos antes de cargarla. Muchas están en inglés. Puedes pedir la respuesta en español.

### Con ZIP individual

| Tarea | Qué puedes obtener | Requisitos orientativos | Autor y acceso |
|---|---|---|---|
| **Escribir la prueba antes del cambio** | Un caso de prueba que define el comportamiento esperado. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/test-driven-development.zip) · [obra/superpowers](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/test-driven-development/SKILL.md) |
| **Comprobar una web con el navegador** | Una comprobación de las acciones principales en la web. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/browser-testing-with-devtools.zip) · [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/browser-testing-with-devtools/SKILL.md) |
| **Revisar calidad del código** | Una relación priorizada de defectos y mejoras. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/code-review-and-quality.zip) · [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/code-review-and-quality/SKILL.md) |
| **Buscar cuellos de botella** | Un plan de medición para localizar las operaciones lentas. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/performance-optimization.zip) · [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/performance-optimization/SKILL.md) |
| **Planificar registros y métricas** | Indicadores para entender fallos y comportamiento del servicio. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/observability-and-instrumentation.zip) · [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/skills/observability-and-instrumentation/SKILL.md) |
| **Documentar una incidencia resuelta** | Un registro de causa, resolución y prevención. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/postmortem-writing.zip) · [wshobson/agents](https://github.com/wshobson/agents/blob/ec7a90c03fcb6a453bf79e14de611b23d04c1c53/plugins/incident-response/skills/postmortem-writing/SKILL.md) |
| **Evaluar tiempos de carga** | Una revisión de los factores que ralentizan la página. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/web-perf.zip) · [cloudflare/skills](https://github.com/cloudflare/skills/blob/8ebf273daf72906e3f9b2cef5ec3c3e3e3fe7d96/skills/web-perf/SKILL.md) |
| **Revisar un cambio de código antes de integrarlo** | Errores potenciales, impacto y cambios que conviene discutir. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/code-review.zip) · [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/f25a35d97b8f776bae5361a19172c4d23b7694d6/engineering/skills/code-review/SKILL.md) |
| **Aislar el origen de un fallo de programación** | Una hipótesis de causa acompañada de pasos para verificarla. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/debug.zip) · [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/f25a35d97b8f776bae5361a19172c4d23b7694d6/engineering/skills/debug/SKILL.md) |
| **Organizar el seguimiento de una incidencia de servicio** | Un resumen operativo del problema y las tareas de recuperación. | Técnica | [**ZIP**](https://github.com/iamgsolutions/banco-de-skills/raw/refs/heads/main/descargas/23-pruebas-rendimiento-y-mantenimiento/incident-response.zip) · [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/blob/f25a35d97b8f776bae5361a19172c4d23b7694d6/engineering/skills/incident-response/SKILL.md) |

### En la fuente original

Estas referencias requieren consultar la instalación, las dependencias o los permisos de distribución en origen. Algunas están diseñadas para otros entornos.

| Tarea | Qué puedes obtener | Requisitos orientativos | Autor y acceso |
|---|---|---|---|
| **Diagnosticar un error reproducible** | Una secuencia para reproducir el error y localizar su causa. | Técnica | [obra/superpowers](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging/SKILL.md) |
| **Verificar una aplicación local** | Una comprobación del funcionamiento en el equipo de desarrollo. | Técnica | [anthropics/skills](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/webapp-testing/SKILL.md) |
| **Automatizar una prueba de navegador** | Pasos repetibles para verificar el recorrido del usuario. | Codex | [openai/skills](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/playwright/SKILL.md) |
| **Diagnosticar fallos de integración** | Una investigación de fallos en las comprobaciones del proyecto. | Codex | [openai/skills](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-fix-ci/SKILL.md) |
| **Trabajar comentarios de revisión** | Una respuesta a observaciones sobre un cambio pendiente. | Codex | [openai/skills](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-address-comments/SKILL.md) |
| **Explorar errores de la aplicación** | Un resumen de errores registrados y su contexto. | Codex | [openai/skills](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/sentry/SKILL.md) |
| **Probar recorridos completos** | Pruebas que recorren varias pantallas y servicios. | Técnica | [wshobson/agents](https://github.com/wshobson/agents/blob/ec7a90c03fcb6a453bf79e14de611b23d04c1c53/plugins/developer-essentials/skills/e2e-testing-patterns/SKILL.md) |
| **Diseñar pruebas de JavaScript** | Casos de prueba para funciones y componentes web. | Técnica | [wshobson/agents](https://github.com/wshobson/agents/blob/ec7a90c03fcb6a453bf79e14de611b23d04c1c53/plugins/javascript-typescript/skills/javascript-testing-patterns/SKILL.md) |
| **Construir pruebas en Python** | Una propuesta de pruebas para código Python. | Técnica | [wshobson/agents](https://github.com/wshobson/agents/blob/ec7a90c03fcb6a453bf79e14de611b23d04c1c53/plugins/python-development/skills/python-testing-patterns/SKILL.md) |

## Petición para empezar

> Usa la habilidad que acabo de añadir para [tarea]. Primero dime qué necesitas y si dependes de algún conector. Trabaja con este ejemplo ficticio [datos]. Devuelve el resultado en español. Si algo falta, pregúntame. No hagas envíos ni cambios externos.

[Volver al índice](../README.md) · [Todas las skills de MG](../MG.md)
