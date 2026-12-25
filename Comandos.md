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
| `exloc [N] [--all]` | Consulta en vivo la alianza/ubicación actual de los ex-miembros con UID real (`get.new.user.info`, pausa suave de 1.5 s) y guarda el resultado en `former_locations` (`lastz.db`) |
| `tech` | Asesor privado de tecnología: lee tus 21 ramas personales en memoria (`ScienceTemplateManager`) y recomienda qué priorizar hoy (miércoles badges vs resto de días) |
| `presencia` | Informe del observador de conexiones: histograma 24h, matriz día×franja, solapamiento contigo, minutos por miembro |

## Chat y anuncios

| Comando | Qué hace |
|---------|----------|
| `chat [room] [n]` | Lee los últimos n mensajes. Rooms: `alliance` (defecto), `r4r5` |
| `say [room] <texto>` | Escribe en el chat como tu personaje |
| `news [--msg]` | Consulta el feed oficial de noticias del juego (con `--msg` publica en el chat) |
| `announce <texto>` | Envía un aviso oficial de alianza |
| `vote "<pregunta>" "<opt1;opt2>" [horas]` | Crea una votación en el chat de alianza |
| `chatbot [--auto]` | Alias de `watch` en modo solo-vigilancia de chats |

## Disparadores en el chat (`!` y lenguaje natural)

Mientras `watch` está activo, los reportes se pueden invocar con comandos `!`
(incluyendo desde tu propia cuenta `me`, sin bucle y sin cooldown) o mediante
preguntas naturales claras de otros miembros (ej. *"So, if I want today's duel
rankings?"* o *"¿cómo va el duelo de hoy?"*). Funcionan sin LM Studio y dividen
las respuestas en bloques compactos ≤255 caracteres:

| Comando (ES / EN) | Acceso | Qué devuelve |
|-------------------|--------|--------------|
| `!duelo` / `!duel` / `!vs hoy` / `!vs today` `[N]` | Todos (auto) / R4-R5 | Ranking del duelo de **hoy** (tema + marcador equipo vs rival + Top N) |
| `!vs [N]` / `!vs sem` / `!vs week` | Todos (auto) / R4-R5 | Top N en VS **semanal** |
| `!reporte` / `!report` | Solo R4/R5 y `me` | Resumen ejecutivo semanal (top, sin aporte, bajas, inactivos) |
| `!top [N]` | Solo R4/R5 y `me` | Top N jugadores por Score ponderado por actividad |
| `!sinaporte` / `!nooutput` | Solo R4/R5 y `me` | Conectados con poco o nulo aporte medible |
| `!bajas` / `!poder` / `!loss` | Solo R4/R5 y `me` | Pérdidas de poder (`guerra` si hubo kills vs `abandono`) |
| `!inactivos` / `!inactive` | Solo R4/R5 y `me` | Jugadores con ≥2 días sin conectar |
| `!jugador <nombre>` / `!player <nombre>` | Solo R4/R5 y `me` | Ficha individual (estado, score, horas, ΔPoder, ΔKills, VS, off); si ya salió, busca en **ex-miembros** e incluye su destino actual (`→ [TAG]` / `→ Sin alianza`) |
| `!metodo` / `!formula` / `!method` | Solo R4/R5 y `me` | Fórmula exacta del Score 0–100 y qué mide cada ranking (`top`, `vs`, `duelo`) |
| `!comandos` / `!cmds` | Solo R4/R5 y `me` | Lista rápida de triggers disponibles |
| `!bot <pregunta>` | Solo `me` | Fuerza consulta directa al chatbot |

Ver [[Ranking y baremo]] para las reglas de cálculo del Score y estados.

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
