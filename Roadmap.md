# Roadmap

## Pendiente conocido (por verificar en vivo)

| Feature | Estado | Notas |
|---------|--------|-------|
| Arena (5 victorias diarias) | 🔍 investigado parcial | `ArenaManager`, `arenaPower` en miembros |
| Bounty / HeroBounty | 🔍 manager localizado | `HeroBountyDataManager.StartHeroBountyTask` |
| Idle rewards | ⬜ pendiente | reclamo de recompensas AFK |
| Fuel claims | ⬜ pendiente | envío/recibo de combustible de alianza |
| Auto-finish radar | ⬜ requiere tarjeta mensual | `AutoFinishDetectEvent` no hizo efecto sin ella |

## Flujo para añadir features

1. **Sondear** — `exec` para volcar managers/campos; `luac` extraídos para
   encontrar métodos y mensajes.
2. **Verificar** — ejecutar el flujo en el juego real y comprobar el efecto
   (contadores que cambian, listas que se vacían).
3. **Documentar** — entrada en `bot/game_api.md`.
4. **Exponer** — comando `LUA_*` fijo + paso en `daily` o acción en `watch`.

## Ideas sin implementar aún

- `daily` automático a hora fija (ahora es manual / bajo demanda)
- Reporte semanal automático (`rank` + `informe_jueves` los jueves)
- Vista web del observador de presencia
- Respuestas del chatbot con contexto de conversación (hoy es por mensaje)
- Más salas de chat vigiladas (kingdom, cross-server)
- Soporte multi-cuenta (un agente por sesión de juego)

## Cómo proponer

Abre un issue en el repo describiendo qué quieres que haga el bot; si ya
investigaste el manager/mensaje en el juego, pega los nombres — eso es el
80% del trabajo.
