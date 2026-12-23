<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🗺️ Nexus Battles VI — Missions

**Aventuras contra la máquina: misiones por tiempo, cuatro dificultades, jefes y reportes de batalla.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-74%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 74 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Tablón de misiones, detalle de El Templo Olvidado y avance animado de la expedición" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [🔥 Dificultad](#-dificultad) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

En Missions envías a tu héroe a una expedición y vuelves cuando termina. Antes de salir ves tu **probabilidad de éxito**; al regresar, un **reporte** cuenta qué pasó en cada sala.

|                            |                                                                               |
| -------------------------- | ----------------------------------------------------------------------------- |
| 📜 **Tres categorías**     | Historia, Desafío y Exploración                                               |
| 🔥 **Cuatro dificultades** | Normal, Heroico, Legendario y Mítico; cada una se abre al superar la anterior |
| 🔁 **Rotaciones**          | Hasta tres secuencias de habilidades para que el héroe pelee solo             |
| 🔮 **Estimación**          | 30 simulaciones antes de partir                                               |
| 👹 **Encuentros Máster**   | Jefes que pueden soltar una épica                                             |
| 🏅 **Logros**              | Cinco criterios distintos, entregados una sola vez                            |
| 🛠️ **Editor**              | Los administradores crean y publican misiones                                 |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/misiones.webp" alt="Tablón de misiones en tema oscuro" /><br /><sub>Tablón de misiones</sub></td>
<td align="center" width="50%"><img src="docs/media/misiones-claro.webp" alt="Tablón de misiones en tema claro" /><br /><sub>También en tema claro</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  subgraph srv["🗺️ Missions"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>misión, dificultad, logros"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]
  salida -->|"simula la batalla"| comb["⚔️ Combat"]
  salida -->|"héroe y botín"| inv["🎒 Player-Inventory"]
  salida -->|"créditos"| wal["💰 Wallet"]
```

- **Missions no tira dados.** Combat simula y Missions guarda el resultado: las reglas de batalla existen en un solo sitio.
- El reporte es **inmutable**: lo que pasó no se reescribe.
- La base de datos impide que un héroe esté en dos misiones a la vez, aunque el código falle.
- Las recompensas se entregan una vez por expedición y reintentan a los 5 s, 30 s, 2 min y 10 min.

## 🔥 Dificultad

|                    | Normal | Heroico | Legendario | Mítico |
| ------------------ | :----: | :-----: | :--------: | :----: |
| Fuerza del enemigo |   ×1   |  ×1,5   |     ×2     |  ×2,5  |
| Enemigos extra     |   0    |    1    |     1      |   2    |
| Furia del jefe     |   0    |    0    |     2      |   4    |
| Botín              |   ×1   |  ×1,25  |    ×1,5    |   ×2   |

**El Templo Olvidado**, la misión del documento del juego, tiene cinco salas, 10 sombras, 5 guardianes de piedra, 3 espectros y un jefe con 100 puntos de vida. Dura 12 horas.

```mermaid
flowchart LR
  a["Eliges misión,<br/>héroe y dificultad"] --> b["Estimación<br/>30 simulaciones"] --> c["El héroe<br/>parte"] --> d["⚔️ Combat<br/>resuelve"] --> e["Reporte<br/>inmutable"] --> f["Experiencia,<br/>créditos y botín"]
```

## 🔧 Cómo se hizo

Nació en el segundo sprint, a cargo de **Team Beta**. En el tercero dejó de ser una lista y se convirtió en una pantalla de juego, con mapa, avance y reporte animado.

**Lo que se complicó**

- **Si tú salías de misión, yo no podía.** El bloqueo de «héroe ocupado» miraba el tipo de héroe y no al jugador. Bastaba con que alguien enviara a su Pícaro para bloquear el de todos. Lo reportó un usuario, y se corrigió hasta en el índice de la base.
- **Probar una cadena de tres servicios.** Con dobles, todo pasaba. El CI terminó levantando Combat y Player-Inventory reales para recorrer una misión de principio a fin.
- **Doce horas no se pueden esperar.** El tiempo entra por un puerto: en las pruebas el reloj avanza solo.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Missions.git
cd Nexus-Battle-Missions
npm ci
npm run build
npm start
```

|                         |                                          |
| ----------------------- | ---------------------------------------- |
| Documentación de la API | <http://localhost:3007/api/docs>         |
| Estado del servicio     | <http://localhost:3007/api/health/ready> |
| Misiones                | <http://localhost:3007/api/v1/missions>  |

La lista empieza vacía. Para cargar misiones de ejemplo, arranca así:

```bash
MISSIONS_EXAMPLE_CATALOG=true npm start
```

En PowerShell: `$env:MISSIONS_EXAMPLE_CATALOG='true'; npm start`

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

El CI ejecuta además `npm run test:e2e:chain`, que recorre una misión con Combat y Player-Inventory reales.

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Misión, dificultad, rotaciones y logros, sin dependencias
├── application/     Casos de uso, planificador y puertos
├── adapters/        HTTP, PostgreSQL y clientes de otros servicios
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Misiones jugables](docs/misiones-jugables.md) · [Simulación](docs/hu-72-simulacion.md) · [Dificultad](docs/hu-75-mission-difficulty.md) · [Encuentros Máster](docs/hu-73-master.md)
- [Reporte](docs/hu-74-reporte.md) · [Logros](docs/hu-76-logros.md) · [Recompensas](docs/hu-10-completion-rewards.md) · [Arquitectura](docs/architecture.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | **Missions** ← estás aquí                                                  | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/MEDINAX-JUAN"><img src="https://github.com/MEDINAX-JUAN.png?size=120" width="64" alt="MEDINAX-JUAN" /><br /><sub><b>MEDINAX-JUAN</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/StonksUp"><img src="https://github.com/StonksUp.png?size=120" width="64" alt="StonksUp" /><br /><sub><b>StonksUp</b></sub></a><br /><sub>Team Alfa</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Missions** sends your hero on timed expeditions in Nexus Battles VI: pick a mission and a difficulty, check your odds, and read the battle report when the hero returns.

- **No dice here:** Combat simulates every fight and Missions stores an immutable report.
- **Four difficulties**, up to three skill rotations, and an estimate from 30 simulations before leaving.
- **The database guards the rules:** a hero can never be on two missions at once.
- **A real end-to-end test in CI** runs Combat and Player-Inventory, not mocks.
- **Clean + Hexagonal**, 74 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. Set `MISSIONS_EXAMPLE_CATALOG=true` to load sample missions; API docs at <http://localhost:3007/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | **Missions** ← you are here                                                | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
