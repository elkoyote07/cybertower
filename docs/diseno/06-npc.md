# 06 · NPC y vida de oficina

> **[Base]** = decidido (ver [`decisiones.md`](../decisiones.md)). **[Propuesta]** = para
> discutir.

## La oficina como escenario

**[Base]** D-12 (oficina cotidiana): el edificio no es un búnker, es una oficina normal
con todo lo ridículo que tiene el trabajo de oficina. La sátira (D-11, sátira
corporativa) sale de ahí: de la rutina, de las conversaciones y de las normas absurdas.

Elementos fijados:

- **Conversaciones irrelevantes** entre trabajadores: la vida, la política, los hijos,
  quién es la persona más atractiva de la oficina, el coche nuevo de alguien.
- **Salas de descanso** (las «restrooms»). Existen por alguna razón estúpida; por
  ejemplo, el convenio da derecho a 10 minutos de café cada vez que el trabajador se
  sienta agotado de la vista.
- **Hora de comer**: varios NPC salen de sus despachos y los pisos se vacían en parte.
  Hay directivos que se dejan el portátil encendido.
- **Café**: da mejoras temporales al jugador (D-13, café como *boost*).

**[Propuesta]** Para que la vida de oficina tenga peso en el juego:

- **Horario del día**: con D-16 (un minuto, una hora), una run recorre una jornada
  laboral. Llegada, horas de concentración, pausas de café, comida, tarde y salida
  cambian dónde está la gente y qué se puede hacer.
- **Las conversaciones dan pistas**: entre tanta charla irrelevante se cuela algo útil
  («el de sistemas tiene la contraseña en un pósit», «el ascensor 3 lleva semanas sin
  validar tarjetas»). Escuchar a escondidas es una forma de obtener información.
- **Normas del convenio** como mecánica: cada absurdo burocrático puede abrir un hueco
  (pausas obligatorias, simulacros, reuniones que vacían una planta).

## Estados de ánimo

**[Base]** D-18 (estados de ánimo): cada NPC tiene un estado que decide lo atento que
está y si da la voz de alarma.

| Estado | Atención | Probabilidad de dar la alarma (propuesta) |
|---|---|---|
| Concentrado en su trabajo | Baja: no levanta la vista | Baja, salvo que lo interrumpas |
| Triste | Baja | Baja; puede ser receptivo a la conversación |
| Enfadado | Media | Media; puede avisar por despecho o pasar de todo |
| Entregado a la empresa | Alta | Alta: el chivato ideal |

**[Propuesta]**: que el estado cambie con la hora del día, con lo que hace el jugador
(un café mejora el ánimo) y con lo que pasa en la oficina (una reunión larga enfada a
todo el mundo).

## Ingeniería social

**[Base]** D-19 (ingeniería social): se puede interactuar con los NPC para ganar puntos
u obtener información. Ejemplo: invitar a un café al encargado de limpieza.

Qué son exactamente esos puntos está abierto en P-17 (puntos de ingeniería social).

**[Propuesta]** Acciones iniciales:

| Acción | Efecto posible |
|---|---|
| Invitar a un café | Mejora su ánimo y su disposición hacia ti |
| Seguirle la conversación (hijos, fútbol, el coche) | Gana confianza; puede soltar información |
| Hacerte pasar por alguien (técnico, nuevo, de otra planta) | Te deja pasar o te presta algo |
| Pedir un favor | Que te abra una puerta, te preste la tarjeta, distraiga a alguien |

**[Propuesta]**: los NPC con más acceso (limpieza, mantenimiento, secretarías de
dirección) son los más valiosos y los que menos atención reciben de la empresa, lo que
encaja con la sátira.

El engaño es también la base del combate físico (D-35, combate por engaño); ver
[`07-combate-y-minijuegos.md`](07-combate-y-minijuegos.md).

## Quién detiene y quién avisa

**[Base]** D-31 (detener o avisar): algunos NPC pueden detenerte (un guardia de
seguridad, alguien del SOC); los demás sólo pueden avisar a uno de ellos. Que avisen o no
depende de su estado de ánimo (D-18, estados de ánimo). Detalle de las alarmas en
[`05-ia-defensa.md`](05-ia-defensa.md).

**[Base]** D-17 (seguridad mínima): hay guardias, pero pocos. No debe sentirse como un
lugar de máxima seguridad. Los guardias también son parte de la sátira, no de la amenaza
seria; la única amenaza seria es la IA de seguridad (D-26, IA seria).

## Nombres

**[Base]** Los nombres se generan al azar (D-29, nombres aleatorios), también los de los
NPC.

## El CTO

**[Base]** Un NPC con papel propio: extorsionarlo es la única forma de conseguir la
victoria como CTO (D-27, formas de ganar). Ver
[`02-run-y-progresion.md`](02-run-y-progresion.md).

## NPC con modelo de IA

**[Base]** D-20 (NPC con IA conversacional): a muy largo plazo, los NPC hablarán mediante
un modelo de IA para que las conversaciones tengan profundidad. **No forma parte de las
primeras versiones.**

**[Propuesta]** Para no cerrarse esa puerta desde el principio: que el sistema de
diálogo tenga una interfaz única (el NPC recibe lo que dice el jugador y devuelve
respuesta y efectos), de modo que más adelante se pueda cambiar un árbol de diálogo
escrito a mano por un modelo sin tocar el resto del juego.
