# 🎓 Aprende con Missions / Learn with Missions

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Missions** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo resolver una aventura de 12 horas sin duplicar las reglas del combate?

## Paso 1: Dejar las reglas en un solo sitio

Missions decide la aventura; Combat, la pelea. Si una regla cambia, cambia en un único servicio.

> **Aprendizaje clave:** copiar una regla es firmar que algún día dirán cosas distintas.

## Paso 2: Pedir a la base que proteja la regla

Un índice único parcial impide dos misiones activas para el mismo héroe de un jugador, incluso con dos peticiones simultáneas.

> **Aprendizaje clave:** una comprobación en el código no detiene a dos peticiones a la vez; una restricción, sí.

## Paso 3: Tratar el tiempo como una dependencia

El reloj es un puerto. Las pruebas lo adelantan 12 horas en un instante.

> **Aprendizaje clave:** lo que no puedes controlar en una prueba debe entrar por un puerto.

## 🧪 Ejercicios

1. Arranca con las misiones de ejemplo y encuentra cuál exige haber completado otra.
2. Calcula la fuerza de un enemigo de 40 puntos de vida en cada dificultad.
3. Escribe la prueba que habría detectado el bloqueo compartido entre jugadores.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Missions** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you run a 12-hour adventure without duplicating the combat rules?

## Step 1: Keep the rules in one place

Missions decides the adventure; Combat decides the fight. When a rule changes, it changes in one service.

> **Key takeaway:** copying a rule guarantees that one day the copies will disagree.

## Step 2: Let the database protect the rule

A partial unique index blocks two active missions for the same hero of a player, even with simultaneous requests.

> **Key takeaway:** a check in code cannot stop two requests at once; a constraint can.

## Step 3: Treat time as a dependency

The clock is a port. Tests move it forward 12 hours in an instant.

> **Key takeaway:** whatever you cannot control in a test should come in through a port.

## 🧪 Exercises

1. Start with the sample missions and find the one that requires completing another first.
2. Work out the health of a 40-point enemy at each difficulty.
3. Write the test that would have caught the lock shared between players.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
