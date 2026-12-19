# API interna del juego

La referencia completa vive en [`bot/game_api.md`](https://github.com/tremolgraterol/lastz-companion/blob/main/bot/game_api.md) —
todo lo ahí documentado fue **verificado en juego real**. Esta página resume
la superficie y cómo extenderla.

## Modelo de acceso

Todo cuelga de `DataCenter.<Manager>` (singletons Lua) y los mensajes de red
van por `SFSNetwork.SendMessage(MsgDefines.X, params...)`.

```lua
local m = DataCenter.AllianceGiftDataManager
return tostring(m.giftNum)                     -- leer estado
pcall(SFSNetwork.SendMessage,                  -- actuar
      MsgDefines.AllianceReceiveAllGift)
```

## Managers verificados

| Manager | Para qué |
|---------|----------|
| `AllianceScienceDataManager` | Donación tech: `useNum`, `maxNum`, `recommendId` |
| `AllianceHelpDataManager` | `otherHelpInfoList` (ayudables), `myHelpInfoList` (tuyas), `helpNum` |
| `RadarCenterDataManager` | `events`: `uuid`, `state`, `endTime`, `rewardList` |
| `MailFacade` / `MailDataManager` | Correo V4 por grupos (`_rewardManager`, `_groupManager`) |
| `AllianceGiftDataManager` | `giftNum`, `giftInfoList` |
| `AllianceMemberDataManager` | `allianceMembers`, `donaterRankList`, `r4orR5List` |
| `AllianceShopDataManager` | `accPoint` (tu moneda de tienda — sube por regalos, no por ayudar/donar), `alliancePoint` (pool), `allianceBagList` |
| `HospitalManager` | `IsHaveInjuredSolider()`, `GetHospitalCount()/MaxCount`, `allHospital` {armyId→{dead=espera, heal=en cura}}, `helpNum` |
| `QueueDataManager` | `GetQueueByType(NewQueueType.Hospital)` → `uuid` (!), `funcUuid`, `isHelped`, `IsEnd()`, `startTime`, `endTime` |
| `BuildManager` | `UseNewResBatchCollect()` — recolección de burbujas |
| `ChatInterface` / `ChatManager2` | Leer salas, enviar mensajes, roomIds |
| `VIPManager`, `DailyTaskManager`, `TaskManager` | Claims diarios |

## Mensajes clave verificados

| `MsgDefines.*` | Efecto |
|----------------|--------|
| `AlScienceDonate` + `recommendId` | Donar tech |
| `AllianceRenderHelp` + `helpId` | Ayudar una solicitud (el flujo real del botón) |
| `BatchDetectEventRewardReceive` + `{uuids}` | Claim batch de radar (tabla Lua, no SFSArray) |
| `AllianceReceiveAllGift` | Todos los regalos → `giftNum=0` |
| `DailyAllianceDonaterRank` / `WeekAllianceDonaterRank` | Pide ranking de contribución → aterriza en `donaterRankList` |
| `MailGetMutiV4` + `0,50,'0'` | Refresca lista de correo |
| `DailyQuestGetAllReward`, `VipGetEveryDayReward`, `ReceiveBattlePassAllReward`, `PveTaskRewardGetAll`, `TaskRewardGetDayAct` | Claims diarios sin params |

### Hospital (mensajes crudos por nombre, capturados con sniffer)

| Mensaje | Params | Efecto |
|---------|--------|--------|
| `hospital.cure` | `{arr={[armyId]=healNum,...}, gold=0}` | Encola lote de curación — `arr` es **mapa id→num**, no array de objetos |
| `al.call.help` | `q.uuid, 1, 3, '1;0'` | Pide ayuda de alianza para la cola |
| `queue.finish` | `{uuid=q.uuid}` | Cobra la cola terminada (`IsEnd`) |
| `queue.ccd.m.new` | `{isGold=0, qUUID=q.uuid, itemIDs='200241;6'}` | Acelera cola con items (no lo usa el bot) |

⚠️ La cola Hospital tiene **`uuid` y `funcUuid` distintos** — los mensajes usan `uuid`.

### Push entrantes (server → cliente)

El dispatcher es `SFSNetwork.HandleMessage` → `*Message.HandleMessage` →
método del manager. Hooks instalados en `QueueDataManager` (los usan los
ciclos del watch):

| Push | Handler manager | Uso del bot |
|------|-----------------|-------------|
| `push.queue.update` | `QueueFinishHandle` | Cola terminó → `queue.finish` + `hospital.cure` al instante |
| `push.queue.add` | `UpdateQueueData` | Cola nueva → `SendCallHelp` (ayuda al instante) |
| `push.queue.del` | `DeleteQueueByUuid` | Cola eliminada (tras cobro) |
| `push.al.help.new` / `.update.batch` | `AllianceHelpDataManager` | Solicitudes de ayuda de aliados |
| `push.building.info`, `push.item.add`, `user.res.syn.new.batch` | varios | Sync de edificios/items/recursos |

Reacción por eventos ~0s, sin polling; detalle en `game_api.md` §6.4 y §11.

⚠️ `AlHelpAll` **no funciona sin tarjeta mensual** — es el auto-help premium.
El mecanismo manual es `AllianceRenderHelp` por cada `helpId`.

## Enums útiles

- `DetectEventState`: 0=en curso, 1=terminado (reclamable), 2=cobrado, 3=expirado, 4=oculto
- `MailInternalGroup`: 1..18 (system, report, gather, alliance, favor, scout, resSupport, monster, battle, blackKnight, duel, trucks, activity, season, recharge, destroyBuild)
- Rangos de alianza: 1-5 (5=R5 líder)

## Cómo documentar algo nuevo

1. Busca el manager/mensaje en los `luac` extraídos o sonda en vivo:
   ```lua
   -- listar funciones de un manager
   local mt = getmetatable(DataCenter.X).__index
   local fns = {} for k,v in pairs(mt) do if type(v)=='function' then fns[#fns+1]=k end end
   return table.concat(fns,',')
   ```
2. Prueba el flujo en vivo con `exec` — **verifícalo antes de documentarlo**.
3. Añade la entrada a `bot/game_api.md` → queda disponible para `do` y para
   cualquier contribuidor.
4. Si es estable, súbelo a un comando `LUA_*` fijo + paso en `daily`/`watch`.

### Sniffer de mensajes (cuando el formato no sale a la fuerza)

Si un mensaje se envía sin error pero el server lo ignora (~15 formatos
fallidos con `hospital.cure`), captura el envío REAL de la UI con un wrapper:

```lua
_G.__sniff_log = {}
local orig = SFSNetwork.SendMessage
SFSNetwork.SendMessage = function(...)
  local a = {...}
  pcall(function()
    local str = ''
    for i,v in ipairs(a) do
      if type(v)=='table' then
        local parts={}
        for k,vv in pairs(v) do parts[#parts+1]=tostring(k)..'='..tostring(vv) end
        str=str..i..':{'..table.concat(parts,',')..'} '
      else str=str..i..':'..tostring(v)..' ' end
    end
    _G.__sniff_log[#_G.__sniff_log+1] = str
  end)
  return orig(...)
end
```

Haz la acción a mano en la UI, luego `exec "return table.concat(_G.__sniff_log,' | ')"`.
El buffer persiste en `_G` aunque te desconectes — los `print` en cambio
solo llegan mientras hay un agente attachado. Se limpia al reiniciar el juego.
