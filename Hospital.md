# Hospital — curación automática de heridos

El `watch` mantiene el hospital trabajando en lotes todo el día: cobra la
cola terminada, encola el siguiente lote de heridos y pide ayuda de alianza
para acelerarlo — sin tocar la UI.

```bash
python -u lastz_agent.py heal     # también solo: fuerza el ciclo ahora
```

## El ciclo que ejecuta

```
cola terminada (IsEnd)?  → queue.finish {uuid}        (cobra las tropas curadas)
ejércitos con heal == 0  → hospital.cure {arr, gold=0} (encola el siguiente lote)
cola nueva               → al.call.help uuid,1,3,'1;0' (pide ayuda de alianza)
```

- **Lotes por ejército**: `{107207=100, 107107=32, 107007=42}` — replican la
  selección manual del usuario; la cola resultante dura **~2h natural**
  (medido: `endTime - startTime` = 7,228,999 ms).
- Si la cola corre pero `isHelped == 0`, pide la ayuda aunque no haya lote
  nuevo (cubre lotes encolados a mano).
- Los items de aceleración (`queue.ccd.m.new`) **no se usan** — la cola corre
  su tiempo natural. Eso es una decisión deliberada: no gasta tus items.

## Estado que lee

| Fuente | Campo | Significado |
|--------|-------|-------------|
| `HospitalManager` | `IsHaveInjuredSolider()` | hay heridos |
| `HospitalManager` | `allHospital[id]` | `{dead=esperando cura, heal=en tratamiento}` |
| `HospitalManager` | `GetHospitalCount() / MaxCount()` | ocupación / capacidad |
| `QueueDataManager` (type 3) | `uuid` | id para los mensajes de cola |
| `QueueDataManager` (type 3) | `isHelped`, `IsEnd()` | ayuda pedida / cola lista para cobrar |

## Cómo se descubrió (sniffer)

`hospital.cure` resistió ~15 formatos probados a ciegas — el server acepta el
mensaje y lo **ignora en silencio** cuando el schema no coincide. La solución
fue envolver `SFSNetwork.SendMessage` grabando los args reales al pulsar
"Curar" en la UI:

```
hospital.cure  →  {arr={107107=32, 107207=100, 107007=42}, gold=0}
```

La clave: `arr` es un **mapa `armyId → cantidad`**, no un array de objetos.
La técnica quedó documentada y reusable — ver [[API interna]] § sniffer.

## Trampas conocidas

- **`uuid` ≠ `funcUuid`**: la cola tiene dos uuids distintos. Todos los
  mensajes (`al.call.help`, `queue.finish`, `queue.ccd.m.new`) van con
  **`uuid`** — enviar `funcUuid` falla en silencio.
- El retorno de `SendMessage` es un seq-id, **no** una confirmación — el
  server puede ignorar el mensaje. Verificar siempre el efecto leyendo
  `allHospital` (`dead` debe bajar, `heal` subir).
- `dead` es el nombre interno de "heridos esperando cura" — no son muertos
  permanentes (verificado: bajan exactamente en los lotes curados).

## Notas

- Corre dentro del ciclo del `watch` (~45s) — con `auto_bot` es totalmente
  autónomo: el hospital nunca queda idle mientras haya heridos.
- Si cambias de ritmo (lotes más grandes/pequeños), edita `LUA_HEAL` en
  `bot/lastz_agent.py` — el mapa `batch` define los tamaños por `armyId`.
