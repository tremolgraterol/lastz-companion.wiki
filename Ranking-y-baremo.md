# Ranking y baremo

Dos piezas: `rank` (exporta las tablas del juego sin OCR) y
`ranking/informe_jueves.py` (scoring semanal de cargos R3/R4).

## `rank` — métricas sin capturas

```bash
python -u lastz_agent.py rank
# poder=96  matanzas=96  diario=54  semanal=88  roster=96
```

| Pestaña del juego | Fuente |
|-------------------|--------|
| Poder | `allianceMembers` ordenado por `power` (local) |
| Matanzas | mismo, por `armyKill` |
| Contribución Diario | `DailyAllianceDonaterRank` → `donaterRankList` |
| Contribución Semanal | `WeekAllianceDonaterRank` → `donaterRankList` |

Salida (drop-in del formato del pipeline OCR viejo):

```
ranking/historial/<fecha>/poder.csv      rank,nombre,valor
ranking/historial/<fecha>/matanzas.csv
ranking/historial/<fecha>/diario.csv     (solo quienes donaron hoy)
ranking/historial/<fecha>/semanal.csv
ranking/miembros_todos.csv               nombre,nivel,poder_M,ultima_conexion
```

Ventajas sobre el OCR original: valores **exactos**, nombres CJK correctos
(sin `alias.csv`), y extras que el OCR no veía (`online`, `offLineTime`
exacto, `uid`).

## `informe_jueves` — el baremo semanal

```bash
cd ranking
python -u informe_jueves.py                 # usa la fecha de hoy
python -u informe_jueves.py --fecha 2026-12-18
```

Lee los 4 CSVs + `miembros_todos.csv`, compara con el `baremo.csv` de la
semana anterior y genera:

- `baremo.csv` — score por miembro + sugerencia de cargo
- `correo.txt` — el texto listo para pegar en el chat/correo de alianza
- `informe.png` — imagen resumen para el grupo

### La fórmula (editable en `ponderacion.csv`)

```
score = 40·pct_semanal + 20·pct_kills + 15·actividad + 15·pct_diaria + 10·pct_poder
```

- Percentiles sobre el roster, no valores absolutos — justo entre ballenas
  y novatos.
- Umbrales: R4 ≥ 70 & ≥80M poder & no-farm; R3 ≥ 45. Requisito de
  elegibilidad: conectado <48h y contrib > 0.
- `rachas.csv` cuenta semanas consecutivas bajo el nivel → 2+ = candidato
  a degradar/expulsar.
- `excepciones.csv` (miembro,motivo,hasta) → salen EXENTA sin racha.
- Farms se excluyen de cargo por lista interna.

## Flujo semanal (jueves)

```bash
cd bot && python -u lastz_agent.py rank      # 5 segundos, juego abierto
cd ../ranking && python -u informe_jueves.py # baremo + correo + imagen
```

Ya no hace falta abrir el panel ni hacer scroll — los CSVs son perfectos.

## Historial

Cada semana queda en `ranking/historial/<fecha>/` — deltas automáticos
vs la semana anterior (subidas/bajadas destacadas en el correo).
