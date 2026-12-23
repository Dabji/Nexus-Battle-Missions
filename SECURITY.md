# 🔒 Política de seguridad / Security Policy

---

# 🇪🇸 Español

## Versiones

| Versión              | Estado                                    |
| -------------------- | ----------------------------------------- |
| `main`               | Recibe correcciones, según disponibilidad |
| Versiones anteriores | Sin soporte                               |

**Missions** es parte de un proyecto académico terminado. No hay un tiempo de respuesta garantizado.

## Reportar una vulnerabilidad

**No abras un issue público.** Usa el [reporte privado de GitHub](https://github.com/Dabji/Nexus-Battle-Missions/security/advisories/new) e incluye:

- Qué parte está afectada y en qué commit.
- Los pasos para reproducirlo.
- El impacto que tendría.

No adjuntes contraseñas, tokens ni datos de otras personas.

## Particularidades de este repositorio

- El jugador y el héroe salen del testimonio y del compromiso en Player/Inventory, nunca del cuerpo.
- El cliente no controla la simulación ni recibe la semilla: solo el resultado y la bitácora terminada.

## Identidad y secretos

- En desarrollo el servicio puede arrancar sin autenticación (`AUTH_MODE=disabled`) para que sea fácil probarlo. **En producción se niega a arrancar así**: exige verificar cada token contra Amazon Cognito.
- La configuración sensible llega por variables de entorno. `.env` está ignorado por Git y los archivos de ejemplo no contienen valores reales.
- Ninguna evidencia, registro o captura debe incluir contraseñas ni tokens.

---

---

# 🇺🇸 English

Only `main` receives fixes, on a best-effort basis: this is a finished academic project.

**Please do not open a public issue for a vulnerability.** Use GitHub's [private report](https://github.com/Dabji/Nexus-Battle-Missions/security/advisories/new) with the affected component and commit, the steps to reproduce it and its impact. Do not attach passwords, tokens or other people's data.
