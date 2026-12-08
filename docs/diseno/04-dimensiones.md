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

Cómo se representa visualmente y cómo se juega (en tiempo real, por turnos, como puzle…)
está abierto (ver P-11, jugabilidad de la dimensión virtual).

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
