# Alliance Scoring Methodology & Reports

> **Versión en español:** [[Ranking y baremo]]

## 1. Preamble

In a competitive *Last Z: Survival Shooter* alliance, judging members solely by **raw Combat Power (CP)** or **hours logged in** leads to unfair outcomes:

- A high-power HQ that skips Alliance Duel (VS) and tech donations does not carry the team in war.
- Leaving the game open AFK inflates online time without producing real value.
- A player with limited free time who consistently hits VS milestones, donates, and fights contributes far more than someone online all day doing nothing.
- Fighters who lose troops defending the alliance or fighting in SvS drop in Combat Power—penalizing power loss would discourage fighting.

The `lastz-companion` tracking model was designed to answer one practical, fair question with objective data: **"You logged in—what did you actually contribute?"**

## 2. Objectives

1. **Fairness across all account sizes:** evaluate effort through percentiles among main accounts so disciplined mid-sized and F2P players can rank alongside top spenders.
2. **Full transparency:** give R4/R5 officers and members an open, verifiable formula behind every **Score (0–100)** and **Status** label.
3. **Reward real output over AFK time:** tie activity credit directly to actual production (*Effective Activity*).
4. **Protect fighters and newcomers:** separate **War** power losses from **Abandonment/Drop**, and shield newly joined members without a weekly baseline.
5. **UID-tracked history with zero manual screenshots:** store automated snapshots in **SQLite (`ranking/lastz.db`)** keyed by `uid` (immune to name changes).

## 3. Scope & Limitations

### What the model DOES cover
- **Live, verifiable in-game metrics:** Weekly VS, 4-week rolling VS, weekly & daily alliance contribution, period deltas (`ΔPower` and `ΔKills`) vs. the weekly baseline snapshot, HQ level, alliance rank, offline days, and online hours/sessions.
- **Automatic farm separation (`Farm` / `F4rm` / `-F`):** farms are excluded from the percentile pool so they never distort main-account curves.
- **ISO week history (`YYYY-Www`):** viewable in the dashboard **Reports** tab, exportable to CSV, and queryable on demand from R4/R5 chat (`!report`, `!top`, `!method`, etc.).

### What the model DOES NOT cover (boundaries)
- It cannot measure voice/chat leadership, diplomacy, rally calling, organizational work, or personal reasons for temporary absence.
- **It never kicks or demotes automatically:** Score and Status are **decision-support diagnostics** for R4/R5 officers, who apply human judgment (e.g., honoring travel/vacation notices).

---

## 4. Exact Overall Score Formula (0–100)

Implemented in `bot/reports.py` (`live_report`):

```text
Score (0–100) = (Output × 0.85) + (Effective Activity × 0.15)
```

Core rules:
- Every percentile (`0..100`) is computed **strictly against main accounts** (farms excluded from the curve).
- Any metric `≤ 0` scores **`0.0` points** (no free points for zero output).

### 4.1 Output Block — 85% of Score

| Variable | Weight | Source | Design Rationale |
|---|---:|---|---|
| **Weekly VS** (`vs_sem`) | **25 pts** | `vs_snapshots` (ISO week) | Primary collective weekly objective—drives alliance chests, rewards, and Duel wins, hence the highest weight. |
| **Weekly Alliance Contrib** (`contrib_sem`) | **22 pts** | `member_metrics` (tech/help) | Measures steady week-long participation in alliance tech and help; equally accessible to F2P and whales. |
| **Combat (`ΔKills`)** | **15 pts** | `kills_now − kills_before` | Rewards active fighting in rallies, Enemy Buster, and SvS during the period (rather than coasting on old lifetime kills). |
| **Growth (`ΔPower`)** | **10 pts** | `power_now − power_before` | Tracks actual weekly account growth instead of rewarding sheer starting size. |
| **Daily Contrib** (`contrib_dia`) | **8 pts** | `member_metrics` (current day) | Captures recent momentum so someone cannot score on Monday and vanish all week. |
| **4-Week Rolling VS** (`vs_4w`) | **5 pts** | `vs_snapshots` (4-week window) | Adds monthly consistency memory and cushions a single off-week without overshadowing current performance. |

> **Total Output weight:** `25 + 22 + 15 + 10 + 8 + 5 = 85 pts`, normalized to a `0–100` scale (`prod_100`).

#### Built-in Fairness Safeguards
- **War Protection (`ΔPower < 0`):** If a player loses power while actively fighting or contributing (`ΔKills > 0`, `Weekly VS ≥ 40th pct`, or `Weekly Contrib ≥ 50th pct`), their `ΔPower` percentile is set to **`50.0` (neutral)** instead of `0`. Fighters are never punished for losing troops in war.
- **Peaceful-Period Redistribution:** When a weekly baseline exists and **no** main account recorded `ΔKills > 0` during the period, the `15 pts` combat weight automatically redistributes across the active output metrics instead of rewarding old cumulative kills.
- **Newcomer Protection (`New`):** Members whose `uid` was not present in the week's baseline snapshot get `ΔPower = 0` and `ΔKills = 0` so their numbers are never artificially inflated or penalized.

### 4.2 Effective Activity Block — 15% of Score

First, a **Raw Presence** score (`0..100`) is assigned:
- **`100`**: currently online, or `≥ 2h` (`120 min`) this week, or `0` days offline.
- **`60`**: `30m–2h` online this week, or `1` day offline.
- **`25`**: `2` days offline.
- **`0`**: `≥ 3` days offline.

Then it is modulated by real Output:

```text
Effective Activity = Raw Presence × (Output / 100)
```

**Why multiply instead of adding flat activity points?**  
If online time gave flat points, an AFK account logged in for 8 hours with zero VS or contribution would get 15 free points. Multiplying by `Output / 100` ensures:
- Being online with **0 output** adds **`0` points**.
- Being online **and** producing unlocks the full 15% consistency bonus.

---

## 5. Automatic Status Labels (`Status`) & Power Loss Tags

Evaluated in **strict priority order**:

| Priority | Status | Exact Condition | Meaning |
|---:|---|---|---|
| 1 | **Farm** | Name matches `farm`, `f4rm`, or `-F` suffix | Alt/farm account; excluded from the percentile pool. |
| 2 | **New** | Not present in the weekly baseline snapshot | Newly joined; protected from delta distortion. |
| 3 | **Inactive** | `≥ 3 days` offline, OR (`≥ 2 days` off with `0 min` online and `Output < 10%`) | Extended absence; check if excused. |
| 4 | **No output** | Connected/active, **but** (`Output < 25%`, `Weekly VS < 200K`, `Weekly Contrib < 4K`, and `ΔKills = 0`) **OR** (`≥ 3h` online with `Output < 25%` and `Weekly VS < 1M`) | Logging in without measurable alliance contribution. |
| 5 | **Elite** | `Score ≥ 75` | Top weekly driver of the alliance. |
| 6 | **Efficient** | `Score ≥ 55` and `0 < online time ≤ 3h` | High impact in limited play time. |
| 7 | **Active** | `Score ≥ 50` | Solidly meeting weekly standards. |
| 8 | **Mid** | `Score < 50` | Contributing, with room to grow. |

### Power Loss Reason (`motivo_poder`)
For non-new members with a baseline and `ΔPower < 0`:
- **`War`:** `ΔKills > 0` or `Output ≥ 30%` (troop losses from fighting/defense).
- **`Drop`:** power dropped without combat or meaningful output.

---

## 6. Chat Report Commands (R4/R5 & Public Duel)

In the R4/R5 room, commands work both with `!` and as bare words (`report`, `top`, `method`):

| Command (EN / ES) | Access | Output |
|---|---|---|
| `!duel` / `!duelo` / `!vs today` `[N]` | Public (auto) / R4-R5 | **Today's Duel** scoreboard (Us vs Rival + top N) |
| `!vs [N]` | Public (auto) / R4-R5 | Weekly VS Top N (up to 15) |
| `!report` / `!reporte` `[YYYY-Www]` | R4/R5 & `me` | Executive weekly summary (Status counts + Top 5 Score + Top 5 VS) |
| `!top [N]` | R4/R5 & `me` | Top N by **0–100 Score** (Score, Weekly VS, Online hours) |
| `!nooutput` / `!sinaporte` | R4/R5 & `me` | Connected players with little/no output |
| `!loss` / `!bajas` | R4/R5 & `me` | Total power drop + **War** vs **Drop** breakdown |
| `!inactive` / `!inactivos` | R4/R5 & `me` | Inactive members with days offline |
| `!player` / `!jugador` `<name>` | R4/R5 & `me` | 1-line member card (Rank, HQ, Status, Score, Hours, Power/Δ, Kills/Δ, Contrib, VS, Off) |
| `!method` / `!metodo` / `!formula` | R4/R5 & `me` | Exact 0–100 Score formula directly from code |
| `!cmds` / `!comandos` | R4/R5 & `me` | Quick command list |

> **CSV Export note:** Exporting from the dashboard (`ranking/reporte_<week>.csv`) includes the full breakdown plus the complementary HQ-scaled metric `score_hq` (`(pts_kills + pts_vs4w + pts_vs1w + pts_contrib) × HQ`, normalized `0–100`).
