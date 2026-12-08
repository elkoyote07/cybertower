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
4. **Cada run es distinta.** Edificio generado, mejoras al azar, rutas diferentes. La
   progresión permanente da opciones, no poder bruto.
5. **Hacking verosímil, no simulado.** Conceptos reales (segmentos de red, credenciales,
   privilegios, ingeniería social) reconocibles para quien sepa del tema, pero jugables
   sin saber nada.

## Lo que no es

- No es un simulador de terminal: no hay que escribir comandos reales para jugar.
- No es un juego de combate: el hacker huye, se esconde y engaña; no pelea (salvo que se
  decida lo contrario, ver [`decisiones.md`](../decisiones.md)).
- No es un juego de un solo edificio fijo: la torre se genera en cada run.

## Público y tono

Abierto (ver P-6, tono y estética, en [`decisiones.md`](../decisiones.md)).
