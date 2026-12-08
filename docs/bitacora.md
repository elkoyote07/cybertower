# Bitácora

Qué se ha hecho, cuándo y por qué. Las entradas más recientes van arriba. Una entrada por
sesión de trabajo relevante; los detalles van en los commits y en los issues.

## 2026-12-08 · Cuarta ronda: combate y minijuegos

- Registradas D-34 (combate virtual realista), D-35 (combate físico por engaño) y D-36
  (minijuegos, con el ajedrez contra Mr. Hash para todo crackeo).
- Nueva ficha `docs/diseno/07-combate-y-minijuegos.md`.
- P-15 pasa a ser sólo «violencia física». Abiertas P-23 (perder un minijuego) y P-24
  (catálogo de minijuegos). Anotado en P-3 (licencia) que un motor de ajedrez GPL
  obligaría a licenciar el juego como GPL.

## 2026-12-08 · Tercera ronda de decisiones

- Registradas D-27 a D-33: tres formas de ganar (*domain admin* de la matriz, fichaje
  por un grupo de hackers, CTO por extorsión), IA que aprende entre runs, nombres
  aleatorios, escenarios generados más adelante con colocación lógica y justa, NPC que
  detienen frente a NPC que avisan, alarmas virtuales y alarma física por departamento.
- Cerrada P-14 (alcance de la alerta); P-10 (último piso) y P-13 (guardias), en parte.
  Abiertas P-19 (cruces de alarmas), P-20 (qué es la matriz), P-21 (qué pasa al ganar) y
  P-22 (alcance del aprendizaje).
- Los «tramos» propuestos pasan a llamarse **departamentos**.
- **Siguiente paso:** P-19 (cruces de alarmas), la casuística más gorda que queda.

## 2026-12-08 · Segunda ronda de decisiones

- Registradas D-11 a D-26: tono de sátira corporativa, vida de oficina, café, comandos
  reales con IA asistente, contactos de la dark web, tiempo acelerado (un minuto, una
  hora), seguridad mínima, NPC con estados de ánimo e ingeniería social, Godot 4, primera
  persona, estilo 3D con personajes 2D, licencia libre, fin de run por tiempo o arresto e
  IA de seguridad como único personaje serio.
- Cerradas P-1 (motor), P-2 (perspectiva), P-6 (tono) y P-7 (fin de run); abiertas P-16
  (tiempo frente a arresto), P-17 (puntos de ingeniería social) y P-18 (funcionamiento de
  los contactos).
- Nueva ficha `docs/diseno/06-npc.md` (NPC y vida de oficina).
- **Siguiente paso:** resto de preguntas abiertas; elegir licencia concreta (P-3).

## 2026-12-08 · Documentación base de diseño

- Escrito el concepto del juego en `docs/diseno/` (visión, run y progresión, edificio,
  dimensiones, IA de defensa).
- Registradas las decisiones del concepto original (D-1 a D-10, de roguelite a proyecto
  open source) y las preguntas abiertas (P-1 a P-15, de motor a combate) en
  `docs/decisiones.md`.
- Añadidos glosario, guía de contribución y `CLAUDE.md` para sesiones con asistentes.
- **Siguiente paso:** cerrar las preguntas técnicas, sobre todo P-1 (motor), P-2
  (perspectiva) y P-3 (licencia), que bloquean el primer prototipo.
