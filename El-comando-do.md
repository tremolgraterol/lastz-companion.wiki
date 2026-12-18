# El comando `do`

Lenguaje natural → Lua ejecutado dentro del juego. Es la capa más potente
del proyecto: convierte el LLM en un operador que conoce la API interna.

## Cómo funciona

```
tu:  do "lista los 5 miembros de mayor poder"
      │
      ▼  llm_do() carga game_api.md como contexto del LLM
      │  system prompt: "escribe UN chunk lua 5.3, return <string>,
      │                  patron pcall obligatorio, o NO_PUEDO"
      ▼  LLM genera el codigo
      │
      ▼  exec() lo ejecuta en el main thread del juego
      │
      ├─ OK  → devuelve el resultado
      └─ ERR → el error vuelve al LLM → regenera → 1 reintento
```

## Requisitos

- **LM Studio** corriendo con `qwen/qwen3.5-9b` (configurable: `LMS_MODEL`
  en `lastz_agent.py`)
- El juego abierto

## Ejemplos verificados

```bash
do "cuantos regalos de alianza tengo pendientes y cual es mi nivel VIP"
# → 0 regalos pendientes, Nivel VIP nil

do "lista los 5 miembros de mayor poder de mi alianza con su rango"
# → Kiến lửa 99 (Rango: 3) - Poder: 137002064, lucky9th ...

do "reclama todo lo que este pendiente del radar"
do "quienes de la alianza estan online ahora"
do "cuanta ayuda queda por dar hoy"
```

## Qué puede y qué no puede

✅ **Puede**: todo lo documentado en `game_api.md` — donaciones, ayudas,
radar, correo, regalos, miembros, chat, presencia, builds.

❌ **No puede**: cosas fuera del doc (arena, bounty aún no documentadas),
ni nada que el servidor rechace (auto-ayudarte a ti mismo, etc.).

El modelo dice `NO_PUEDO` cuando la tarea no es segura con la API conocida —
no improvisa.

## El patrón de código que genera

```lua
local ok,res = pcall(function()
    -- ... tu codigo, returns internos con texto ...
    return 'descripcion del resultado'
end)
return tostring(res)
```

Si falla, el error se le devuelve y regenera una vez — verás el intento
corregido en la salida (`--- codigo generado ---`).

## Precauciones

- El código generado corre **con tu sesión** — revisa el `codigo generado`
  antes de fiarte en tareas que actúan (claims, envíos).
- Para acciones sensibles prefiere comandos fijos (`daily`, `radar`) — `do`
  brilla en consultas y tareas ad-hoc.
