# Cómo funciona por dentro

## El problema que resuelve

Last Z es Unity **IL2CPP** con toda la lógica en **Lua**. Las automatizaciones
clásicas (clics, macros, OCR) son frágiles. Este proyecto inyecta código
**dentro** del motor: llama a las mismas funciones que usa la UI del juego,
con la sesión real del jugador.

## El transporte

```
Python (bot/transport.py + lastz_agent.py)
   │  escribe %TEMP%\lastz_bot_cmd_v10.lua   (chunk lua + nonce)
   ▼
Listener Lua registrado en UpdateBeat
   │  corre en el HILO PRINCIPAL del juego, cada ~0.5s (30 frames)
   │  File.Exists → ReadAllText → Delete → load() → pcall(chunk)
   ▼
print('LZB|'..nonce..'|'..ok..'|'..ret)
   │  → UnityEngine.Debug.Log → hook Frida → send('result') → Python
```

### Piezas clave

- **Frida + frida-il2cpp-bridge**: se usa solo para dos cosas — llamar
  `Lua.Env.DoString` una vez (instalar el listener) e interceptar
  `UnityEngine.Debug.Log` (canal de vuelta). No hay mod, no hay APK parcheada.
- **Listener UpdateBeat**: los managers del juego crashean fuera del main
  thread — por eso los chunks se ejecutan vía un callback de juego, no
  directamente desde Frida.
- **Throttle a 30 frames**: el listener revisa el archivo cada ~0.5s en vez
  de cada frame — `File.Exists` a 60fps causaba micro-tirones.
- **Nonce por comando**: cada respuesta va prefijada `N<id>|ok|ret`. Python
  descarta lo que no coincida — los resultados tardíos no corrompen nada.
- **Auto-recuperación con cooldown**: el juego resetea su env de Lua en
  relogins → el listener muere. En timeout: 1) reintenta el mismo comando
  30s (la mayoría de timeouts son juego ocupado, no listener muerto),
  2) solo si sigue muerto → `reattach()` con cooldown de 60s — la ráfaga
  de attach/detach de Frida desestabilizaba el proceso.
- **Hook de salida nativo (límite 8 KB)**: el interceptor de `Debug.Log` lee el
  `Il2CppString` en memoria directa (klass check + offset) — antes llamaba
  al `ToString()` managed por cada log del juego y eso crasheaba
  `UnityPlayer.dll` bajo carga (0xc0000005). Por seguridad y rendimiento,
  `agent/index.ts` descarta strings de más de **8192 bytes**; lecturas largas
  como `chat_new()` limitan su lote (25 mensajes / 5500 caracteres) para no
  superar ese umbral.

## Arquitectura modular (`bot/`)

El código está separado por dominios en un grafo de dependencias acíclico
(los módulos de lógica y datos se importan y prueban sin `frida`):

| Módulo | Responsabilidad |
|--------|-----------------|
| `app.py` | Lanzador del ejecutable único (`dashboard` + vigilante + `--watch` / `--config`) |
| `lastz_agent.py` | CLI y orquestador del ciclo `watch` 24/7 |
| `transport.py` | Adjunto Frida, listener `UpdateBeat`, nonce y auto-recuperación |
| `lua_scripts.py` | Bloques Lua in-game (hooks de colas/ayudas, claims, hospital, radar, chat, ranking) |
| `config.py` | Rutas, carga de `config.json` + `config.local.json`, `safe_print` |
| `chatbot.py` | RAG por secciones (`_kb_select`), gate de dominio (`_kb_has_topic`), LLM local y filtros |
| `alliance_data.py` | `VS_TIPS`, observador de presencia y exportación de rankings / VS |
| `reports.py` | Seguimiento general unificado, baremo y comandos `!` de reportes para R4/R5 |
| `db.py` | Base SQLite (`ranking/lastz.db`): presencia, VS, rankings históricos y Ko-fi |
| `dashboard.py` | Panel de escritorio Tkinter (ventana normal con pin opcional `📌`) |
| `config_gui.py` / `i18n.py` | Ventana de configuración e internacionalización (`auto / en / es`) |

## Limitaciones y trampas (documentadas)

- `mainThread.schedule` entrega **un solo** callback por attach — se usa
  para el install; un reattach regala otra entrega.
- `File.WriteAllText` está **stripped** (crash) — por eso la salida va por `print`/`Debug.Log`.
- `loadstring` no existe en este Lua — usar `load` (Lua 5.3).
- **Un solo proceso** puede usar `exec()` a la vez — el transporte es un
  archivo compartido y los procesos se roban comandos/resultados. Por eso
  todo (claims + chats + presencia) vive en **un** daemon `watch`.
- El chequeo de archivo corre cada 0.5s — los comandos tienen hasta medio
  segundo de latencia, irrelevante para este uso.

## Detección

El bot no toca la pantalla ni simula input — sus acciones son
indistinguibles de las de la UI del juego a nivel de red. Lo que sí hace
llamadas de servidor (`SendMessage`) pasa por el mismo protocolo que el
cliente legítimo.

Dicho esto: es automatización de un juego online — úsalo con criterio
(no spamees el chat, no abuses de las acciones por segundo).
