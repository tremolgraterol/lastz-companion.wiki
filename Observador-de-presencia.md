# Observador de presencia

El `watch` toma un snapshot de `allianceMembers.online` cada ~15s y registra
cada transición conectar/desconectar. Con días de datos construye el mapa
horario de tu alianza.

## Datos

Log append-only: `ranking/presencia_log.csv`

```csv
ts,uid,nombre,evento
2026-12-18T05:00:18,1000001...0101,PlayerA,base
2026-12-18T04:56:53,1000002...0101,PlayerB,conecto
2026-12-18T04:56:53,1000003...0101,PlayerC,desconecto
```

Eventos: `conecto`, `desconecto`, `base` (estaba online cuando arrancó el
watch — para reconstruir sesiones completas).

## El informe

```bash
python -u lastz_agent.py presencia
```

```
=== conexiones por hora ===          → histograma 24h de eventos 'conecto'
=== conexiones por dia x franja ===  → Lun-Dom × 00-06/06-12/12-18/18-24
=== solapamiento con <tú> ===        → minutos compartidos online + % 
=== por usuario ===                  → sesiones, min online, horas típicas
```

### Cómo se calcula el solapamiento

`_sessions()` reconstruye sesiones por miembro: `conecto`/`base` abre,
`desconecto` cierra; una sesión abierta cuenta hasta ahora. Después cruza
tus sesiones con las de cada uno → minutos compartidos y % de tu tiempo.

## Usos prácticos

- **¿Cuándo programar rallies/guerras?** → el histograma 24h te dice la
  hora pico real de tu alianza, no la que crees.
- **¿Dónde vive tu gente?** → bloques LATAM (tarde/noche UTC), Europa
  (mañana UTC), Asia (madrugada UTC) se ven claros en pocos días.
- **¿Quién te cubre?** → solapamiento: quién está cuando tú estás — para
  delegar ayudas, defensa, o saber a quién pedirle recursos.
- **¿Quién es fantasma?** → "por usuario" ordenado por minutos online —
  los que nunca aparecen son candidatos a la cola de expulsión.

## Notas

- Solo registra mientras el `watch` corre — si el juego se cierra, hay
  huecos (se ven como sesiones cortadas, no como datos falsos).
- El log es acumulativo y no se borra — cuanto más tiempo, mejor el mapa.
- Privacidad: el CSV tiene nombres de miembros — está gitignored.
