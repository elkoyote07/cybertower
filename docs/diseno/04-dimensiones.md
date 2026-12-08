# 04 · Dimensiones

> **[Base]** = concepto original, decidido. **[Propuesta]** = para discutir.

**[Base]** El juego tiene dos dimensiones paralelas e interconectadas. El jugador se
mueve en la física y "se conecta" a la virtual.

## Dimensión física

**[Base]** Donde el jugador se mueve. Contiene:

- Puertas y ascensores.
- Terminales físicos y servidores.
- Conexiones Wi‑Fi, routers y otros dispositivos de red.
- Documentos.
- Personas con las que se puede hablar.

**[Propuesta]** Interacciones mínimas para un primer prototipo:

| Elemento | Interacción | Puede dar |
|---|---|---|
| Puerta | Abrir con tarjeta, forzar, esperar a que alguien pase | Acceso a otra sala |
| Terminal / ordenador | Conectarse (entra en la dimensión virtual) | Punto de entrada a la red |
| Servidor | Conexión directa, más privilegiada que un terminal | Entrada a segmentos protegidos |
| Wi‑Fi / router | Conectarse desde cerca, sin terminal | Entrada a la red con menos privilegios |
| Documento | Leer | Contraseñas, pistas, datos |
| Persona | Hablar (ingeniería social) | Información, que te abra una puerta, distracción |

## Dimensión virtual

**[Base]** Donde el jugador navega por la red: obtiene elevaciones de privilegios y
accede a aparatos conectados en distintos segmentos.

**[Propuesta]** Modelo de la red como un grafo:

- **Nodos**: dispositivos (ordenadores, servidores, cámaras, cerraduras, ascensores,
  impresoras…). Cada nodo tiene un **nivel de privilegio** que el jugador ha conseguido
  en él (ninguno → usuario → administrador).
- **Segmentos**: grupos de nodos aislados entre sí. Pasar de uno a otro requiere un nodo
  puente o una capacidad concreta.
- **Acciones** sobre un nodo: explorar, escalar privilegios, extraer datos, controlar el
  dispositivo, saltar a un nodo vecino.

El hackeo sigue los pasos de uno real, algo simplificado (D-34, combate virtual
realista), y las acciones más lentas o complejas, como crackear, se resuelven con
minijuegos (D-36, minijuegos). Detalle en
[`07-combate-y-minijuegos.md`](07-combate-y-minijuegos.md).

### Comandos reales e IA asistente

**[Base]** Los comandos y herramientas de la dimensión virtual son **reales** (los de
pentesting de verdad: escaneo, enumeración, explotación, escalada). Para que el jugador
no tenga que saber de pentesting, el personaje lleva una **IA asistente** que se los
facilita (D-14, comandos reales).

Cómo se ve la terminal en primera persona, y cuánto teclea el jugador frente a cuánto
hace la IA asistente, está abierto en P-11 (interfaz de la dimensión virtual).

**[Propuesta]** Varios niveles de ayuda, para que tanto un jugador novato como uno que
sepa de pentesting disfruten:

| Nivel | Qué hace el jugador | Qué hace la IA asistente |
|---|---|---|
| Guiado | Elige una intención («buscar puertos abiertos») | Escribe y ejecuta el comando real, y lo muestra |
| Asistido | Escribe el comando | Autocompleta y corrige |
| Manual | Lo escribe todo | Nada; quizá con un premio por hacerlo sin ayuda |

Al ser comandos reales, el juego sólo necesita **simular su salida** de forma creíble a
partir del estado de la red generada; no se ejecuta nada de verdad en la máquina del
jugador.

**[Propuesta]** La IA asistente encaja con la sátira (D-11, sátira corporativa): hacer
pentesting sin entender lo que se lanza es justo lo que el juego critica. Puede que la IA
asistente tenga sus límites, o sus propios comentarios.

### Contactos de la dark web

**[Base]** Se puede pagar a contactos de la dark web para que te consigan accesos o te
ayuden a escribir comandos. Los que te ayudan con comandos se burlan de que necesites
ayuda para lo básico del pentesting y te llaman «script kiddie» o «wilson» (D-15,
contactos de la dark web).

Con qué se pagan (datos o monero) y si son de la run o permanentes está abierto en P-18
(funcionamiento de los contactos).

**[Propuesta]** Dos tipos de contacto:

| Tipo | Qué hace | Ejemplo |
|---|---|---|
| Proveedor | Vende accesos: credenciales, una tarjeta, una vulnerabilidad ya encontrada | «Te paso la contraseña del wifi de la planta 30. No preguntes.» |
| Mentor borde | Te escribe o te explica el comando que no sabes hacer, y se ríe de ti | «¿En serio necesitas que te escriba un nmap, wilson?» |

**[Propuesta]** ¿Qué pasa con el cuerpo físico mientras se está conectado? Si queda
expuesto, conectarse es en sí una decisión de riesgo (pilar 3, el reloj y el cazador).
Abierto en P-12 (cuerpo durante la conexión).

## Puentes entre dimensiones

Es el corazón del diseño (pilar 1, dos dimensiones, un solo problema). Un **puente** es
cualquier efecto de una dimensión sobre la otra.

**[Base]** Ejemplo canónico: conectarse a un ordenador → escalar privilegios → obtener
una tarjeta de acceso al piso 55 → tomar el ascensor físico → subir decenas de pisos.

**[Propuesta]** Catálogo inicial de puentes, en ambos sentidos:

| De → a | Puente | Ejemplo |
|---|---|---|
| Virtual → física | Credenciales | Emitir una tarjeta de acceso a un piso |
| Virtual → física | Control de dispositivos | Abrir una cerradura, apagar una cámara, llamar un ascensor |
| Virtual → física | Información | Ver dónde está la IA o la plantilla del piso por las cámaras |
| Virtual → física | Distracción | Disparar una alarma de incendios en otra planta |
| Física → virtual | Acceso | Llegar en persona a un servidor aislado de la red |
| Física → virtual | Credenciales | Contraseña leída en un pósit; tarjeta robada a una persona |
| Física → virtual | Proximidad | Conectarse a un Wi‑Fi que sólo llega a ciertas salas |
| Física → virtual | Ingeniería social | Convencer a un empleado para que te dé acceso |

Recomendación para quien diseñe contenido: **cada nuevo elemento debería tener al menos
un puente**. Si algo sólo existe en una dimensión, preguntarse si podría tener reflejo en
la otra.
