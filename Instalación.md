# Instalación

## Requisitos

- **Windows 10/11**
- **Python 3.10+** en el PATH ([python.org](https://python.org/downloads) —
  marca "Add python.exe to PATH" durante la instalación)
- **Last Z abierto** (`Survival.exe`) para que el bot funcione
- Opcional: **LM Studio** con el modelo `qwen/qwen3.5-9b` para el chatbot LLM
  y el comando `do` (sin él, esas funciones se degradan con elegancia)

## Instalador de un click

1. Clona o descarga el repo:
   ```bash
   git clone https://github.com/tremolgraterol/lastz-companion.git
   ```
2. **Doble click en `install.bat`** — el script hace solo:
   - `[1/4]` Verifica que Python existe (si no, te dice cómo instalarlo)
   - `[2/4]` `pip install frida` (la única dependencia real)
   - `[3/4]` Pregunta si quieres auto-arranque con Windows → crea
     `lastz_auto_bot.lnk` en `shell:startup` + Run key `LastZAutoBot`,
     ambos apuntando a `pythonw -u bot\auto_bot.py` (sin ventana)
   - `[4/4]` Si el juego está abierto, corre `status` de prueba

## Instalación manual

```bash
pip install frida
```

Eso es todo. El agente Frida (`bot/agent/agent.js`) ya viene compilado en el
repo — solo necesitas Node/frida-compile si quieres *modificarlo*.

## Auto-arranque con Windows (opcional)

Si dijiste que sí en el instalador, ya está (dos vías: acceso directo en
`shell:startup` + Run key `HKCU\...\Run\LastZAutoBot`). Manualmente:

1. `Win+R` → `shell:startup` → Enter
2. Crea un **acceso directo** que apunte a:
   `C:\Python313\pythonw.exe -u "C:\...\bot\auto_bot.py"`
   (ajusta las rutas — `pythonw` = Python sin ventana)

Efecto: al iniciar sesión, `auto_bot` vigila en segundo plano; al abrir el
juego, el `watch` arranca solo; al cerrarlo, se detiene.

> ⚠️ **No uses `auto_bot.vbs`**: Windows 11 26H2+ depreca VBScript —
> `wscript` en el arranque muere sin rastro (evento
> `VBScriptDeprecationAlert`). Las vías actuales apuntan directo a
> `pythonw.exe` — ya no hace falta el wrapper.

## Verificar que funciona

Con el juego abierto:

```bash
cd bot
python -u lastz_agent.py status
```

Deberías ver algo como `donaciones_restantes=5/20 | mails=0 | recommend=...`

## Problemas comunes

| Síntoma | Causa / solución |
|---------|------------------|
| `python` no reconocido | Reinstala Python marcando "Add to PATH", o `winget install Python.Python.3.13` |
| `No encuentro Survival.exe` | El juego no está abierto — ábrelo primero |
| `ERR timeout` / sin respuesta | El juego reseteó su Lua (relogin) — el agente se auto-recupera; reintenta |
| Comandos no hacen nada | Solo **un** proceso puede usar el canal a la vez — cierra otros `watch`/`exec` activos |
| Frida no attacha | Ejecuta la terminal sin restricciones; algunos AV bloquean la inyección |
