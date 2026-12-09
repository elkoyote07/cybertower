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

### Concepto original (2026-12-08)

| Código | Decisión |
|---|---|
| D-1 | **Género roguelite**: cada run empieza sin objetos |
| D-2 | **Datos** como recurso de la run, vendidos en el mercado negro para comprar mejoras |
| D-3 | **Monero** como recurso persistente entre runs, para comprar mejoras de salida |
| D-4 | **Dos dimensiones**, física y virtual, interconectadas |
| D-5 | **Torre muy alta**, con pisos preferiblemente generados de forma procedimental |
| D-6 | **Subir = más recompensa**: los pisos altos tienen proyectos más complejos y más recursos |
| D-7 | **Tiempo límite** por run |
| D-8 | **IA de defensa** que caza al jugador |
| D-9 | **Saltos de muchos pisos** posibles con credenciales obtenidas en la dimensión virtual |
| D-10 | **Proyecto open source** y colaborativo; la documentación se escribe para que la lea otra persona |

### Segunda ronda (2026-12-08)

| Código | Decisión | Cierra |
|---|---|---|
| D-11 | **Tono de sátira corporativa**: crítica al mundo de la empresa vista por un hacker, incluido el pentesting corporativo superficial, que lanza herramientas automáticas sin conocimiento técnico ni interés por la calidad | P-6 (tono) |
| D-12 | **La oficina cotidiana es el escenario**: charlas irrelevantes (vida, política, hijos, quién es la más atractiva de la ofi, el coche nuevo), salas de descanso con normas absurdas del convenio, hora de comer con pisos que se vacían, directivos que dejan el portátil encendido | — |
| D-13 | **El café da mejoras temporales** (*boost*) | — |
| D-14 | **Comandos y herramientas reales** en la dimensión virtual, con una **IA asistente** del personaje que los facilita para que no haga falta saber de pentesting | P-11 (jugabilidad virtual), en parte |
| D-15 | **Contactos de la dark web** de pago que consiguen accesos o ayudan a escribir comandos; los que ayudan se burlan del jugador («script kiddie», «wilson») | — |
| D-16 | **Tiempo real acelerado**: un minuto real equivale a una hora de juego. Valor provisional, a ajustar probando | P-9 (naturaleza del tiempo), en parte |
| D-17 | **Seguridad física mínima**: hay guardias, pero pocos. Es una oficina, no una fortaleza | P-13 (agentes físicos), en parte |
| D-18 | **NPC con estado de ánimo** (concentrado, triste, enfadado, entregado a la empresa) que decide lo atentos que están y si dan la voz de alarma | — |
| D-19 | **Ingeniería social con los NPC**: interactuar con ellos (por ejemplo, invitar a un café al encargado de limpieza) para ganar puntos u obtener información | — |
| D-20 | **NPC con modelo de IA para conversar**: objetivo a muy largo plazo, fuera de las primeras versiones | — |
| D-21 | **Motor Godot 4** | P-1 (motor) |
| D-22 | **Primera persona** | P-2 (perspectiva) |
| D-23 | **Estilo visual**: escenarios en 3D con personajes en 2D (sprites o animaciones tipo gif), de aspecto indie. Referencias de estilo: Paper Mario, Hotel Dusk | — |
| D-24 | **Licencia open source**; queda por elegir cuál | P-3 (licencia), en parte |
| D-25 | **Fin de la run**: se agota el tiempo o te atrapa la IA de seguridad. No hay salida voluntaria. Si te atrapan, te «arrestan» y pierdes todo lo de la run menos el monero acumulado | P-7 (fin de run) |
| D-26 | **La IA de seguridad es el único personaje serio**: el único que reacciona con lógica a lo que está pasando | — |

### Tercera ronda (2026-12-08)

| Código | Decisión | Cierra |
|---|---|---|
| D-27 | **Varias formas de ganar**: conseguir el *domain admin* de la empresa matriz; que te contrate un grupo de hackers famoso; que te nombren CTO de la empresa, lo que sólo se consigue extorsionando al CTO | P-10 (objetivo final), en parte |
| D-28 | **La IA de seguridad aprende entre runs** de los patrones del jugador: cada vez es más difícil de burlar y, si repite tácticas, se adelanta | — |
| D-29 | **Nombres generados al azar** para los elementos del juego | — |
| D-30 | **Escenarios autogenerados en iteraciones posteriores**, incluidos los elementos tecnológicos, colocados con lógica según su uso (tomas RJ45 donde hay puestos) y de forma justa para el jugador. Precisa D-5 (torre generada) | — |
| D-31 | **Unos NPC detienen y otros avisan**: guardias y personal del SOC pueden detenerte; el resto tiene que avisar a uno de ellos | P-13 (guardias), en parte |
| D-32 | **Alarmas virtuales** por detección de patrones (por ejemplo, el dominio malicioso del C2), que se cruzan con las físicas | — |
| D-33 | **Alarma física por departamento**: un departamento es una colección de pisos y la alarma es regional dentro de él, salvo en ciertos departamentos importantes, donde pasa a ser global o persistente entre varios | P-14 (alcance de la alerta) |

### Cuarta ronda (2026-12-08)

| Código | Decisión | Cierra |
|---|---|---|
| D-34 | **Combate virtual como hackeo típico algo simplificado**: el juego debe transmitir conocimiento técnico y ser realista. El detalle está por definir | P-15 (combate), en parte |
| D-35 | **Combate físico basado en el engaño** | P-15 (combate), en parte |
| D-36 | **Minijuegos** para convertir acciones de hacking muy complejas o lentas en algo ameno. Ejemplo fijado: todo reto de crackeo (como el 4-way handshake de un Wi‑Fi) abre una partida de ajedrez contra **Mr. Hash**, que hay que ganar para obtener el crack | — |

### Quinta ronda (2026-12-08)

| Código | Decisión | Cierra |
|---|---|---|
| D-37 | **Se permite la violencia física** cuerpo a cuerpo | P-15 (violencia física), en parte |
| D-38 | **Cárcel y secuelas**: si el jugador pierde habiendo usado la violencia, lo encarcelan y empieza la siguiente run con una secuela al azar (adicción, falta de confianza, lesión…). Si pierde sin violencia, lo liberan por falta de pruebas, pero le requisan todo salvo el monero | — |

### Sexta ronda (2026-12-08)

| Código | Decisión | Cierra |
|---|---|---|
| D-39 | **Se aceptan los añadidos sobre violencia y secuelas**: la violencia es rápida y ruidosa (quien la sufre o la ve da la alarma casi seguro) y el hacker no es un luchador; la sustancia de la adicción se consigue en el edificio (el café, la más satírica); las secuelas se pueden quitar con monero; más secuelas posibles (paranoia, insomnio, mala fama) | — |
| D-40 | **Perder siempre acaba en arresto**, sea por tiempo o por captura; con violencia previa, en cárcel. Precisa D-25 (fin de run) y D-38 (cárcel y secuelas) | P-16 (tiempo frente a arresto) |
| D-41 | **La duración de una secuela depende de su tipo**; las duraciones concretas, por decidir | P-25 (duración de las secuelas), en parte |

### Séptima ronda (2026-12-08)

| Código | Decisión | Cierra |
|---|---|---|
| D-42 | **Stats del personaje al azar en cada partida**. Una partida contiene varias runs | — |

## Preguntas abiertas

### Técnicas

| Código | Pregunta | Notas |
|---|---|---|
| P-3 | **Qué licencia concreta** | D-24 (licencia open source) fija que será libre. Código (MIT, GPL…) y recursos gráficos y sonoros (CC BY, CC BY-SA…) pueden llevar licencias distintas. Si se usa un motor de ajedrez GPL para Mr. Hash (Stockfish), el juego tendrá que ser GPL |
| P-4 | **Idioma** del código, de los commits, de la documentación y del juego | La documentación arranca en español |
| P-5 | **Plataformas** objetivo | Godot 4 exporta a Linux, Windows, macOS y web |

### De diseño

| Código | Pregunta | Dónde se trata |
|---|---|---|
| P-8 | **Cómo se gana monero**. D-25 (fin de run) da a entender que se acumula durante la run, no sólo al final | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-9 | **Tiempo**: D-16 (tiempo acelerado) fija la escala; falta decidir la duración de una run y si el tiempo se puede ampliar | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-10 | **Último piso**: D-27 (formas de ganar) fija cómo se gana; falta saber si la torre tiene un último piso o es infinita | [03 · El edificio](diseno/03-edificio.md) |
| P-11 | **Interfaz de la dimensión virtual**: cómo se ve la terminal en primera persona, cuánto teclea el jugador y cuánto la IA asistente | [04 · Dimensiones](diseno/04-dimensiones.md) |
| P-12 | **Cuerpo durante la conexión**: ¿queda expuesto en la dimensión física? | [04 · Dimensiones](diseno/04-dimensiones.md) |
| P-13 | **Quién manda a los guardias**: ¿los dirige la IA de seguridad o van por libre? ¿Hay algo más que guardias y SOC (cámaras, cerraduras)? | [05 · IA de defensa](diseno/05-ia-defensa.md) |
| P-15 | **Mecánicas de la violencia**: D-37 (violencia permitida) la permite; falta qué cuenta como violencia y cómo se juega el cuerpo a cuerpo en primera persona | [07 · Combate y minijuegos](diseno/07-combate-y-minijuegos.md) |
| P-17 | **Qué son los «puntos» de la ingeniería social**: ¿confianza con cada NPC, una reputación general, otra cosa? | [06 · NPC y vida de oficina](diseno/06-npc.md) |
| P-18 | **Cómo funcionan los contactos de la dark web**: se pagan con datos o con monero; si son mejoras de run o permanentes | [04 · Dimensiones](diseno/04-dimensiones.md) |
| P-19 | **Cruces entre alarmas físicas y virtuales**: la casuística completa de qué dispara qué. Hay una matriz de partida | [05 · IA de defensa](diseno/05-ia-defensa.md) |
| P-20 | **Qué es la empresa matriz**: ¿es la dueña de la torre, otra sede, o está en lo alto de la torre? ¿Cada run es una filial distinta? | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-21 | **Qué pasa al ganar**: qué recompensa da cada victoria, si se acaba la partida o se sigue jugando, y cómo se consigue que te contrate el grupo de hackers | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-23 | **Perder un minijuego**: si se pierde contra Mr. Hash, ¿se puede reintentar, a qué coste (tiempo, alerta, datos)? | [07 · Combate y minijuegos](diseno/07-combate-y-minijuegos.md) |
| P-24 | **Catálogo de minijuegos**: qué otras acciones técnicas tienen minijuego y cuál | [07 · Combate y minijuegos](diseno/07-combate-y-minijuegos.md) |
| P-25 | **Duración de las secuelas**: D-41 (duración por tipo) fija que depende del tipo; falta la duración de cada una y si se acumulan | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-26 | **Stats del personaje**: cuáles hay y en qué influyen | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-27 | **Límites de la partida**: cuándo empieza y termina, y qué persiste dentro de ella y entre partidas (monero, aprendizaje de la IA, secuelas) | [02 · Run y progresión](diseno/02-run-y-progresion.md) |
| P-22 | **Alcance del aprendizaje de la IA**: qué patrones aprende, cómo se le muestra al jugador y si se puede reiniciar | [05 · IA de defensa](diseno/05-ia-defensa.md) |

### Resueltas

| Código | Resuelta por |
|---|---|
| P-1 (motor) | D-21 (Godot 4) |
| P-2 (perspectiva) | D-22 (primera persona) |
| P-6 (tono y estética) | D-11 (sátira corporativa) y D-23 (estilo visual) |
| P-7 (fin de run) | D-25 (tiempo o arresto) |
| P-14 (alcance de la alerta) | D-33 (alarma por departamento) |
| P-16 (tiempo frente a arresto) | D-40 (arresto siempre) |
