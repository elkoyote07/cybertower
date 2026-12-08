# 02 · Run y progresión

> Convención de estos documentos: **[Base]** marca lo que forma parte del concepto
> original y está decidido. **[Propuesta]** marca ideas para discutir; no se implementan
> sin pasar a [`decisiones.md`](../decisiones.md).

## Partida y run

**[Base]** Una **partida** contiene **varias runs** (D-42, stats por partida). La run es
el intento dentro del edificio; la partida es la serie de runs con un mismo personaje.

Cuándo empieza y termina una partida, y qué persiste dentro de ella y entre partidas
(monero, aprendizaje de la IA, secuelas), está abierto en P-27 (límites de la partida).

**[Propuesta]** Un reparto para discutir:

| Qué | Dura | Motivo |
|---|---|---|
| Datos, mejoras de run | Una run | D-2 (datos por run) |
| Stats del personaje | Una partida | D-42 (stats por partida) |
| Secuelas | Según su tipo, dentro de la partida | D-41 (duración por tipo) |
| Monero y mejoras permanentes | Entre runs; ¿también entre partidas? | D-3 (monero persistente) |
| Aprendizaje de la IA | ¿Por partida o para siempre? | D-28 (IA que aprende) |

Y una partida podría terminar al ganar (ver «Cómo se gana» y P-21, qué pasa al ganar).

## Stats del personaje

**[Base]** El personaje tiene una serie de **stats**, que se generan **al azar al empezar
cada partida** (D-42, stats por partida). Cada partida se juega con un hacker distinto.

Qué stats hay y en qué influyen está abierto en P-26 (stats del personaje).

**[Propuesta]** Stats iniciales, pensados para que cada uno favorezca una forma de jugar
y para que las secuelas de la cárcel (D-38, cárcel y secuelas) tengan sobre qué actuar:

| Stat | Influye en | Secuela que lo baja |
|---|---|---|
| **Técnica** | Dificultad de los minijuegos, ayuda que necesita de la IA asistente | — |
| **Labia** | Engaño e ingeniería social | Falta de confianza |
| **Sigilo** | Ruido al moverse y al hackear; tiempo que tardan en verte | Paranoia |
| **Forma física** | Velocidad, violencia física, huir | Lesión física |
| **Aguante** | Cuánto rinde el café, cuánto aguantas sin la sustancia | Adicción, insomnio |

Con stats al azar, el pilar 4 (cada run es distinta) se extiende a la partida: un hacker
con mucha labia y poca técnica juega a base de ingeniería social y contactos; uno con
mucha técnica y poca labia, desde la red.

## Bucle de una run

**[Base]**

1. El jugador entra en el edificio **sin ningún objeto** (salvo lo que le dé la
   progresión permanente).
2. Explora pisos en las dos dimensiones y obtiene **datos**.
3. Vende los datos en el **mercado negro** y compra mejoras para esa run.
4. Sube pisos: cuanto más alto, proyectos más complejos y más datos.
5. La run termina al **agotarse el tiempo**, al **ser atrapado** por la IA de
   seguridad o al **ganar**. No hay salida voluntaria (D-25, fin de run).
6. Si pierdes, por el motivo que sea, te **arrestan** (D-40, arresto siempre): pierdes
   todo lo de la run salvo el **monero** acumulado. Si además usaste la violencia, vas a
   la cárcel (ver «Arresto y cárcel» más abajo).

```
  entrar ──► explorar piso ──► obtener datos ──► vender / comprar mejoras
                ▲                                         │
                └──────────── subir de piso ◄─────────────┘
                                   │
            fin: tiempo agotado · arrestado  ──►  monero conservado
```

## Arresto y cárcel

**[Base]** Perder la run, sea porque se agota el tiempo o porque te atrapan, termina
siempre en arresto (D-40, arresto siempre). Hay dos desenlaces, según si el jugador ha
usado la violencia física (D-37, violencia permitida) durante la run (D-38, cárcel y
secuelas):

| Desenlace | Cuándo | Lore | Consecuencia |
|---|---|---|---|
| **Arresto** | Pierde sin haber usado la violencia | Lo liberan por falta de pruebas, pero «todos sus bienes han sido requisados» | Pierde todo lo de la run salvo el monero (D-25, fin de run) |
| **Cárcel** | Pierde habiendo usado la violencia | Lo encarcelan | Lo mismo, y además empieza la siguiente run con una **secuela** al azar |

El lore del arresto explica por qué se pierde todo menos el monero: la policía requisa
lo que lleva encima, pero no encuentra el monero.


### Secuelas de la cárcel

**[Base]** Las malas experiencias en la cárcel dejan un efecto negativo (*debuff*) al
azar. Ejemplos fijados:

| Secuela | Efecto |
|---|---|
| **Adicción** | Hay que consumir algún elemento durante las próximas runs. El jugador elige entre el efecto negativo de la abstinencia o el de la sustancia |
| **Falta de confianza** | Menor capacidad de engaño |
| **Lesión física** | Lentitud |

**[Base]** **La duración depende del tipo de secuela** (D-41, duración por tipo). La
duración concreta de cada una, y si se acumulan, está por decidir (P-25, duración de las
secuelas).

**[Base]** (D-39, añadidos aceptados):

- La sustancia de la adicción se consigue dentro del edificio (la máquina de café, el
  cajón de un directivo, un camello en el aparcamiento), lo que obliga a desviarse y
  gastar tiempo. Una adicción al café sería la versión más fiel a la sátira.
- Se puede quitar una secuela con monero (rehabilitación, fisioterapeuta, terapeuta), de
  modo que compita con las mejoras permanentes.
- Más secuelas posibles: paranoia (ves guardias que no existen), insomnio (el café rinde
  menos), mala fama (los contactos de la dark web cobran más).

## Cómo se gana

**[Base]** Hay varias formas de ganar (D-27, formas de ganar):

| Victoria | Qué hay que hacer | Encaja con |
|---|---|---|
| **Domain admin de la matriz** | Conseguir el máximo privilegio en el dominio de la empresa matriz | La vía técnica: escalar hasta arriba en la dimensión virtual |
| **Fichaje por un grupo de hackers** | Que te contrate un grupo de hackers famoso | La vía de la reputación |
| **CTO de la empresa** | Que te nombren CTO, lo que **sólo** se consigue extorsionando al CTO actual | La vía de la sátira: el intruso acaba dirigiendo la tecnología de la empresa |

Qué es la empresa matriz respecto de la torre está abierto en P-20 (qué es la matriz).
Qué recompensa da cada victoria y qué pasa después, en P-21 (qué pasa al ganar).

**[Propuesta]** Cómo podría conseguirse cada una:

- **Domain admin**: la más directa. Exige llegar a los departamentos de Sistemas o
  Dirección, donde la alarma es global (D-33, alarma por departamento).
- **Grupo de hackers**: por reputación. Hacer cosas vistosas (filtrar algo gordo,
  completar golpes concretos sin que te pillen) atrae la atención del grupo, que contacta
  por la dark web con una prueba final. El grupo debe ser **ficticio**, inventado para el
  juego, no un grupo real.
- **CTO**: reunir material comprometedor sobre el CTO en las dos dimensiones (correos,
  documentos, conversaciones escuchadas) y llegar hasta él. Mezcla ingeniería social,
  investigación y acceso a Dirección.

## Recursos

| Recurso | Ámbito | Cómo se obtiene | Para qué sirve |
|---|---|---|---|
| **Datos** | Sólo la run | **[Base]** Extrayéndolos de máquinas, servidores, documentos y personas | **[Base]** Comprar mejoras en el mercado negro durante la run |
| **Monero** | Persistente | Abierto (ver P-8, cómo se gana monero). D-25 (fin de run) da a entender que se acumula durante la run | **[Base]** Comprar mejoras permanentes que se aplican al empezar cada run |

**[Propuesta]** Opciones para P-8 (cómo se gana monero), no excluyentes:

- Conversión de datos a monero al terminar la run, con penalización si te capturan.
- Conversión manual durante la run en puntos concretos (un terminal del mercado negro),
  que obliga a elegir entre gastar ahora o guardar para siempre.
- Objetivos de alto valor (proyectos secretos de pisos altos) que pagan directamente en
  monero.

**[Propuesta]** El valor de los datos crece con el piso y con la sensibilidad del
proyecto: un piso alto debería valer lo que varios bajos, para que los saltos grandes
compensen el riesgo (pilar 2, escalar es arriesgar).

## Tiempo límite

**[Base]** Cada run tiene un tiempo límite (D-7, tiempo límite). El tiempo corre en
**tiempo real acelerado: un minuto real es una hora de juego** (D-16, tiempo acelerado).
Es un valor provisional que hay que ajustar probando.

Abierto en P-9 (duración y ampliación del tiempo): cuánto dura una run y si el tiempo se
puede ampliar.

**[Propuesta]** Con esa escala, una jornada laboral de 8 horas dura 8 minutos reales.
Que la run coincida con una jornada (de la llegada al cierre del edificio) daría un
reloj que se entiende sin explicarlo y encaja con la rutina de los NPC (ver
[`06-npc.md`](06-npc.md)).

**[Propuesta]** Que el tiempo y la IA de defensa estén ligados: al acercarse el final,
la IA gana capacidades (ver [`05-ia-defensa.md`](05-ia-defensa.md)), de modo que el
reloj no sea sólo una cuenta atrás sino una escalada de amenaza.

## Mejoras

### Durante la run (con datos)

**[Base]** Se compran con datos en el mercado negro y otorgan "nuevas capacidades".

**[Propuesta]** Categorías iniciales para empezar a pensar contenido:

| Categoría | Dimensión | Ejemplos |
|---|---|---|
| Exploits | Virtual | Escalada local, movimiento lateral, romper un tipo de cifrado |
| Herramientas físicas | Física | Clonador de tarjetas, ganzúa electrónica, inhibidor |
| Sigilo | Ambas | Borrar logs, disfraz, reducir ruido al moverse |
| Movilidad | Física | Acceso a conductos, llamar ascensores de servicio |
| Información | Ambas | Mapa del piso, ver la posición de la IA, leer la red sin conectarse |

### Café

**[Base]** Tomar café da mejoras temporales (D-13, café como *boost*). Se toma en las
salas de descanso (ver [`06-npc.md`](06-npc.md)).

**[Propuesta]**: cada café cuesta tiempo de juego, de modo que el *boost* compite con el
reloj; y tomarlo junto a un NPC es también una ocasión de ingeniería social.

### Contactos de la dark web

**[Base]** Se puede pagar a contactos de la dark web para que te consigan accesos o te
ayuden a escribir comandos (D-15, contactos de la dark web). Detalle en
[`04-dimensiones.md`](04-dimensiones.md). Con qué se pagan está abierto en P-18
(funcionamiento de los contactos).

### Permanentes (con monero)

**[Base]** Se compran con monero y permiten empezar las runs con ventajas.

**[Propuesta]** Siguiendo el pilar 4 (cada run es distinta), que amplíen opciones más
que poder: desbloquear mejoras nuevas en el pool del mercado negro, elegir un "kit" de
salida entre varios, empezar con un contacto dentro del edificio, etc.
