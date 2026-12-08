# 05 · IA de defensa

> **[Base]** = concepto original, decidido. **[Propuesta]** = para discutir.

## Planteamiento

**[Base]** Dentro del edificio hay una IA de defensa que intenta cazar al jugador. El
jugador debe huir de ella a la vez que escala.

## Presencia en las dos dimensiones

**[Propuesta]** La IA actúa en ambas dimensiones, igual que el jugador:

| Dimensión | Qué hace la IA |
|---|---|
| Virtual | Detecta actividad anómala, revoca credenciales, aísla segmentos, parchea vulnerabilidades, pone trampas (*honeypots*) |
| Física | Bloquea puertas y ascensores, usa cámaras, avisa a seguridad, moviliza drones o guardias (ver P-13, agentes físicos de la IA) |

Esto refuerza el pilar 1 (dos dimensiones, un solo problema): por ejemplo, la tarjeta del
piso 55 deja de servir si la IA detecta su uso y la revoca antes de que llegues al
ascensor.

## Nivel de alerta

**[Propuesta]** Un nivel de alerta global (o por piso; ver P-14, alcance de la alerta)
que sube con las acciones del jugador y baja con el tiempo o con acciones de sigilo:

| Nivel | Comportamiento |
|---|---|
| Normal | Vigilancia rutinaria; el jugador no ha sido detectado |
| Sospecha | Investiga la zona o el nodo donde hubo actividad |
| Búsqueda | Sabe que hay un intruso; revisa credenciales y bloquea accesos |
| Caza | Conoce la posición aproximada; persigue activamente |

**Acciones que generan ruido** (ejemplos): escalar privilegios, extraer muchos datos,
forzar puertas, usar una credencial en un sitio inesperado, que una persona te vea donde
no debes estar.

## Captura

**[Base]** Que la IA atrape al jugador es una de las formas de perder la run.

Qué significa exactamente "ser atrapado" en cada dimensión (¿te expulsan de la red sin
más, o te atrapan también en la física?) está abierto en P-7 (condiciones de fin de run).

## Relación con el tiempo

**[Propuesta]** La IA se vuelve más capaz a medida que avanza el reloj de la run (ver
[`02-run-y-progresion.md`](02-run-y-progresion.md)), de forma que las runs largas sean
cada vez más tensas y no haya incentivo a quedarse indefinidamente en pisos bajos.
