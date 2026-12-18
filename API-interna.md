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
