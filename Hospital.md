# Hospital — curación automática de heridos

El `watch` mantiene el hospital trabajando en lotes todo el día: cobra la cola terminada, encola el siguiente lote de heridos y pide ayuda de alianza para acelerarlo — sin tocar la UI.

```bash
python -u lastz_agent.py heal     # también manual: fuerza el ciclo ahora
```

## El ciclo que ejecuta

Disparado por **eventos** (hooks en los handlers de push — reacción ~0s), con un barrido de respaldo cada 60s:

```
push.queue.update (cola terminó) → queue.finish {uuid}        (cobra las tropas)
                                 → hospital.cure {arr, gold=0} (encola el lote)
push.queue.add    (cola nueva)   → SendCallHelp(uuid,1,itemId) (pide ayuda)
```

- **Lotes por ejército**: `{107207=100, 107107=32, 107007=42}` — cola natural de **~2h** pensada para que las ayudas de alianza la reduzcan gratis.
- **Reintento auto-curativo de ayuda**: `__help_sent` guarda timestamp y reintenta cada 60s mientras `isHelped == 0` (evita colas huérfanas si el primer `SendCallHelp` cayó antes de tiempo).
- **Aceleradores opcionales (`heal_speedup` / `vs_day_speedups`)**:
  - `heal_speedup` (activable/desactivable en **Configuración / Settings**) usa aceleradores de curación (`type2=4`) vía `queue.ccd.m.new`. Si prefieres guardar todos tus aceleradores para el viernes (VS Día 5 — Crecimiento) o combate, desmarca *"Acelerar curas del hospital con speedups"* en **Configuración**.
  - `vs_day_speedups` aplica aceleradores automáticamente en días VS (miércoles ciencia / viernes crecimiento).
- **Dedup por uuid/endTime**: `_G.__fin_sent` evita doble cobro y `_G.__su_sent` (keyed por `uuid -> endTime`) reaplica solo cuando la cola avanza.

## Estado que lee

| Fuente | Campo | Significado |
|--------|-------|-------------|
| `HospitalManager` | `IsHaveInjuredSolider()` | hay heridos |
| `HospitalManager` | `allHospital[id]` | `{dead=esperando cura, heal=en tratamiento}` |
| `HospitalManager` | `GetHospitalCount() / MaxCount()` | ocupación / capacidad |
| `QueueDataManager` (type 3) | `uuid` | id para los mensajes de cola |
| `QueueDataManager` (type 3) | `isHelped`, `IsEnd()` | ayuda pedida / cola lista para cobrar |

## Cómo se descubrió (sniffer)

`hospital.cure` resistió ~15 formatos probados a ciegas — el server acepta el mensaje y lo **ignora en silencio** cuando el schema no coincide. Al envolver `SFSNetwork.SendMessage` se capturó el formato real:

```
hospital.cure  →  {arr={107107=32, 107207=100, 107007=42}, gold=0}
```

La clave: `arr` es un **mapa `armyId → cantidad`**, no un array de objetos.

## Trampas conocidas

- **`uuid` ≠ `funcUuid`**: todos los mensajes (`al.call.help`, `queue.finish`, `queue.ccd.m.new`) van con **`uuid`**.
- El retorno de `SendMessage` es un seq-id, **no** una confirmación — verificar siempre en `allHospital` (`dead` baja, `heal` sube).
- `dead` es el nombre interno de "heridos esperando cura", no bajas definitivas.
