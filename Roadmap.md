# Roadmap

## Completado recientemente

- ✅ **Arquitectura modular (`bot/`)**: separación en módulos acíclicos por dominio (`config`, `lua_scripts`, `transport`, `chatbot`, `alliance_data`, `reports`, `db`, `lastz_agent`, `dashboard`, `app`), con pruebas unitarias offline sin `frida`
- ✅ **Reportes bajo demanda por chat para R4/R5**: `!reporte`, `!top`, `!vs`, `!sinaporte`, `!bajas`, `!inactivos`, `!jugador <nombre>` y `!comandos` directo en el chat del juego (sin imágenes ni LLM)
- ✅ **Seguimiento general unificado en Informes (`lastz.db`)**: `Estado`, `Score 0–100` ponderado por actividad efectiva, `Horas`, `ΔPoder`, `ΔKills`, `Contrib.`, `VS sem`, `Off`, filtros (`Sin aporte`, `Pérdida de poder` guerra vs abandono, `Inactivos`), **selector de semana ISO** y **Exportar CSV**
- ✅ **Instalador Windows (`lastz-companion-setup.exe`)** endurecido (cierra instancia previa, preserva `config.json`, arranque con Windows opcional) y **firmado con Authenticode vía SignPath**
- ✅ **Panel con ventana normal + pin opcional `📌`** y **selector rápido de idioma** (`🌐 EN / ES / Auto`) en la cabecera
- ✅ **Chatbot multilingüe con RAG y gate de dominio**: preguntas sin `?` (ES/EN/FR/PT/DE...), base `game_knowledge.md` con **StressWar Planner** y `chat_new()` protegido bajo el límite de 8 KB de `Debug.Log`
- ✅ **Fuel / Hero effect skills** (`HeroEffectSkillManager`) integrado en `watch` y `daily`
- ✅ **Alertas de ataques entrantes** (toast nativo Windows + sonido + webhook opcional) y **votación nativa del tablón** (`vote`)

## Pendiente conocido (por verificar en vivo)

| Feature | Estado | Notas |
|---------|--------|-------|
| Arena (5 victorias diarias) | 🔍 investigado parcial | `ArenaManager`, `arenaPower` en miembros |
| Bounty / HeroBounty | 🔍 manager localizado | `HeroBountyDataManager.StartHeroBountyTask` |
| Idle rewards | ⬜ pendiente | reclamo de recompensas AFK |
| Auto-finish radar | ⬜ requiere tarjeta mensual | `AutoFinishDetectEvent` no hizo efecto sin ella |

## Próximas mejoras de arquitectura (v1.1.x)

- Canal IPC local en el `watch` (socket/pipe) para que comandos CLI (`exec`, `say`, `rank`, `vote`) no compitan por el archivo de comandos
- Más idiomas en la interfaz gráfica (`i18n.py`)
- Soporte multi-cuenta (un agente por sesión de juego)

## Cómo proponer

Abre un issue en el repositorio describiendo qué quieres que haga el bot; si ya investigaste el manager/mensaje en el juego, pega los nombres — eso es el 80% del trabajo.
