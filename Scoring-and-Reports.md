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

## 6. Status Dashboard KPIs & Today's VS Duel (`v1.0.22–v1.0.24`)

The **Status** tab gives you an instant personal & alliance command center:
- **6 Alliance-Only KPI Cards (`#rank / N` + progress bar):** `VS Today`, `VS Week`, `Overall Score`, `Power`, `Kills`, and `Contribution` — ranked strictly inside your alliance (never distorted by global server leaderboards).
- **Live Today's VS Duel:** proportional tug-of-war bar (`[TAG] X vs Rival Y`), leading/behind delta, and live Alliance Top 5 (automatically selecting the latest UTC/game-day snapshot and honoring daily VS resets).
- **Clickable Alliance Health + Live Watch Events:** one-click status tiles (`Elite`, `Efficient`, `Active`, `No output`, `Inactive`, `-Power`) jump directly to the filtered **Reports** view, paired with a live feed of recent watch actions.

---

## 7. Reports Table, `Alliance` Column, Player Card & Former-Member Tracking (`v1.0.25–v1.0.28`)

### 7.1 Reports Table & Always-Visible `Alliance` Column
Columns: `# | Player | Alliance | Rank | HQ | Status | Score | Hours | Power (+Δ) | Kills (+Δ) | Contrib. | VS wk | Off`.
- **Clickable KPI Status Bar:** 1-click pills above the table (`All`, `Elite`, `Efficient`, `Active`, `Mid`, `New`, `No output`, `Inactive`, `-Power`, `Farms`, `Former`) with live counts and active highlight.
- **Always-visible `Alliance` column:** displays your alliance `[TAG]` for active members and the live destination (`[TAG]`, `No alliance`, `Banned`, or `—`) for former members.
- **Sort & Search by Alliance:** click the **`Alliance`** header to group players by tag; type any player name, alliance `[TAG]`, alliance name, or post-rename nick into **Search** to filter across both active and former members automatically.
- **CSV Export:** exports `ranking/reporte_<week>.csv` (including `alianza`, full deltas, sessions, 4-week VS, `score`, and the complementary HQ-scaled metric `score_hq`), or `ranking/ex_miembros_<week>.csv` when the **`Former`** filter is active.

### 7.2 Interactive Player Detail Card & 1-Click Copy
Available from both **Reports** and **Activity**:
- **Double-click** or press **`Enter`** on any player (active or former) to open their **Player Detail Card**:
  - Header with Rank, HQ, Status badge, numeric UID, and (for former members) a gold **`📍 Now in:`** banner showing current alliance, rank, HQ, power, server, and rename detection (`renamed → NewName`).
  - 6 KPI cards (`Score`, `Hours`, `Power`, `Kills`, `Contrib.`, `VS wk`).
  - Two side-by-side historical tables: **Metrics History** (daily Power, Kills, Contribution) and **VS Duel History** (daily Date, Theme, Score, Rank).
- **Clipboard & Context Menu:** right-click any row (or use the Player Card footer buttons) to **Copy Name** (essential for Unicode/CJK nicks), **Copy Summary** (1-line card), or **Copy History**; pressing **`Ctrl+C`** on any selected row copies the exact player name immediately.

### 7.3 Former-Member History & Live Current Location Tracking
- **Zero data loss, zero curve distortion:** players who leave or transfer out are automatically preserved in SQLite (`db.former_members`) with their last recorded snapshot (`Rank`, `HQ`, `Power`, `Kills`, `Contrib.`, last-week `VS`, and last seen date) while remaining strictly excluded from active alliance percentiles.
- **Gentle live location tracking (`get.new.user.info`):** for former members with a real numeric `uid`, the watch daemon refreshes **at most 1 stale UID per claim cycle (~45s)** and caches results for **12 hours** in `former_locations` (zero bursts; auto-updates the Reports table as lookups arrive). You can also run a gentle on-demand refresh via CLI:
  ```bash
  python -u bot/lastz_agent.py exloc [max_n] [--all]
  ```
- **Legacy CSV boundary:** historical records imported from old OCR/CSV files (stored with synthetic `csv:` IDs) have no numeric game UID, so they preserve their historical snapshot and display `—` in `Alliance` (all departures captured live via Frida have real numeric UIDs).

---

## 8. Chat Report Commands (R4/R5 & Public Duel)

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
| `!player` / `!jugador` `<name>` | R4/R5 & `me` | 1-line member card (Rank, HQ, Status, Score, Hours, Power/Δ, Kills/Δ, Contrib, VS, Off). Automatically falls back to **former members** with live destination (`→ [TAG]` / `→ No alliance`) |
| `!method` / `!metodo` / `!formula` | R4/R5 & `me` | Exact 0–100 Score formula directly from code |
| `!cmds` / `!comandos` | R4/R5 & `me` | Quick command list |

> **CSV Export note:** Exporting from the dashboard (`ranking/reporte_<week>.csv`) includes the `alianza` column and full breakdown plus the complementary HQ-scaled metric `score_hq` (`(pts_kills + pts_vs4w + pts_vs1w + pts_contrib) × HQ`, normalized `0–100`).
