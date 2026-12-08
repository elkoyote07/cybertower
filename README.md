# Cybertower

Roguelite sobre un hacker infiltrado en un rascacielos corporativo. Cada run empieza sin
nada: hay que escalar pisos —y privilegios— antes de que se acabe el tiempo y mientras
una IA de defensa te da caza. El edificio existe en dos dimensiones conectadas entre sí:
la **física** (pasillos, puertas, ascensores, personas) y la **virtual** (redes,
máquinas, cuentas, permisos). Lo que consigues en una te abre camino en la otra.

Es una **sátira corporativa**: todo el mundo en la oficina está a sus cosas (el café, el
coche nuevo, los hijos) y la IA de seguridad es lo único serio del edificio. Se juega en
**primera persona** con **Godot 4**, con escenarios en 3D y personajes en 2D.

> **Estado:** fase de diseño. No hay código todavía. Lo que hay es la documentación de
> diseño, que es la base para repartir el trabajo.

## Por dónde empezar

| Si quieres… | Lee |
|---|---|
| Entender el juego en cinco minutos | [`docs/diseno/01-vision.md`](docs/diseno/01-vision.md) |
| Saber qué está decidido y qué no | [`docs/decisiones.md`](docs/decisiones.md) |
| Ponerte a trabajar en un sistema | La ficha del sistema en [`docs/diseno/`](docs/diseno/) y [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| Saber qué significa un término | [`docs/glosario.md`](docs/glosario.md) |
| Ver qué se ha hecho y cuándo | [`docs/bitacora.md`](docs/bitacora.md) |

## Documentos de diseño

| Documento | Sistema |
|---|---|
| [01 · Visión](docs/diseno/01-vision.md) | Pitch, pilares y fantasía del jugador |
| [02 · Run y progresión](docs/diseno/02-run-y-progresion.md) | Bucle de la run, formas de ganar, tiempo límite, datos, monero y mejoras |
| [03 · El edificio](docs/diseno/03-edificio.md) | Pisos y departamentos, generación, nombres, acceso y ascensores |
| [04 · Dimensiones](docs/diseno/04-dimensiones.md) | Dimensión física, dimensión virtual y los puentes entre ambas |
| [05 · IA de defensa y alarmas](docs/diseno/05-ia-defensa.md) | El antagonista: aprendizaje entre runs, alarmas físicas y virtuales, quién detiene, arresto |
| [06 · NPC y vida de oficina](docs/diseno/06-npc.md) | Trabajadores, estados de ánimo, ingeniería social, café y rutina de la oficina |
| [07 · Combate y minijuegos](docs/diseno/07-combate-y-minijuegos.md) | Hackeo realista, engaño físico y minijuegos (ajedrez contra Mr. Hash) |

## Licencia

Será open source (D-24, licencia libre). Falta elegir cuál (P-3, licencia concreta, en
[`docs/decisiones.md`](docs/decisiones.md)).
