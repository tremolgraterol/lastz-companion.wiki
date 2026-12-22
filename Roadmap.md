# Roadmap

## Completado recientemente (v1.0.8)

- ✅ **Instalador Windows (`lastz-companion-setup.exe`)** firmado con ícono oficial y accesos directos
- ✅ **Pestaña Informes / Reports completa** en SQLite (`lastz.db`): Poder, Matanzas, Contribución semanal/diaria, HQ, Rango y VS con **selector de semana ISO** y **Exportar CSV**
- ✅ **Selector rápido de idioma** (`🌐 EN / ES / Auto`) en la cabecera del panel
- ✅ **Fuel / Hero effect skills** (`HeroEffectSkillManager`) integrado en `watch` y `daily`
- ✅ **Chatbot con contexto** (últimos 12 mensajes por sala) + retrieval por secciones de `game_knowledge.md`
- ✅ **Alertas de ataques entrantes** (toast nativo Windows + sonido + webhook opcional)
- ✅ **Votación nativa del tablón** (`vote` vía `update.alliance.vote`)

## Pendiente conocido (por verificar en vivo)

| Feature | Estado | Notas |
|---------|--------|-------|
| Arena (5 victorias diarias) | 🔍 investigado parcial | `ArenaManager`, `arenaPower` en miembros |
| Bounty / HeroBounty | 🔍 manager localizado | `HeroBountyDataManager.StartHeroBountyTask` |
| Idle rewards | ⬜ pendiente | reclamo de recompensas AFK |
| Auto-finish radar | ⬜ requiere tarjeta mensual | `AutoFinishDetectEvent` no hizo efecto sin ella |

## Próximas mejoras de arquitectura (v1.1.x)

- Canal IPC local en el `watch` (socket/pipe) para que comandos CLI (`exec`, `say`, `rank`, `vote`) no compitan por el archivo de comandos
- Modularización de `bot/lastz_agent.py` en paquetes más pequeños
- Más idiomas en la interfaz gráfica (`i18n.py`)
- Soporte multi-cuenta (un agente por sesión de juego)

## Cómo proponer

Abre un issue en el repositorio describiendo qué quieres que haga el bot; si ya investigaste el manager/mensaje en el juego, pega los nombres — eso es el 80% del trabajo.
