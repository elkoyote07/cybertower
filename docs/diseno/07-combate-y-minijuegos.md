# 07 · Combate y minijuegos

> **[Base]** = decidido (ver [`decisiones.md`](../decisiones.md)). **[Propuesta]** = para
> discutir.

En Cybertower «combate» no significa pelear. Es la forma de superar a un sistema (en la
dimensión virtual) o a una persona (en la física).

## Combate virtual

**[Base]** Sigue las líneas de un **hackeo típico, algo simplificado**. La idea es que el
juego transmita conocimiento técnico y sea realista (D-34, combate virtual realista). El
detalle está por definir (P-11, interfaz de la dimensión virtual).

**[Propuesta]** Fases de un hackeo que el juego puede reproducir, de forma reconocible
para quien sepa de pentesting:

| Fase | Qué hace el jugador | Comandos reales de ejemplo |
|---|---|---|
| Reconocimiento | Descubrir qué hay en la red | `nmap`, `arp-scan` |
| Enumeración | Ver servicios, usuarios, recursos compartidos | `enum4linux`, `smbclient`, `ldapsearch` |
| Acceso inicial | Entrar en una máquina | Credenciales robadas, un exploit conocido |
| Escalada | De usuario a administrador | `sudo -l`, binarios SUID, servicios mal configurados |
| Movimiento lateral | Saltar a otras máquinas y segmentos | `ssh`, *pass-the-hash* |
| Persistencia y extracción | Quedarse y sacar los datos | C2, exfiltración |

La simplificación debería estar en **cuánto hay que teclear y esperar**, no en **qué
pasa**: los pasos y su orden son los reales, y la IA asistente (D-14, comandos reales) y
los minijuegos ahorran lo tedioso.

## Combate físico

**[Base]** Se basa **principalmente en el engaño** (D-35, combate físico por engaño): el
hacker engaña, distrae, se hace pasar por otro y se esconde.

**[Propuesta]** Herramientas del engaño, que enlazan con la ingeniería social de
[`06-npc.md`](06-npc.md):

- **Suplantar**: el técnico de la impresora, el becario nuevo, el de la otra planta.
- **Distraer**: una alarma de incendios en otro piso, una llamada al móvil del guardia,
  un café derramado.
- **Aprovechar la rutina**: pasar mientras todos están en la reunión o comiendo.
- **Esconderse**: en el baño, en el office, detrás de la planta de plástico.

### Violencia física

**[Base]** El jugador **puede usar la violencia física** (D-37, violencia permitida).
Tiene un precio: si ha usado la violencia y pierde la run, no sólo lo arrestan, sino que
**lo encarcelan**, y empieza la siguiente run con una secuela (D-38, cárcel y secuelas).
Detalle en [`02-run-y-progresion.md`](02-run-y-progresion.md#arresto-y-cárcel).

**[Base]** (D-39, añadidos aceptados):

- La violencia es la opción **rápida y ruidosa**: resuelve el momento, pero un NPC
  agredido o que lo vea da la alarma casi seguro, sea cual sea su estado de ánimo
  (D-18, estados de ánimo).
- Se le aplica la misma sátira que al resto: el hacker no es un luchador y se nota.

**Las mecánicas de la violencia están por definir** (P-15, mecánicas de la violencia):
qué cuenta como violencia (un empujón, dejar a alguien inconsciente) y cómo se juega el
cuerpo a cuerpo en primera persona.

## Minijuegos

**[Base]** Hay minijuegos. Sirven para **convertir acciones de hacking muy complejas o
muy lentas en algo ameno** para el jugador (D-36, minijuegos).

### Ejemplo de referencia: crackear la contraseña de un Wi‑Fi

**[Base]**

1. El jugador quiere la contraseña de un Wi‑Fi.
2. Primero tiene que **capturar el 4-way handshake** (el intercambio de claves cuando un
   dispositivo se conecta a la red).
3. Después tiene que **crackearlo**.
4. **Todo reto de crackeo** abre una **partida de ajedrez contra «Mr. Hash»**. Hay que
   **ganarla** para obtener el crack.

**[Propuesta]** Detalles para discutir:

- **La dificultad de Mr. Hash depende de la contraseña**: una contraseña de diccionario
  hace que juegue como un principiante; una larga y aleatoria, como un maestro. Así el
  jugador aprende sin que se lo expliquen que las contraseñas débiles caen antes.
- **Mejoras que ayudan**: un buen diccionario o una GPU comprada en el mercado negro dan
  ventaja en la partida (empezar con una pieza de más, deshacer una jugada, ver la mejor
  jugada una vez).
- **La partida consume tiempo de juego**, como lo consumiría el crackeo de verdad.
- **Mr. Hash tiene personalidad**: un personaje burlón, más del lado de la sátira que de
  la IA de seguridad.
- **Paso previo realista**: para capturar el handshake hace falta que un dispositivo se
  conecte. El jugador puede esperar a que alguien llegue, o forzar una reconexión
  (desautenticación), lo que hace más ruido.

Qué pasa si se pierde la partida está abierto en P-23 (perder un minijuego).

### Motor de ajedrez

**[Propuesta]** Mr. Hash necesita un motor de ajedrez con dificultad ajustable. Si se usa
uno existente, su licencia condiciona la del juego: Stockfish, por ejemplo, es GPLv3, y
obligaría a que el juego también lo fuera. Hay que tenerlo en cuenta al cerrar P-3
(licencia concreta).

### Otros minijuegos

**[Propuesta]** La regla del ajedrez sirve de modelo: **cada familia de acciones
técnicas tiene su propio minijuego**, siempre el mismo, para que el jugador lo reconozca.
Candidatos, sin decidir (P-24, catálogo de minijuegos):

| Acción técnica | Por qué necesita minijuego | Idea |
|---|---|---|
| Crackeo de hashes y contraseñas | Muy lento en la realidad | **Ajedrez contra Mr. Hash** (decidido) |
| Clonar una tarjeta de acceso (RFID) | Hay que estar cerca del dueño un rato | Seguir a alguien sin que se dé cuenta |
| Explotar un fallo de memoria | Muy técnico | Puzle de encajar piezas en la memoria |
| Esquivar una detección de la IA | Difícil de representar | Prueba de sigilo en el grafo de red |
| Ganarse la confianza de un NPC | Conversación larga | Diálogo con opciones (ver [`06-npc.md`](06-npc.md)) |
