# 02 · Run y progresión

> Convención de estos documentos: **[Base]** marca lo que forma parte del concepto
> original y está decidido. **[Propuesta]** marca ideas para discutir; no se implementan
> sin pasar a [`decisiones.md`](../decisiones.md).

## Bucle de una run

**[Base]**

1. El jugador entra en el edificio **sin ningún objeto** (salvo lo que le dé la
   progresión permanente).
2. Explora pisos en las dos dimensiones y obtiene **datos**.
3. Vende los datos en el **mercado negro** y compra mejoras para esa run.
4. Sube pisos: cuanto más alto, proyectos más complejos y más datos.
5. La run termina al **agotarse el tiempo**, al **ser atrapado** por la IA de defensa o
   al **salir** por voluntad propia (ver P-7, condiciones de fin de run).
6. Lo conseguido en **monero** se conserva; el resto se pierde.

```
  entrar ──► explorar piso ──► obtener datos ──► vender / comprar mejoras
                ▲                                         │
                └──────────── subir de piso ◄─────────────┘
                                   │
            fin: tiempo agotado · capturado · salida  ──►  monero conservado
```

## Recursos

| Recurso | Ámbito | Cómo se obtiene | Para qué sirve |
|---|---|---|---|
| **Datos** | Sólo la run | **[Base]** Extrayéndolos de máquinas, servidores, documentos y personas | **[Base]** Comprar mejoras en el mercado negro durante la run |
| **Monero** | Persistente | Abierto (ver P-8, cómo se gana monero) | **[Base]** Comprar mejoras permanentes que se aplican al empezar cada run |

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

**[Base]** Cada run tiene un tiempo límite.

Abierto (ver P-9, naturaleza del tiempo): ¿tiempo real, o un reloj de juego que avanza
con las acciones? ¿Es un temporizador fijo, o el tiempo restante es en sí un recurso que
se puede ampliar?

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

### Permanentes (con monero)

**[Base]** Se compran con monero y permiten empezar las runs con ventajas.

**[Propuesta]** Siguiendo el pilar 4 (cada run es distinta), que amplíen opciones más
que poder: desbloquear mejoras nuevas en el pool del mercado negro, elegir un "kit" de
salida entre varios, empezar con un contacto dentro del edificio, etc.
