# Decisiones

Registro de lo decidido (**D-n**) y de lo que falta por decidir (**P-n**, preguntas
abiertas). Los códigos no se reutilizan: si una decisión se revierte, se añade una nueva
que la sustituye y se marca la antigua como sustituida.

Al citar un código en cualquier documento, acompáñalo de dos o tres palabras que digan de
qué va, por ejemplo «D-4 (dos dimensiones)», para que nadie tenga que venir aquí a
mirarlo.

## Cómo se añade una decisión

1. Abre un issue (o comenta en el de la pregunta abierta) con la propuesta y el motivo.
2. Cuando haya acuerdo, añade la fila en «Decididas», con fecha y enlace al issue.
3. Si cerraba una pregunta abierta, márcala como resuelta y apunta la decisión que la
   cierra.
4. Actualiza el documento de diseño afectado: lo que era **[Propuesta]** pasa a
   **[Base]**.

## Decididas

Las decisiones D-1 a D-9 vienen del concepto original del juego.

| Código | Decisión | Fecha |
|---|---|---|
| D-1 | **Género roguelite**: cada run empieza sin objetos | 2026-12-08 |
| D-2 | **Datos** como recurso de la run, vendidos en el mercado negro para comprar mejoras | 2026-12-08 |
| D-3 | **Monero** como recurso persistente entre runs, para comprar mejoras de salida | 2026-12-08 |
| D-4 | **Dos dimensiones**, física y virtual, interconectadas | 2026-12-08 |
| D-5 | **Torre muy alta**, con pisos preferiblemente generados de forma procedimental | 2026-12-08 |
| D-6 | **Subir = más recompensa**: los pisos altos tienen proyectos más complejos y más recursos | 2026-12-08 |
| D-7 | **Tiempo límite** por run | 2026-12-08 |
| D-8 | **IA de defensa** que caza al jugador | 2026-12-08 |
| D-9 | **Saltos de muchos pisos** posibles con credenciales obtenidas en la dimensión virtual | 2026-12-08 |
| D-10 | **Proyecto open source** y colaborativo; la documentación se escribe para que la lea otra persona | 2026-12-08 |

## Preguntas abiertas

### Técnicas (bloquean el inicio del código)

| Código | Pregunta | Notas |
|---|---|---|
| P-1 | **Motor** | Godot, Unity, Bevy, web (Phaser, PixiJS)… Para un proyecto open source pesa que el motor sea libre y fácil de instalar para quien colabore |
| P-2 | **Perspectiva y dimensiones gráficas** | 2D cenital, 2D lateral (encaja con "subir pisos"), isométrico, 3D. Condiciona P-1 (motor) |
| P-3 | **Licencia** | Código (MIT, GPL…) y recursos gráficos y sonoros (CC BY, CC BY-SA…) pueden llevar licencias distintas |
| P-4 | **Idioma** del código, de los commits y de la documentación | La documentación arranca en español |
| P-5 | **Plataformas** objetivo | Escritorio (Linux, Windows, macOS), web… |

### De diseño

| Código | Pregunta | Dónde se trata |
|---|---|---|
| P-6 | **Tono y estética**: ciberpunk oscuro, sátira corporativa, realista… | [01 · Visión](diseno/01-vision.md) |
| P-7 | **Condiciones de fin de run**: tiempo, captura, salida voluntaria; qué es "ser atrapado" | [02](diseno/02-run-y-progresion.md), [05](diseno/05-ia-defensa.md) |
| P-8 | **Cómo se gana monero** | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-9 | **Naturaleza del tiempo**: real o por acciones; fijo o ampliable | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-10 | **Objetivo final de la run**: ¿hay un piso último, o la torre es infinita y se juega a llegar lo más alto posible? | [03 · El edificio](diseno/03-edificio.md) |
| P-11 | **Jugabilidad de la dimensión virtual**: tiempo real, turnos, puzle; cómo se representa | [04 · Dimensiones](diseno/04-dimensiones.md) |
| P-12 | **Cuerpo durante la conexión**: ¿queda expuesto en la dimensión física? | [04 · Dimensiones](diseno/04-dimensiones.md) |
| P-13 | **Agentes físicos de la IA**: guardias, drones, robots, o sólo control del edificio | [05 · IA de defensa](diseno/05-ia-defensa.md) |
| P-14 | **Alcance de la alerta**: global o por piso | [05 · IA de defensa](diseno/05-ia-defensa.md) |
| P-15 | **Combate**: ¿existe alguno, o el hacker sólo huye, se esconde y engaña? | [01 · Visión](diseno/01-vision.md) |
