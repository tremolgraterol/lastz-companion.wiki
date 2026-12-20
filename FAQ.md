# FAQ

## ¿Me pueden banear por usar esto?

Es posible — automatizar un juego online puede violar sus ToS, por eso el
disclaimer. Mitigaciones reales:

- El bot llama a las **mismas funciones internas** que la UI — a nivel de
  red, un claim por `SendMessage` es indistinguible del clic legítimo.
- No lee ni escribe memoria de otros jugadores, no da ventaja en PvP.
- **Úsalo con criterio**: no spamees el chat, no hagas claims a velocidad
  inhumana, no lo presumes en el chat del juego.

El riesgo nunca es cero. Bajo tu responsabilidad.

## Mi antivirus / SmartScreen me advierte — ¿es virus?

**No es virus, pero es NORMAL que avise.** El bot usa patrones que la
heurística de un AV no puede distinguir de malware:

- **Inyección de código** en `Survival.exe` (Frida) — es el vector clásico
  de malware, y también la técnica central de este bot. Es como funciona,
  es deliberado y está auditado en `agent/index.ts`.
- **Descarga + ejecución silenciosa** — `install.bat` baja el instalador
  oficial de Python y lo corre sin ventana: patrón típico de *dropper*.
- **Persistencia oculta** — Run key + Startup + `pythonw` sin ventana.
- **Sin firma de código** — SmartScreen muestra "editor desconocido"
  en cualquier cosa bajada sin certificado.

Qué hacer según quién avisa:

- **SmartScreen** ("Windows protected your PC"): More info → Run anyway.
  Es solo reputación de descarga — el archivo viene del ZIP del repo.
- **Antivirus en tiempo real** bloqueando `frida`/`lastz_agent.py`:
  agrega la **carpeta del repo a exclusiones** del AV (Windows Security →
  Virus & threat protection → Exclusions → Add folder).
- **Kaspersky/Bitdefender/McAfee**: son los más agresivos con inyección de
  procesos — mismo remedio, exclusión de carpeta.

El proyecto es 100% código abierto — `install.bat`, `lastz_agent.py` y
`agent/index.ts` son legibles línea a línea. No hay binarios empaquetados
ni ofuscados: lo que ves es lo que corre.

## El watch corre pero "no hace nada"

Es a propósito — solo actúa **cuando hay trabajo real**. Cada ciclo consulta
el estado del juego; si no hay ayudas pendientes, radares terminados, correo
con recompensa o regalos, guarda silencio. Cuando actúa verás
`[watch] help/radar/mail/gift: ...`.

## Veo la "manito" de ayuda pero el bot no dispara

Casi seguro es **tu propia solicitud** (`myHelpInfoList`) — esperando que
**otros** aliados la ayuden. El servidor no permite auto-ayudarte; ningún
bot puede resolverla desde tu cuenta. El watch cubre `otherHelpInfoList`
(las que TÚ puedes dar).

## Los comandos dan `ERR timeout`

El juego reseteó su Lua (relogin, cambio de escena larga). El agente hace
reattach + reinstall automático — reintenta. Si persiste: cierra procesos
`watch`/`exec` duplicados (solo uno puede usar el canal).

## `do` dice "el modelo no pudo"

- LM Studio no está corriendo o el modelo no es `qwen/qwen3.5-9b`
- La tarea no es segura con la API documentada — el modelo eligió `NO_PUEDO`
  (bien hecho)

## ¿Por qué un solo daemon para todo?

El transporte es un archivo compartido (`%TEMP%\lastz_bot_cmd_v9.lua`) — dos
procesos se roban los comandos/resultados mutuamente. Por eso `watch`
integra claims + chats + presencia en un solo proceso, y `auto_bot` tiene
lock anti-duplicados.

## ¿Puedo usarlo en otra cuenta/juego?

La infraestructura (Frida + listener + transporte) es genérica para Unity
IL2CPP+Lua, pero los managers y `MsgDefines` son específicos de Last Z.
Para otro juego habría que rehacer el reversing — `game_api.md` es la plantilla.

## ¿Cómo contribuyo una feature?

Ver [[API interna]] — sondea con `exec`, verifica en vivo, documenta en
`game_api.md`, expón como comando. Pendientes: [[Roadmap]].
