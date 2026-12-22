# Ranking, Informes y Baremo (v1.0.8)

El sistema combina captura automática en **SQLite (`ranking/lastz.db`)**, visualización en vivo en la pestaña **Informes / Reports** del dashboard y scripts semanales para oficiales (`ranking/informe_domingo.py` y `ranking/vrtx.py`).

## Pestaña Informes / Reports en el Dashboard (automático)

Desde **v1.0.8**, el `watch` guarda automáticamente cada ~30 min:
- **Métricas de miembros** (`member_metrics` en `lastz.db` + CSVs diarios): **Poder, Matanzas, Contribución semanal, Contribución diaria, Nivel HQ, Rango y Días offline**.
- **Puntos VS diarios/semanales** (`vs_snapshots` en `lastz.db` + `ranking/vs/<YYYY-Www>/`).

En la pestaña **Informes / Reports** del panel puedes:
- Ver los 10 datos clave de cada miembro (`# | Jugador | Rango | HQ | Poder | Matanzas | Contrib. sem | Contrib. hoy | VS sem | Off`).
- Cambiar entre **cualquier semana ISO guardada** (`2026-W52`, `2026-W51`, ...).
- Buscar por nombre, ocultar granjas y ordenar por cualquier columna.
- Hacer clic en **Exportar CSV** para generar `ranking/reporte_<semana>.csv` listo para Excel/Sheets.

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
