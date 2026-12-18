# Cómo funciona por dentro

## El problema que resuelve

Last Z es Unity **IL2CPP** con toda la lógica en **Lua**. Las automatizaciones
clásicas (clics, macros, OCR) son frágiles. Este proyecto inyecta código
**dentro** del motor: llama a las mismas funciones que usa la UI del juego,
con la sesión real del jugador.

## El transporte

```
Python (lastz_agent.py)
   │  escribe %TEMP%\lastz_bot_cmd_v9.lua   (chunk lua + nonce)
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
- **Hook de salida nativo**: el interceptor de `Debug.Log` lee el
  `Il2CppString` en memoria directa (klass check + offset) — antes llamaba
  al `ToString()` managed por cada log del juego y eso crasheaba
  `UnityPlayer.dll` bajo carga (0xc0000005).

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
