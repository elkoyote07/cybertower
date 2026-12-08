# 05 · IA de defensa y alarmas

> **[Base]** = decidido (ver [`decisiones.md`](../decisiones.md)). **[Propuesta]** = para
> discutir.

## Planteamiento

**[Base]** Dentro del edificio hay una IA de defensa (también «IA de seguridad») que
intenta cazar al jugador. El jugador debe huir de ella a la vez que escala (D-8, IA de
defensa).

## Carácter

**[Base]** Es **el único personaje serio** del juego (D-26, IA seria): el único que
reacciona con lógica a lo que está pasando. En una oficina donde todo el mundo está a sus
cosas (el café, el coche nuevo, los hijos), la IA es la que de verdad se toma en serio la
intrusión.

**[Propuesta]**: su forma de hablar (avisos por megafonía, mensajes en las pantallas,
registros en la terminal) es seca, precisa y sin humor, en contraste con todo lo demás.
Que el resto de la empresa la ignore o la entorpezca («otra vez la alarma, seguro que es
un simulacro») es una fuente de humor y de huecos para el jugador.

## Aprendizaje entre runs

**[Base]** La IA **aprende de los patrones de comportamiento del jugador entre runs**
(D-28, IA que aprende). Cada vez es más difícil de burlar, y si el jugador usa siempre
las mismas tácticas puede **adelantarse** a algún paso.

Esto empuja al jugador a variar (pilar 4, cada run es distinta) y es, de paso, la
crítica al pentesting de manual: quien lanza siempre lo mismo acaba detectado.

Qué aprende exactamente, cómo se le muestra al jugador y si se puede reiniciar está
abierto en P-22 (alcance del aprendizaje).

**[Propuesta]** Un modelo sencillo para la primera versión, sin aprendizaje automático:

- Se registran las **tácticas** de cada run por categoría: vector de entrada (Wi‑Fi,
  RJ45, ingeniería social…), herramientas y comandos usados, ruta vertical (ascensor,
  escaleras), NPC manipulados, dominio o canal del C2.
- Cada táctica acumula **familiaridad** cuanto más se usa. La familiaridad baja poco a
  poco con las runs en que no se usa.
- Con familiaridad alta, la IA **se adelanta**: vigila antes ese vector, detecta antes
  esa herramienta, deja un *honeypot* donde el jugador suele entrar, revoca antes ese
  tipo de credencial.
- **Que se note**: la IA lo dice en su tono seco («Patrón reconocido: acceso inicial por
  red inalámbrica de invitados. Red deshabilitada.»). El jugador tiene que saber por qué
  le han pillado, para poder cambiar.

## Quién puede detenerte

**[Base]** D-31 (detener o avisar): no todos los NPC pueden detenerte.

| Tipo | Ejemplos | Qué hace al verte |
|---|---|---|
| **Pueden detenerte** | Guardias de seguridad, personal del SOC | Te detienen: arresto y fin de la run |
| **Avisan** | El resto de trabajadores | Avisan a uno de los que pueden detenerte, o no, según su estado de ánimo (D-18, estados de ánimo) |

Sigue habiendo pocos guardias: es una oficina, no una fortaleza (D-17, seguridad
mínima).

**[Propuesta]**: el aviso tarda (el trabajador tiene que llamar, encontrar a alguien,
explicarse). Ese margen es una ventana para huir o para convencer al trabajador de que no
lo haga. Si la IA dirige a los guardias o van por libre sigue abierto en P-13 (quién
manda a los guardias).

## Alarmas

Hay alarmas en las dos dimensiones, y se cruzan.

### Alarma física

**[Base]** Las da un NPC que te ve donde no debes (D-31, detener o avisar). Su alcance
es **regional**: afecta al **departamento** (una colección de pisos) donde salta. Al
llegar a ciertos departamentos importantes, la alarma pasa a ser **global o persistente
entre varios departamentos** (D-33, alarma por departamento).

**[Propuesta]**: con alarma regional, cambiar de departamento es una forma de escapar.
En los departamentos importantes ya no lo es, lo que encaja con el pilar 2 (escalar es
arriesgar).

### Alarma virtual

**[Base]** Saltan por **detección de patrones** en la red (D-32, alarmas virtuales). Por
ejemplo, que se detecte el dominio malicioso que el jugador usa para conectar con su C2.

**[Propuesta]** Otros ejemplos de detecciones:

- Escaneo de puertos ruidoso desde un equipo de usuario.
- Inicio de sesión de una cuenta fuera de su horario o desde un equipo que no es el suyo.
- Uso de una herramienta conocida de pentesting con su configuración por defecto (otra
  vez la crítica al pentesting automático).
- Extracción de muchos datos de golpe.
- Una tarjeta de acceso usada en un piso donde nadie esperaba a su dueño.

### Cruces entre alarmas

**[Base]** Las alarmas virtuales y físicas se cruzan, y la casuística está **por
definir a fondo** (P-19, cruces de alarmas).

**[Propuesta]** Punto de partida para esa discusión, en forma de matriz:

| Origen | Efecto en la otra dimensión |
|---|---|
| Virtual: se detecta actividad desde un equipo | Física: alguien del SOC o un guardia va a ese puesto |
| Virtual: se detecta una credencial robada | Física: se bloquea esa tarjeta en puertas y ascensores; se avisa al dueño |
| Virtual: se detecta el dominio del C2 | Virtual: se corta la conexión; física: se revisan los equipos que lo contactaron |
| Física: un NPC te ve en una zona restringida | Virtual: la IA vigila más los equipos de ese departamento |
| Física: alarma en un departamento | Virtual: se revocan las credenciales emitidas recientemente en él |
| Física: te ven conectado a un equipo ajeno | Virtual: la IA revisa la sesión de ese equipo |

## Nivel de alerta

**[Propuesta]** Un nivel de alerta por departamento (y global en los departamentos
importantes, según D-33, alarma por departamento) que sube con las acciones del jugador
y baja con el tiempo o con acciones de sigilo:

| Nivel | Comportamiento |
|---|---|
| Normal | Vigilancia rutinaria; el jugador no ha sido detectado |
| Sospecha | Investiga la zona o el nodo donde hubo actividad |
| Búsqueda | Sabe que hay un intruso; revisa credenciales y bloquea accesos |
| Caza | Conoce la posición aproximada; los guardias y el SOC persiguen activamente |

## Arresto

**[Base]** Si te atrapan, te **arrestan**: la run termina y pierdes todo lo conseguido en
ella salvo el monero acumulado (D-25, fin de run). Sólo pueden detenerte los guardias y
el personal del SOC (D-31, detener o avisar). Si has usado la violencia física durante la
run, además de arrestarte te encarcelan y arrastras una secuela a la siguiente (D-38,
cárcel y secuelas; ver [`02-run-y-progresion.md`](02-run-y-progresion.md#arresto-y-cárcel)).

**[Propuesta]**: el arresto ocurre siempre en la dimensión física. En la virtual, ser
detectado sube la alerta, corta la conexión o revoca credenciales, pero no acaba la run
por sí solo.

## Relación con el tiempo

**[Propuesta]** La IA se vuelve más capaz a medida que avanza el reloj de la run (ver
[`02-run-y-progresion.md`](02-run-y-progresion.md)), de forma que las runs largas sean
cada vez más tensas y no haya incentivo a quedarse indefinidamente en pisos bajos.
