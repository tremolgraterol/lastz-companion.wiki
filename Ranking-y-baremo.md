# Ranking, Informes y Metodología de Score

> **English version:** [[Scoring and Reports]]

## 1. Preámbulo

En una alianza competitiva de *Last Z: Survival Shooter*, evaluar la salud real del equipo mirando solo el **Poder de Combate (CP)** o las **horas conectado** conduce a decisiones injustas:

- Una cuenta con mucho poder (o un HQ alto) que no puntúa en el Duelo VS ni dona tecnología no sostiene a la alianza en guerra.
- Un jugador que deja el juego abierto horas sin aportar (*AFK*) infla las estadísticas de presencia sin generar resultados.
- Un jugador con poco tiempo libre pero muy disciplinado en el VS, en donaciones y en combate aporta muchísimo más valor real que alguien conectado todo el día sin producir.
- Quien pelea en guerra o SvS pierde poder al sacrificar tropas: castigarlo por bajar poder desincentivaría defender a la alianza.

El sistema de seguimiento de `lastz-companion` nace para responder con datos objetivos y transparentes a una sola pregunta operativa: **«te conectas, ¿pero qué hiciste?»**.

## 2. Objetivos

1. **Equidad entre niveles de cuenta:** medir el esfuerzo y el aporte real mediante percentiles entre cuentas principales, permitiendo que cuentas medianas o F2P muy activas destaquen al lado de cuentas de alto poder.
2. **Transparencia total:** que cualquier oficial (R4/R5) o miembro pueda entender exactamente cómo se obtiene su **Score (0–100)** y su **Estado**, eliminando criterios opacos o subjetivos.
3. **Diferenciar actividad real de presencia vacía:** premiar el tiempo conectado solo en proporción a la producción generada (*Actividad efectiva*).
4. **Proteger a combatientes y recién llegados:** distinguir pérdidas de poder por **guerra** frente a **abandono**, y proteger a miembros nuevos sin historial semanal completo.
5. **Seguimiento trazable sin capturas manuales:** registrar snapshots automáticos en **SQLite (`ranking/lastz.db`)** identificados por `uid` (inmunes a cambios de nombre).

## 3. Alcances y límites

### Qué SÍ cubre el modelo
- **Métricas cuantificables en vivo desde el juego:** VS semanal, VS acumulado de 4 semanas, contribución semanal y diaria de alianza, deltas reales de poder (`ΔPoder`) y matanzas (`ΔKills`) respecto al corte base de la semana, nivel de HQ, rango, días offline y horas/sesiones conectadas.
- **Separación automática de granjas (`Farm` / `F4rm` / `-F`):** quedan fuera de la curva de percentiles para no distorsionar la evaluación de las cuentas principales.
- **Histórico por semana ISO (`YYYY-Www`)** consultable desde la pestaña **Informes** del dashboard, exportable a CSV y consultable bajo demanda desde el chat R4/R5 (`!reporte`, `!top`, `!metodo`, etc.).

### Qué NO cubre el modelo (límites)
- No mide liderazgo en voz/chat, diplomacia, coordinación de rallies, donación de tiempo organizativo ni motivos personales de ausencia temporal.
- **Nunca expulsa ni degrada automáticamente:** el Score y los Estados son una **herramienta de diagnóstico y soporte** para que R4/R5 decidan con contexto humano (por ejemplo, respetando avisos de viaje o vacaciones).

---

## 4. Fórmula exacta del Score General (0–100)

Implementada en `bot/reports.py` (`live_report`):

```text
Score (0–100) = (Producción × 0.85) + (Actividad efectiva × 0.15)
```

Donde:
- Todos los percentiles (`0..100`) se calculan **únicamente sobre el universo de cuentas principales** (excluyendo granjas).
- Cualquier métrica con valor `≤ 0` recibe **`0.0` puntos** (el sistema nunca regala puntos por un cero).

### 4.1 Bloque de Producción — 85% del Score

| Variable | Peso | Fuente | Justificación de su elección y peso |
|---|---:|---|---|
| **VS semanal** (`vs_sem`) | **25 pts** | `vs_snapshots` (semana ISO) | Es el objetivo colectivo semanal más importante de la alianza: define cofres, recompensas y victorias contra alianzas rivales. Por eso lleva el peso más alto. |
| **Contribución semanal** (`contrib_sem`) | **22 pts** | `member_metrics` (donaciones/ayudas) | Refleja disciplina constante durante toda la semana en tecnología y ayuda a aliados; es accesible por igual para F2P y ballenas. |
| **Combate (`ΔKills`)** | **15 pts** | `kills_ahora − kills_antes` | Premia la participación activa en peleas, rallies, Enemy Buster y SvS durante el periodo (en vez de vivir de kills históricos viejos). |
| **Progreso (`ΔPoder`)** | **10 pts** | `poder_ahora − poder_antes` | Mide crecimiento real de la cuenta durante la semana sin favorecer simplemente a quien ya empezó grande. |
| **Contribución diaria** (`contrib_dia`) | **8 pts** | `member_metrics` (día actual) | Captura el pulso reciente y evita que alguien sume el lunes y desaparezca el resto de la semana. |
| **VS acumulado 4 semanas** (`vs_4w`) | **5 pts** | `vs_snapshots` (ventana móvil 4 sem) | Aporta memoria de constancia mensual y amortigua una mala semana puntual sin eclipsar el rendimiento de la semana en curso. |

> **Total producción:** `25 + 22 + 15 + 10 + 8 + 5 = 85 pts`, normalizado a escala `0–100` (`prod_100`).

#### Reglas de justicia integradas en Producción
- **Protección de guerra (`ΔPoder < 0`):** si un jugador baja de poder pero tiene combate o aporte real (`ΔKills > 0`, percentil `VS ≥ 40` o percentil `Contrib sem ≥ 50`), su percentil de `ΔPoder` se fija en **`50.0` (neutral)** en lugar de `0`. Así, quemarse o perder tropas defendiendo a la alianza nunca arruina el Score.
- **Redistribución en días pacíficos:** si existe corte base semanal y **ningún** jugador principal registró `ΔKills > 0` en el periodo (días sin guerra), los `15 pts` de combate se redistribuyen automáticamente entre las demás métricas activas en lugar de premiar kills antiguos acumulados.
- **Protección de recién llegados (`Nuevo`):** si el `uid` no existía en el snapshot base de la semana, sus deltas `ΔPoder` y `ΔKills` se fijan en `0` para no inflar ni distorsionar sus números.

### 4.2 Bloque de Actividad Efectiva — 15% del Score

Primero se asigna una **Presencia base (`0..100`)**:
- **`100`**: en línea ahora, o `≥ 2h` (`120 min`) en la semana, o `0` días offline.
- **`60`**: entre `30 min` y `2h` en la semana, o `1` día offline.
- **`25`**: `2` días offline.
- **`0`**: `≥ 3` días offline.

Luego se modula por la producción real:

```text
Actividad efectiva = Presencia base × (Producción / 100)
```

**¿Por qué se multiplica en vez de sumarse aparte?**  
Si la presencia sumara puntos libres, una cuenta conectada 8 horas sin hacer VS ni donaciones sacaría 15 puntos gratis. Al multiplicarla por `Producción / 100`:
- Conectarse con **0 producción** aporta exactamente **`0` puntos**.
- Conectarse y producir alto desbloquea el 15% completo de constancia.

---

## 5. Estados automáticos (`Estado`) y motivo de pérdida de poder

Cada jugador recibe un diagnóstico evaluado en **orden estricto de prioridad**:

| Orden | Estado | Condición exacta | Interpretación |
|---:|---|---|---|
| 1 | **Granja** | Nombre con `farm`, `f4rm` o sufijo `-F` | Cuenta secundaria; excluida de la curva de percentiles. |
| 2 | **Nuevo** | Sin snapshot en el corte base semanal | Recién ingresado; observado sin penalizar deltas. |
| 3 | **Inactivo** | `≥ 3 días` offline, o (`≥ 2 días` off con `0 min` online y `Producción < 10%`) | Ausencia prolongada; revisar si dio aviso. |
| 4 | **Sin aporte** | Conectado/activo, **pero** (`Producción < 25%`, `VS sem < 200K`, `Contrib sem < 4K` y `ΔKills = 0`) **o** (`≥ 3h` online con `Producción < 25%` y `VS sem < 1M`) | Entra al juego pero no contribuye de forma medible. |
| 5 | **Élite** | `Score ≥ 75` | Motor principal de la alianza esa semana. |
| 6 | **Eficiente** | `Score ≥ 55` y `0 < tiempo online ≤ 3h` | Alto impacto en poco tiempo; eficiencia destacable. |
| 7 | **Activo** | `Score ≥ 50` | Cumple sólidamente con el estándar semanal. |
| 8 | **Medio** | `Score < 50` | Aporta parcialmente; con margen de mejora. |

### Etiqueta de pérdida de poder (`motivo_poder`)
Cuando un jugador (no nuevo, con corte base) presenta `ΔPoder < 0`:
- **`Guerra`:** tiene `ΔKills > 0` o `Producción ≥ 30%` (bajas por combate/defensa).
- **`Abandono`:** perdió poder sin combate ni producción relevante.

---

## 6. Panel Estado (`Status`), Informes (`Reports`), Ficha y Ex-miembros (`v1.0.22–v1.0.28`)

### 6.1 Pestaña Estado — KPIs internos y Duelo VS en vivo
- **6 tarjetas KPI dentro de tu alianza (`#pos / N` + barra proporcional):** `VS Hoy`, `VS Semana`, `Score General`, `Poder`, `Matanzas` y `Contribución`, calculados estrictamente respecto al roster interno de la alianza (no ranking global del servidor).
- **Duelo VS de hoy en vivo:** barra comparativa (`[TAG] X vs Rival Y`), ventaja/desventaja y Top 5 diario de la alianza (con manejo correcto del cambio de día UTC/hora del juego y reinicios diarios).
- **Salud de la alianza + eventos en vivo:** mosaico clickable (`Élite`, `Eficiente`, `Activo`, `Sin aporte`, `Inactivo`, `−Poder`) que abre directamente la pestaña **Informes** filtrada, junto al feed en vivo de acciones del `watch`.

### 6.2 Pestaña Informes — Tabla unificada y columna `Alianza` siempre visible
Columnas: `# | Jugador | Alianza | Rango | HQ | Estado | Score | Horas | Poder (+Δ) | Matanzas (+Δ) | Contrib. | VS sem | Off`.
- **Barra KPI clickable:** píldoras con conteos en vivo para filtrar en 1 clic (`Todos`, `Élite`, `Eficiente`, `Activo`, `Medio`, `Nuevo`, `Sin aporte`, `Inactivo`, `−Poder`, `Granjas`, `Ex-miembros`).
- **Columna `Alianza` siempre visible:** muestra el `[TAG]` de tu alianza en los miembros activos y el destino real en vivo (`[TAG]`, `Sin alianza`, `Baneado` o `—`) en los ex-miembros.
- **Ordenar y buscar por alianza:** haz clic en la cabecera **`Alianza`** para agrupar por tag; escribe en **`Buscar:`** un nombre, un tag de alianza, un nombre de alianza o un nombre nuevo (*rename*) para filtrar activos y ex-miembros al vuelo.
- **Exportar CSV:** genera `ranking/reporte_<semana>.csv` (incluye `alianza`, `poder_antes/ahora`, `kills_antes/ahora`, `sesiones`, `VS 4sem`, `score` general y el indicador complementario **`score_hq`**) o `ranking/ex_miembros_<semana>.csv` cuando el filtro **`Ex-miembros`** está activo.

### 6.3 Ficha detallada del jugador y copia en 1 clic
Disponible tanto en **Informes** como en **Actividad**:
- **Doble clic** o tecla **`Enter`** sobre cualquier jugador (activo o ex-miembro) abre la **Ficha del jugador**:
  - Cabecera con Rango, HQ, Estado, UID numérico y, en ex-miembros, un banner dorado **`📍 Ahora en:`** con su alianza actual, rango, HQ, poder, servidor y detección de cambio de nombre (`renombrado → NuevoNombre`).
  - 6 tarjetas KPI (`Score`, `Horas`, `Poder`, `Matanzas`, `Contrib.`, `VS sem`).
  - Dos tablas históricas lado a lado: **Historial de métricas** (Poder, Matanzas y Contribución diarios) e **Historial de Duelo VS** (Fecha, Tema, Score y Posición).
- **Menú contextual y portapapeles:** clic derecho en cualquier fila (o botones inferiores de la Ficha) para **Copiar nombre** (clave para nicks Unicode/CJK), **Copiar ficha** (resumen en 1 línea) o **Copiar historial**; pulsar **`Ctrl+C`** en la fila seleccionada copia el nombre exacto al instante.

### 6.4 Conservación de ex-miembros y rastreo de ubicación actual
- **Sin pérdida de datos ni distorsión del Score:** quienes salen o cambian de alianza se conservan en SQLite (`db.former_members`) con su último snapshot (`Rango`, `HQ`, `Poder`, `Matanzas`, `Contrib.`, `VS` de su última semana y fecha de última vista), excluidos de las curvas de miembros activos.
- **Consulta suave en vivo (`get.new.user.info`):** para ex-miembros con `uid` numérico real, el `watch` consulta **como máximo 1 UID desactualizado por ciclo (~45 s)** y guarda la caché **12 horas** en `former_locations` (sin ráfagas; la tabla se actualiza sola al llegar datos). También existe comando CLI bajo demanda:
  ```bash
  python -u bot/lastz_agent.py exloc [max_n] [--all]
  ```
- **Límite en registros históricos antiguos (`csv:`):** los registros importados de archivos OCR/CSV antiguos sin UID numérico conservan su historial pero muestran `—` en `Alianza` (todas las salidas registradas en vivo vía Frida sí tienen UID real).

---

## 7. Disparadores de reportes desde el chat

Sin exportar imágenes y sin usar LLM, puedes invocar reportes con `!` (o en el chat `r4r5` también como palabra suelta, ej. `reporte`, `top`, `metodo`) o mediante preguntas naturales claras:

| Comando (ES / EN) | Acceso | Qué devuelve |
|---|---|---|
| `!duelo` / `!duel` / `!vs hoy` / `!vs today` `[N]` | Todos (auto) / R4-R5 | Ranking del duelo de **hoy** (tema + marcador equipo vs rival + Top N) |
| `!vs [N]` | Todos (auto) / R4-R5 | Top semanal de VS — hasta 15 jugadores |
| `!reporte` / `!report` `[YYYY-Www]` | Solo R4/R5 y `me` | Resumen general (conteo por estado + Top 5 Score + Top 5 VS) |
| `!top [N]` | Solo R4/R5 y `me` | Top semanal por **Score 0–100** (Score, VS, Horas) — hasta 15 jugadores |
| `!sinaporte` / `!nooutput` | Solo R4/R5 y `me` | Jugadores conectados con ~0 producción + horas online |
| `!bajas` / `!poder` / `!loss` | Solo R4/R5 y `me` | Pérdida de poder total + desglose **Guerra** vs **Abandono** |
| `!inactivos` / `!inactive` | Solo R4/R5 y `me` | Jugadores inactivos con días offline |
| `!jugador` / `!player` `<nombre>` | Solo R4/R5 y `me` | Ficha en 1 línea (Rango, HQ, Estado, Score, Horas, Poder/Δ, Kills/Δ, Contrib, VS, Off). Si ya salió de la alianza, consulta el **histórico de ex-miembros** e incluye destino actual (`→ [TAG]` / `→ Sin alianza`) |
| `!metodo` / `!formula` / `!method` | Solo R4/R5 y `me` | Fórmula exacta del Score 0–100 y qué mide cada ranking |
| `!comandos` / `!cmds` | Solo R4/R5 y `me` | Lista rápida de comandos disponibles |

---

## 8. Exportación manual (`rank`) y scripts offline heredados

### `rank` — snapshot manual sin OCR
```bash
python -u lastz_agent.py rank
# poder=99  matanzas=99  diario=77  semanal=94  roster=99
```
Lee `allianceMembers` (`power`, `armyKill`) y `DailyAllianceDonaterRank` / `WeekAllianceDonaterRank` (`donaterRankList`), guardando en `ranking/historial/<fecha>/`, `ranking/miembros_todos.csv` y `member_metrics` en `ranking/lastz.db`.

### Pipeline offline de baremo de cargos (`informe_domingo.py` + `vrtx.py`)
Además del **Score General en vivo (`0–100`)** del dashboard y los comandos de chat, el repositorio conserva los scripts semanales offline en `ranking/`:
```bash
cd ranking
python -u informe_domingo.py   # baremo de cargos + correo.txt + rachas
python -u vrtx.py              # tabla de esfuerzo semanal absoluto estilo VRTX
```
El baremo offline de `informe_domingo.py` usa pesos propios configurables en `ponderacion.csv` (`30·pct_vs + 25·pct_semanal + 20·pct_kills + 10·actividad + 10·pct_poder + 5·pct_diaria`), `rachas.csv` (semanas consecutivas bajo el umbral) y `excepciones.csv` (local, gitignored). **No confundirlo** con el Score en vivo `0–100` (`85% Producción + 15% Actividad efectiva`) mostrado en el dashboard y en `!top` / `!reporte`.
