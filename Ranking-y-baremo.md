# Ranking, Informes y Baremo

El sistema combina captura automática en **SQLite (`ranking/lastz.db`)**, seguimiento general en vivo en la pestaña **Informes / Reports** del dashboard y scripts semanales para oficiales (`ranking/informe_domingo.py` y `ranking/vrtx.py`).

## Pestaña Informes / Reports en el Dashboard (automático)

El `watch` guarda automáticamente en `ranking/lastz.db`:
- **Snapshots diarios de miembros** (`member_metrics`, por `uid`): **Poder, Matanzas, Contribución semanal/diaria, Nivel HQ, Rango y Días offline** — lo que permite calcular **deltas reales (`ΔPoder`, `ΔKills`)** inmunes a cambios de nombre y proteger a miembros **Nuevos**.
- **Presencia semanal** (`presence_events`): **Horas conectadas** y **sesiones** por semana ISO.
- **Puntos VS diarios/semanales y acumulados 4 semanas** (`vs_snapshots` + `ranking/vs/<YYYY-Www>/`).

En una sola tabla limpia (`# | Jugador | Rango | HQ | Estado | Score | Horas | ΔPoder | ΔKills | Contrib. | VS sem | Off`) puedes:
- Evaluar el **Score general (`0–100`) ponderado por actividad efectiva**: las granjas quedan fuera de la curva de percentiles y **conectarse sin producir suma `0` puntos** (`actividad × producción/100`), respondiendo directamente a *«te conectas, ¿pero qué hiciste?»*.
- Filtrar en 1 clic por **`Filtro:`**:
  - **Todos** (vista general)
  - **Sin aporte** (jugadores que se conectan pero no aportan VS, contribución ni kills)
  - **Pérdida de poder** (muestra el total perdido de la alianza y distingue **Guerra / quemado** vs **Abandono**)
  - **Élite / Activos**, **Inactivos** y **Nuevos**
- Cambiar entre **cualquier semana ISO guardada** (`2026-W52`, `2026-W51`, ...), buscar por nombre, ocultar granjas y ordenar por cualquier columna.
- Hacer clic en **Exportar CSV** para generar `ranking/reporte_<semana>.csv` con el desglose completo (incluyendo `poder_antes/ahora`, `kills_antes/ahora`, `sesiones`, `VS 4sem`, `score` general y `score_hq`).

## Disparadores de reportes desde el chat (`!` y lenguaje natural)

Sin necesidad de exportar ni enviar capturas, puedes invocar reportes con `!`
(incluso desde tu propia cuenta `me`) o mediante preguntas naturales claras de
otros miembros (ej. *"So, if I want today's duel rankings?"*, *"¿cómo va el
duelo de hoy?"*). El bot responde en esa misma sala en bloques compactos
(≤ 255 caracteres):

| Comando (ES / EN) | Acceso | Qué devuelve |
|---|---|---|
| `!duelo` / `!duel` / `!vs hoy` / `!vs today` `[N]` | Todos (auto) / R4-R5 | Ranking del duelo de **hoy** (tema + marcador equipo vs rival + Top N) |
| `!vs [N]` | Todos (auto) / R4-R5 | Top semanal de VS — hasta 15 jugadores |
| `!reporte` / `!report` `[YYYY-Www]` | Solo R4/R5 y `me` | Resumen general (conteo por estado + Top 5 Score + Top 5 VS) |
| `!top [N]` | Solo R4/R5 y `me` | Top semanal (Score, VS, Horas) — hasta 15 jugadores |
| `!sinaporte` / `!nooutput` | Solo R4/R5 y `me` | Jugadores conectados con ~0 producción + horas online |
| `!bajas` / `!poder` / `!loss` | Solo R4/R5 y `me` | Pérdida de poder total + desglose **Guerra** vs **Abandono** |
| `!inactivos` / `!inactive` | Solo R4/R5 y `me` | Jugadores inactivos con días offline |
| `!jugador` / `!player` `<nombre>` | Solo R4/R5 y `me` | Ficha en 1 línea (Rango, HQ, Estado, Score, Horas, ΔPoder, ΔKills, Contrib, VS, Off) |
| `!comandos` / `!cmds` | Solo R4/R5 y `me` | Lista rápida de comandos disponibles |

## `rank` — exportación manual sin OCR

```bash
python -u lastz_agent.py rank
# poder=99  matanzas=99  diario=77  semanal=94  roster=99
```

| Pestaña del juego | Fuente |
|-------------------|--------|
| Poder | `allianceMembers` ordenado por `power` (local) |
| Matanzas | mismo, por `armyKill` |
| Contribución Diario | `DailyAllianceDonaterRank` → `donaterRankList` |
| Contribución Semanal | `WeekAllianceDonaterRank` → `donaterRankList` |

Salida en `ranking/historial/<fecha>/` + `ranking/miembros_todos.csv` + tabla `member_metrics` en `ranking/lastz.db`.

## Pipeline semanal de oficiales (`informe_domingo.py` + `vrtx.py`)

```bash
cd ranking
python -u informe_domingo.py   # baremo + correo.txt + rachas
python -u vrtx.py              # tabla de esfuerzo semanal absoluto estilo VRTX
```

### Fórmula del baremo (editable en `ponderacion.csv`)

```
score = 30·pct_vs + 25·pct_semanal + 20·pct_kills + 10·actividad + 10·pct_poder + 5·pct_diaria
```

- Percentiles sobre el roster (justo entre ballenas y cuentas medianas).
- Umbrales configurables en `ponderacion.csv` (ej. R4 ≥ 70 y ≥ 80M poder y no-farm; R3 ≥ 45; requisito < 48h y contrib > 0).
- `rachas.csv` cuenta semanas consecutivas bajo el nivel; `excepciones.csv` (local, gitignored) permite exentar miembros temporalmente.
