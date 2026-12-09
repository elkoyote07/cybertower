# Cómo contribuir

Gracias por querer participar. El proyecto está en fase de diseño, así que ahora mismo las
contribuciones más útiles son opinar sobre las preguntas abiertas y proponer contenido.

## Antes de empezar

1. Lee [`docs/diseno/01-vision.md`](docs/diseno/01-vision.md), sobre todo los **pilares**:
   son el criterio para aceptar o rechazar ideas.
2. Revisa [`docs/decisiones.md`](docs/decisiones.md) para no reabrir algo ya decidido sin
   motivo, y para ver qué preguntas siguen abiertas.

## Proponer una idea de diseño

- Abre un issue que diga **qué** propones, **qué pilar** refuerza y, si toca una pregunta
  abierta, **cuál** (por ejemplo «P-8, cómo se gana monero»).
- Las ideas pequeñas (un objeto, un puente nuevo, una mejora) pueden ir directamente como
  pull request a la ficha del sistema, marcadas como **[Propuesta]**.
- Una propuesta pasa a **[Base]** sólo cuando queda registrada como decisión en
  `docs/decisiones.md`.

## Trabajar en un sistema

Cada documento de `docs/diseno/` describe un sistema que puede trabajarse por separado.
Para evitar pisarse:

- Antes de empezar algo grande, abre o asígnate un issue.
- Un pull request por cambio coherente; si tocas varios sistemas, explica por qué.
- Si tu cambio afecta a otro sistema (por ejemplo, una mejora que cambia cómo reacciona
  la IA de defensa), actualiza también la ficha de ese sistema o menciónalo en el PR.

## Estilo de la documentación

- Markdown, en español (mientras no se decida otra cosa en P-4, idioma del proyecto).
- Cada código (D-n, P-n…) va acompañado de dos o tres palabras que digan qué es:
  «D-7 (tiempo límite)», no «D-7» a secas.
- Distingue siempre lo decidido (**[Base]**) de lo propuesto (**[Propuesta]**).
- Si introduces un término nuevo, añádelo a [`docs/glosario.md`](docs/glosario.md).
- Al cerrar un trabajo que cambie el estado del proyecto, añade una entrada en
  [`docs/bitacora.md`](docs/bitacora.md).

## Código

Aún no hay código. El motor es Godot 4 (D-21, motor). Las normas de estilo, estructura de
carpetas y pruebas se escribirán cuando se cierre P-4 (idioma del proyecto) y empiece el
primer prototipo.
