# Comandos

Todo se ejecuta desde `bot/`:

```bash
cd bot
python -u lastz_agent.py <comando>
```

## Rutina y automatización

| Comando | Qué hace |
|---------|----------|
| `daily` | Rutina diaria completa (9 pasos): donaciones → ayudas → correo → quests → actividad+regalos → VIP+pase+PVE → radar → recolección → cierre de popups |
| `watch [seg] [--auto\|--nochat]` | Daemon: cada ciclo ayudas+radar+correo+regalos+popups; cada 15s lee chats y sugiere respuestas (`--auto` responde solo con cooldown 2min/sala + briefing VS diario, `--nochat` sin chats). Ver [[Chatbot]] |
| `status` | Estado rápido: donaciones restantes, correos, tech recomendada |

## Acciones sueltas

| Comando | Qué hace |
|---------|----------|
| `donate` | Dona la tech recomendada de alianza (hasta agotar las 20 diarias) |
| `helpall` | Ayuda a todos los aliados pendientes (`AllianceRenderHelp` por helpId) |
| `mail` | Reclama todo el correo con recompensa (18 grupos V4) |
| `radar` | Reclama eventos de radar terminados (`BatchDetectEventRewardReceive`) |
| `gift` | Reclama todos los regalos de alianza |
| `heal` | Cura heridos del hospital por lotes: cobra la cola si terminó (`queue.finish`), encola el siguiente lote (`hospital.cure` {arr=armyId→num, gold=0}) y pide ayuda de alianza (`al.call.help`). El watch lo corre cada ciclo — lotes 100/32/42 ≈ cola ~2h. Ver [[API interna]] |

## Alianza y datos

| Comando | Qué hace |
|---------|----------|
| `rank [dir]` | Exporta las 4 tablas del ranking (poder, matanzas, contrib. diaria, semanal) + roster a `ranking/historial/<fecha>/` — datos exactos del servidor |
| `presencia` | Informe del observador de conexiones: histograma 24h, matriz día×franja, solapamiento contigo, minutos por miembro |

## Chat

| Comando | Qué hace |
|---------|----------|
| `chat [room] [n]` | Lee los últimos n mensajes. Rooms: `alliance` (defecto), `r4r5` |
| `say [room] <texto>` | Escribe en el chat como tu personaje |
| `chatbot [--auto]` | Alias de `watch` en modo solo-vigilancia de chats |

## Avanzado

| Comando | Qué hace |
|---------|----------|
| `do "<tarea>"` | El LLM lee `game_api.md`, genera Lua y lo ejecuta en el juego. Ver [[El comando do]] |
| `exec "<lua>"` | Ejecuta Lua arbitrario en el hilo principal del juego |
| `send <MsgDefines> [params]` | Envía un mensaje de red crudo |
| `serve` | Sesión interactiva: lua por stdin |

## auto_bot

```bash
python -u auto_bot.py        # vigila Survival.exe -> arranca/para el watch
bot\auto_bot.bat             # igual, con ventana visible (para ver logs)
```

Con acceso directo a `pythonw -u bot\auto_bot.py` en `shell:startup` +
Run key `LastZAutoBot` es completamente automático (el instalador crea
ambos). NO uses `auto_bot.vbs` — VBScript está deprecado en Win11 26H2+
y muere sin rastro al arrancar.

## Ejemplos típicos

```bash
python -u lastz_agent.py daily                    # la rutina de cada día
python -u lastz_agent.py rank                     # exportar métricas semanales
python -u lastz_agent.py say r4r5 "gg"            # hablar en el grupo de oficiales
python -u lastz_agent.py do "quien esta online"   # consulta en lenguaje natural
```
