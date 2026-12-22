# Instalación

## Opción 1 — Instalador Windows (recomendado, cero requisitos)

1. Descarga [`lastz-companion-setup.exe`](https://github.com/tremolgraterol/lastz-companion/releases/latest) (o el paquete portable `lastz-companion.zip`).
   - Ya empaqueta **Python 3.13, Frida, SQLite, Tkinter y `agent.js`** — no necesitas instalar Python, Node ni Git en un PC limpio.
2. Ejecuta el instalador:
   - Instala en `%LOCALAPPDATA%\Programs\lastz-companion` (sin pedir permisos de Administrador).
   - Incluye opción **Start with Windows** (auto-arranque en sesión de usuario, limpiado también por el desinstalador).
   - Al actualizar sobre una versión anterior, **cierra la instancia abierta automáticamente** y **conserva tu `config.json`, `config.local.json` y `ranking\lastz.db`**.
   - Crea accesos directos en el Escritorio y Menú Inicio con el ícono oficial.
3. Abre **Last Z** (`Survival.exe`) y luego abre **lastz-companion**:
   - El watchdog interno detecta el juego y arranca el worker automáticamente.
   - Cambia el idioma de la interfaz en 1 clic desde **`🌐 EN / ES / Auto`** en la barra superior.
   - Abre **Configuración / Settings** en la barra inferior para ajustar chatbot, LLM local, `heal_speedup` y `donate_gold_cap` (`0` diamantes/día por defecto para F2P).

> **Notas para un PC limpio / Sandbox**:
> - **LM Studio es opcional**: toda la automatización, alertas, presencia, informes y respuestas rápidas del KB funcionan sin instalar nada adicional. Instala **LM Studio** solo si quieres chat libre con IA local (`qwen/qwen3.5-9b`).
> - **Mismo nivel de permisos**: ejecuta `Survival.exe` y `lastz-companion.exe` con el mismo nivel de usuario (si abres el juego como Administrador, Frida no podrá adjuntarse desde un proceso normal).
> - **Antivirus / SmartScreen**: los binarios publicados en GitHub Releases (`lastz-companion.exe` y `lastz-companion-setup.exe`) están **firmados digitalmente con Authenticode y escaneados contra malware vía SignPath**. Aun así, una versión recién lanzada o la heurística de inyección Frida pueden activar un aviso la primera vez — haz clic en *Más información → Ejecutar de todas formas* (o agrega la carpeta a exclusiones de Windows Defender si lo bloquea).

---

## Opción 2 — Desde código fuente (desarrolladores)

### Requisitos
- **Windows 10/11** + **Python 3.10+** en PATH (`winget install Python.Python.3.13`)
- **Last Z abierto** (`Survival.exe`)
- Opcional: **LM Studio** con el modelo `qwen/qwen3.5-9b` para el chatbot LLM y el comando `do`

### Instalador `install.bat`
1. Clona el repositorio:
   ```bash
   git clone https://github.com/tremolgraterol/lastz-companion.git
   ```
2. **Doble click en `install.bat`** — instala Python si falta, instala `frida`, ofrece auto-arranque en sesión de usuario (`HKCU Run` + `shell:startup`) y prueba la conexión.

### Instalación manual
```bash
pip install frida
cd bot
python -u lastz_agent.py status   # probar conexión
python -u dashboard.py            # abrir el panel gráfico
```

El agente Frida (`bot/agent/agent.js`) ya viene compilado en el repo — solo necesitas Node / `frida-compile` si modificas `bot/agent/index.ts`.

## Problemas comunes

| Síntoma | Causa / solución |
|---------|------------------|
| `python` no reconocido | Reinstala Python marcando "Add to PATH", o usa `lastz-companion-setup.exe` |
| `No encuentro Survival.exe` | El juego no está abierto — ábrelo primero |
| `ERR timeout` / sin respuesta | El juego reseteó su Lua (relogin) — el agente se auto-recupera; reintenta |
| Comandos CLI no responden | Solo **un** proceso puede usar `%TEMP%\lastz_bot_cmd_v10.lua` a la vez — cierra otros `watch`/`exec` activos |
| Frida no attacha | Algunos antivirus bloquean la inyección — añade la carpeta a exclusiones |
