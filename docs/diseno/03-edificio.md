# 03 · El edificio

> **[Base]** = concepto original, decidido. **[Propuesta]** = para discutir.

## Planteamiento

**[Base]** Una torre de oficinas tremendamente grande, con muchísimos pisos,
preferiblemente generados de forma procedimental. Subir significa acceder a proyectos más
complejos de la organización y, por tanto, a más recursos.

## Estructura vertical

**[Propuesta]** Agrupar los pisos en **tramos** (bandas de pisos con identidad propia)
para que la progresión se note y la generación tenga reglas por tramo:

| Tramo (ejemplo) | Contenido | Seguridad |
|---|---|---|
| Vestíbulo y bajos | Recepción, atención al público, almacenes | Baja; mucha gente |
| Oficinas generales | Departamentos administrativos, puestos abiertos | Media |
| Ingeniería e I+D | Laboratorios, salas de servidores de proyecto | Alta |
| Dirección | Despachos, salas de juntas | Alta; poca gente, mucho control |
| Núcleo | CPD principal, proyectos secretos | Máxima |

El número total de pisos, cuántos hay por tramo y si la run tiene un "piso final" están
abiertos (ver P-10, objetivo final de la run).

## Generación procedimental

**[Base]** Preferiblemente autogenerado.

**[Propuesta]** Qué debería generarse, de más a menos prioritario:

1. **Distribución del piso**: salas, pasillos, puertas, puntos de acceso.
2. **Red del piso**: qué dispositivos hay, en qué segmento está cada uno y cómo se
   conectan con otros pisos (ver [`04-dimensiones.md`](04-dimensiones.md)).
3. **Contenido**: documentos, personas, terminales, datos y su valor.
4. **Rutas verticales**: qué ascensores, escaleras y conductos llegan a qué pisos.

Requisito para cualquier generador: **siempre debe existir al menos una ruta posible**
hacia arriba desde cada piso, aunque sea difícil. Garantizarlo es responsabilidad del
generador, no del diseño manual.

**[Propuesta]** Generar la torre con una semilla (*seed*) reproducible, para poder
depurar, compartir runs y hacer pruebas automáticas.

## Acceso entre pisos

**[Base]** Los pisos se recorren físicamente (puertas, ascensores). Una tarjeta de acceso
obtenida en la dimensión virtual puede permitir subir muchísimos pisos de una vez.

**[Propuesta]** Medios de movimiento vertical:

| Medio | Alcance | Requisito | Riesgo |
|---|---|---|---|
| Escaleras | ±1 piso | Puertas de escalera (pueden estar cerradas) | Lento |
| Ascensor general | Tramo actual | Tarjeta del tramo | Cámaras, gente |
| Ascensor con tarjeta | Piso concreto, puede ser lejano | Tarjeta de ese piso | La credencial puede ser revocada por la IA |
| Ascensor de servicio / montacargas | Pisos técnicos | Acceso de mantenimiento | — |
| Conductos | ±1 piso | Mejora de movilidad | Ruido |
