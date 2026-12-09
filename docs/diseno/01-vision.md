# 01 · Visión

## Pitch

Eres un hacker dentro de una torre corporativa gigantesca. Tienes poco tiempo, ningún
equipo y una IA de defensa que ya sabe que estás dentro. Cada piso que subes da acceso a
proyectos más sensibles y a datos más valiosos, que vendes en el mercado negro para
comprar herramientas sobre la marcha. Lo que te llevas en monero sobrevive a la run; todo
lo demás, no.

## La fantasía del jugador

**Escalada de privilegios, en sentido literal y figurado.** Subir en la red (de usuario a
administrador) y subir en el edificio (del piso 3 al 55) son la misma acción vista desde
dos lados. El momento que define el juego:

> Te cuelas en un ordenador del piso 12, escalas a administrador, te emites una tarjeta
> de acceso al piso 55 y corres al ascensor antes de que la IA de defensa revoque la
> credencial. Has subido 43 pisos de golpe.

Y la run se gana de tres formas (D-27, formas de ganar): con el *domain admin* de la
empresa matriz, con el fichaje por un grupo de hackers famoso o con el puesto de CTO,
extorsionando al que hay. Detalle en [`02-run-y-progresion.md`](02-run-y-progresion.md).

## Pilares

Cada propuesta de diseño debería poder justificarse con al menos uno de estos pilares. Si
contradice alguno, hay que discutirla antes (ver [`CONTRIBUTING.md`](../../CONTRIBUTING.md)).

1. **Dos dimensiones, un solo problema.** La física y la virtual no son minijuegos
   separados: cada obstáculo de una debería poder resolverse, o al menos facilitarse,
   desde la otra.
2. **Escalar es arriesgar.** Cuanto más alto, más recompensa y más presión. Los atajos
   grandes (saltar decenas de pisos) existen, pero se pagan con exposición.
3. **El reloj y el cazador.** El tiempo límite y la IA de defensa empujan a decidir rápido
   y a no quedarse en un piso más de la cuenta.
4. **Cada run es distinta.** Edificio generado, nombres al azar, mejoras al azar, rutas
   diferentes. La progresión permanente da opciones, no poder bruto. Y la IA de seguridad
   aprende de tus costumbres (D-28, IA que aprende): repetir tácticas se paga.
5. **Hacking real, accesible.** Los comandos y herramientas son reales (D-14, comandos
   reales) y el hackeo sigue los pasos de uno de verdad, algo simplificado (D-34,
   combate virtual realista). La IA asistente y los minijuegos (D-36, minijuegos) quitan
   lo tedioso. Quien sepa del tema reconocerá todo; quien no, aprenderá algo.
6. **La oficina es el chiste.** Todo el mundo vive en su rutina absurda mientras tú
   desmontas la empresa por dentro. La sátira no es decoración: la rutina de la oficina
   abre huecos que el jugador aprovecha.

## Tono

**Sátira corporativa** (D-11, sátira corporativa). Una crítica al mundo de la empresa
desde el punto de vista de un hacker:

- **La vida de oficina**: charlas irrelevantes, normas absurdas del convenio, pausas de
  café, directivos descuidados. Detalle en [`06-npc.md`](06-npc.md).
- **El pentesting corporativo de pacotilla**: auditorías que consisten en lanzar
  herramientas automáticas sin entender lo que hacen ni preocuparse por la calidad. El
  juego se ríe de eso, y también del propio jugador cuando hace lo mismo: los contactos
  de la dark web lo llaman «script kiddie» o «wilson» si necesita ayuda para lo básico
  (D-15, contactos de la dark web).
- **Un solo personaje serio**: la IA de seguridad (D-26, IA seria). Es lo único en el
  edificio que entiende lo que está pasando y actúa con lógica. El contraste con todo lo
  demás es parte del humor y de la tensión.

## Estilo visual

Primera persona (D-22, primera persona) en Godot 4 (D-21, motor). Escenarios en 3D con
personajes en 2D, sprites o animaciones tipo gif, de aspecto indie (D-23, estilo visual).
Referencias de estilo: Paper Mario, Hotel Dusk.

## Lo que no es

- No es un juego de máxima seguridad: es una oficina, con pocos guardias (D-17,
  seguridad mínima). La amenaza es la IA, no un ejército.
- No es un juego de pelear: el combate físico es engaño (D-35, combate por engaño) y el
  virtual es hackeo. Detalle en [`07-combate-y-minijuegos.md`](07-combate-y-minijuegos.md).
- No es un juego de un solo edificio fijo: la torre se genera en cada run.
