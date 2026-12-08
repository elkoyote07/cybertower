# 03 · El edificio

> **[Base]** = decidido (ver [`decisiones.md`](../decisiones.md)). **[Propuesta]** = para
> discutir.

## Planteamiento

**[Base]** Una torre de oficinas tremendamente grande, con muchísimos pisos (D-5, torre
muy alta). Subir significa acceder a proyectos más complejos de la organización y, por
tanto, a más recursos (D-6, subir es más recompensa).

## Departamentos

**[Base]** Los pisos se agrupan en **departamentos**: un departamento es una colección de
pisos. Es también la unidad de alcance de la alarma física (D-33, alarma por
departamento; ver [`05-ia-defensa.md`](05-ia-defensa.md)).

**[Propuesta]** Departamentos de ejemplo, de abajo arriba:

| Departamento | Contenido | Alarma |
|---|---|---|
| Vestíbulo y servicios | Recepción, atención al público, almacenes, limpieza | Regional |
| Administración | Contabilidad, RR. HH., puestos abiertos | Regional |
| Comercial y marketing | Salas de reuniones, presentaciones, mucha charla | Regional |
| Ingeniería e I+D | Laboratorios, servidores de proyecto | Regional |
| Sistemas y SOC | CPD, centro de operaciones de seguridad | Global o persistente |
| Dirección | Despachos, salas de juntas, el CTO | Global o persistente |

Qué departamentos hacen que la alarma pase a global o persistente se fija al diseñar cada
uno (D-33, alarma por departamento). El número total de pisos y si hay un último piso
siguen abiertos (P-10, último piso).

## Generación

**[Base]** Los escenarios **se autogenerarán en iteraciones posteriores** (D-30,
generación posterior). Las primeras versiones pueden usar pisos hechos a mano.

**[Base]** Los nombres de los elementos se generan al azar (D-29, nombres aleatorios):
la empresa, los NPC, los equipos, los servidores, los proyectos.

**[Base]** Los elementos tecnológicos se colocan **con lógica según su uso**: las tomas
RJ45 donde hay puestos de trabajo, los puntos de acceso Wi‑Fi en el techo de las zonas
abiertas, los servidores en salas técnicas. Y a la vez la colocación tiene que ser
**justa para el jugador** (D-30, generación posterior).

**[Propuesta]** Reglas que debería cumplir cualquier generador:

1. **Siempre hay una ruta posible** hacia arriba desde cada piso, aunque sea difícil.
2. **Coherencia física y virtual**: si en la red hay una impresora en el segmento de
   contabilidad, en la planta de contabilidad hay una impresora. Las dos dimensiones se
   generan juntas, a partir del mismo modelo.
3. **Lógica de uso** antes que azar: primero se decide qué es cada sala (despacho, sala de
   reuniones, office, sala técnica) y de ahí sale qué equipos tiene y dónde.
4. **Justicia**: ningún objetivo imprescindible queda inalcanzable, ni a la vista de un
   guardia sin forma de evitarlo.
5. **Semilla reproducible** (*seed*): la misma semilla genera la misma torre, para
   depurar, compartir runs y hacer pruebas automáticas.

## Acceso entre pisos

**[Base]** Los pisos se recorren físicamente (puertas, ascensores). Una tarjeta de acceso
obtenida en la dimensión virtual puede permitir subir muchísimos pisos de una vez (D-9,
saltos de muchos pisos).

**[Propuesta]** Medios de movimiento vertical:

| Medio | Alcance | Requisito | Riesgo |
|---|---|---|---|
| Escaleras | ±1 piso | Puertas de escalera (pueden estar cerradas) | Lento |
| Ascensor general | Departamento actual | Tarjeta del departamento | Cámaras, gente |
| Ascensor con tarjeta | Piso concreto, puede ser lejano | Tarjeta de ese piso | La credencial puede ser revocada por la IA |
| Ascensor de servicio / montacargas | Pisos técnicos | Acceso de mantenimiento | — |
| Conductos | ±1 piso | Mejora de movilidad | Ruido |
