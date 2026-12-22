# Chatbot

El chatbot (módulo `bot/chatbot.py`) lee el chat de la alianza (y el grupo de
oficiales R4/R5) cada ~15 segundos y responde **solo a preguntas** (o comandos
`!` de oficiales) — nunca inicia conversación ni monopoliza el chat. Habla como
un colega más: frases cortas, tono de jugador, ≤350 caracteres, jamás se
presenta ni dice que es una IA.

## Las tres piezas

### 1. Base de conocimiento — `bot/game_knowledge.md`

Todo lo que el bot sabe del juego, destilado de guías de la comunidad
([lastzguides.com](https://lastzguides.com) y el planificador
[StressWar Planner](https://lastz.stresswar.com)): HQ, investigación (incluyendo
duraciones base de *Alliance Recognition* y enlaces al calculador), héroes y
facciones, Alliance Duel día por día, arena, Furylord, SVS/Capital Clash,
radar, bounty, economía F2P y rutina diaria.

**Es un archivo editable — no hay que tocar código.** ¿El bot respondió algo
viejo o incompleto? Edita `game_knowledge.md` y la próxima consulta al LLM
ya usa la versión nueva (se recarga por llamada, sin reiniciar nada). En lugar
de volcar el documento entero, `_kb_select()` extrae solo las secciones
relevantes para la pregunta (RAG ligero local).

### 2. Neutralidad y gate de dominio

Antes de invocar el LLM, `_kb_has_topic()` comprueba que el mensaje realmente
trate un tema del juego — charla social, bromas o temas ajenos se ignoran en
silencio. Además, el detector multilingüe reconoce preguntas en español, inglés,
francés, portugués, alemán y otros idiomas **incluso sin signo `?`** (por
ejemplo *"quelqu'un sait..."*, *"anyone know..."*, *"alguien sabe..."*).

El prompt del LLM lo restringe al documento: si la respuesta no está en el
conocimiento, si el tema no es del juego (política, chisme, lo que sea), o si
no tiene contexto claro → `NO_RESPONDER` = silencio total. El bot prefiere
callar a improvisar.

### 3. Contexto conversacional

Los últimos **12 mensajes de cada sala** se pasan al modelo junto con la
pregunta. Eso le da coherencia: responde dentro de la conversación en curso
y sabe cuando otro aliado ya contestó (en ese caso calla).

## Briefing diario del VS

En modo `--auto`, una vez al día (a partir de las 8h) el bot publica en el
chat de alianza qué puntúa ese día del Alliance Duel:

| Día | Briefing |
|-----|----------|
| Lunes | Día 1 Vehículo — cofres/chips, llaves doradas, radar guardado |
| Martes | Día 2 Edificios — construcción, HQ pendiente, bounty naranja |
| Miércoles | Día 3 Ciencia — badges + speedups de investigación |
| Jueves | Día 4 Héroes — fragmentos, núcleos, libros (+ guardar radar) |
| Viernes | Día 5 Crecimiento — entrenar tropas, speedups, reclamar radar |
| Sábado | Día 6 Combate — TvT, bounties, teleport gratis |
| Domingo | Preparación — guardar radar y cofres para el lunes |

Los textos son **fijos** (tabla `VS_TIPS` en `bot/alliance_data.py`) — un anuncio
automático no puede arriesgar que el LLM invente un dato.

## Reportes bajo demanda en el chat (`!` + lenguaje natural)

Además de responder preguntas de guía, `bot/reports.py` permite obtener
reportes en vivo desde `lastz.db` sin subir imágenes y sin depender del LLM —
tanto por comandos `!` (también desde tu propia cuenta sin entrar en bucle)
como por preguntas naturales claras de otros miembros (ej. *"So, if I want
today's duel rankings?"*, *"¿cómo va el duelo de hoy?"*):

- `!duelo` / `!duel` / `!vs hoy` / `!vs today` `[N]` — ranking del duelo de **hoy** (equipo vs rival + top del día; público en modo auto)
- `!vs [N]` — ranking VS **semanal** (público en modo auto)
- `!reporte` / `!report` — resumen general (solo R4/R5 y `me`)
- `!top [N]` — mejores por Score ponderado (solo R4/R5 y `me`)
- `!sinaporte` / `!nooutput` — conectados con aporte nulo o mínimo (solo R4/R5 y `me`)
- `!bajas` / `!loss` — caídas de poder: guerra/kills vs abandono (solo R4/R5 y `me`)
- `!inactivos` / `!inactive` — ≥2 días sin conectar (solo R4/R5 y `me`)
- `!jugador <nombre>` / `!player <nombre>` — ficha individual (solo R4/R5 y `me`)
- `!comandos` / `!cmds` — lista rápida de comandos (solo R4/R5 y `me`)

Ver detalle completo en [[Ranking y baremo]].

## Modos

| Modo | Comportamiento |
|------|----------------|
| `suggest` (default) | Imprime `[sugerido@sala]` en consola — tú decides qué mandar |
| `--auto` | Responde solo en el chat real, cooldown de 2 min por sala |
| `--nochat` | Daemon sin leer chats |

`auto_bot` arranca el watch con `--auto`. El cooldown evita spam: aunque
hayan 5 preguntas seguidas, el bot responde máximo 1 cada 2 minutos por sala.

## Filtros anti-basura

Antes de que nada salga al chat, la respuesta pasa por filtros:

- Variantes de "no responder" → silencio
- Mensajes de <4 caracteres o un `?` suelto → ni siquiera se consulta el LLM
- Respuesta >350 chars o vacía → descarte
- "soy un bot" / "como IA" y similares → bloqueado
- El LLM corre local (LM Studio, `qwen/qwen3.5-9b`, `--reasoning off`)

Una base de reglas (`KB`) responde los patrones más comunes sin pasar por el
modelo — instantáneo y cero riesgo de alucinación.

## Ver qué hizo

En la consola del watch:

```
[alliance] Aliado: cuando uso los badges?
[chat->alliance] Badges solo el miercoles (Dia 3)...
[auto-cooldown@alliance] <respuesta> (no enviado)   ← bloqueado por cooldown
[vs->alliance] VS Día 3 (Ciencia): ...              ← briefing diario
```
