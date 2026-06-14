# CSP-TWCT Benchmark

This repository provides the benchmark dataset for the Crane Scheduling Problem
with Time Windows and Continuous Task Chains (CSP-TWCT).

The benchmark is distributed as a single SQLite database:

- `Crane_TWCT.db`

The database contains real-production-derived crane scheduling cases. Each case
describes one independent scheduling instance with heterogeneous cranes,
time-window-constrained transport tasks, continuous-task-chain relations, hoist
positions, bay length, and safety-distance settings.

## Dataset Overview

- Storage format: SQLite.
- Public tables: `cases`, `cranes`, `tasks`, and `hoist_positions`.
- Selected production layouts: `10`.
- Task sizes per layout: `10, 30, 60, 100, 150, 200`.
- Total benchmark cases: `60`.
- Total tasks: `5500`.
- Total cranes: `252`.
- Total hoist positions: `1356`.
- Default safety distance: `8.0 m`.
- Truncation rule: take the first `N` tasks from the original task order; no
  random sampling is used.
- Dangling predecessor/successor links outside the truncated subset are removed.

## Problem Scope

CSP-TWCT considers crane scheduling on a shared rail with continuous time and
continuous spatial coordinates. The main constraints are:

1. Crane order on the rail must remain unchanged at all times.
2. A task can start only after its release time; due-time violation is allowed
   and counted as delay.
3. Consecutive tasks in a continuous-task chain must be processed by the same
   crane without interruption.
4. A minimum safety distance must be maintained between adjacent cranes.
5. Cranes and tasks are heterogeneous; a crane can process only compatible task
   types.

The benchmark is intended for comparing assignment and conflict-free path
planning methods under the same feasibility and objective definitions.

## Selected Layouts

| code | industrial source | cranes | parent tasks | bay length | safety gap |
|---|---|---:|---:|---:|---:|
| C2-B01 | 07cisdi-nanggang-001-bay1 | 2 | 718 | 319.63 | 8.0 |
| C2-B02 | 08cisdi-xingdachang-001-bay1 | 2 | 804 | 272.00 | 8.0 |
| C3-B01 | 00cisdi-liyuan-001he1-bay2 | 3 | 406 | 350.24 | 8.0 |
| C3-B02 | 07cisdi-nanggang-001-bay2 | 3 | 849 | 389.65 | 8.0 |
| C4-B01 | 02cisdi-rizhao-00-bay1 | 4 | 466 | 265.00 | 8.0 |
| C4-B02 | 06cisdi-hanggang-001-bay1 | 4 | 506 | 330.60 | 8.0 |
| C5-B01 | 05cisdi-dagang-001-bay1 | 5 | 524 | 332.20 | 8.0 |
| C5-B02 | 11cisdi-shangangdemo-h1008v3-bay2 | 5 | 836 | 603.00 | 8.0 |
| C7-B01 | 01cisdi-desheng-001-bay1 | 7 | 1029 | 280.00 | 8.0 |
| C7-B02 | 01cisdi-desheng-002-bay1 | 7 | 1029 | 280.00 | 8.0 |

Each layout is truncated to six task sizes: `10`, `30`, `60`, `100`, `150`,
and `200`, giving 60 benchmark cases in total.

## Database Schema

### `cases`

Case-level metadata.

| column | description |
|---|---|
| `case_id` | Unique case identifier. |
| `bay_code` | Layout code, e.g., `C3-B01`. |
| `parent_case_id` | Original industrial case identifier. |
| `factory_name` | Source factory/project name. |
| `crane_count` | Number of cranes in the case. |
| `task_count` | Number of two-point tasks in the truncated case. |
| `parent_task_count` | Number of parent tasks in the original layout. |
| `internal_chain_links` | Number of continuous-task links retained after truncation. |
| `track_min`, `track_max` | Rail coordinate range. |
| `bay_length` | Bay length used by the scheduling instance. |
| `safety_gap` | Minimum safety distance between adjacent cranes. |
| `coordinate_max` | Maximum coordinate used for normalization or plotting. |
| `travel_speed` | Default crane travel speed. |
| `hoist_time`, `drop_time` | Constant lifting and dropping times. |

### `cranes`

Crane-level data.

| column | description |
|---|---|
| `case_id` | Case identifier. |
| `bar_id` | Original crane/bar identifier. |
| `crane_id` | Consecutive crane index in the case. |
| `left_limit`, `right_limit` | Feasible rail limits. |
| `left_range`, `right_range` | Original operating range. |
| `types` | Compatible task types. |
| `position` | Initial crane position. |

### `tasks`

Two-point transport tasks.

| column | description |
|---|---|
| `case_id` | Case identifier. |
| `task_id` | Task identifier within the case. |
| `bar_id` | Original task/bar identifier. |
| `source_machine`, `target_machine` | Source and target hoist/machine IDs. |
| `pos_s`, `pos_e` | Source and target coordinates. |
| `task_type` | Required task type. |
| `release_time`, `due_time` | Time window lower and upper bounds. |
| `duration` | Nominal transport duration. |
| `predecessor_task_id`, `successor_task_id` | Continuous-task-chain links, if any. |

### `hoist_positions`

Coordinate dictionary for hoist or machine positions.

| column | description |
|---|---|
| `case_id` | Case identifier. |
| `machine_id` | Hoist/machine identifier. |
| `machine_name` | Optional human-readable machine name. |
| `x` | Rail coordinate. |

## Quick Start

```python
import sqlite3

con = sqlite3.connect("Crane_TWCT.db")
cur = con.cursor()

print(cur.execute("SELECT COUNT(*) FROM cases").fetchone()[0])

case_id = "tase-c3-b01-n030"
tasks = cur.execute(
    "SELECT task_id, pos_s, pos_e, release_time, due_time, task_type "
    "FROM tasks WHERE case_id = ? ORDER BY task_id",
    (case_id,),
).fetchall()

cranes = cur.execute(
    "SELECT crane_id, position, left_limit, right_limit, types "
    "FROM cranes WHERE case_id = ? ORDER BY crane_id",
    (case_id,),
).fetchall()

con.close()
```

## Integrity Check

The released database has the following SHA-256 checksum:

```text
50A11441529E7599AC86A0E5CC742D12F92CF6A3C45340B4E11EA3D3DB71F343
```

## Citation

If you use this benchmark, please cite the corresponding CSP-TWCT / LLMGRL
paper once it is available.

## License

Unless otherwise noted, this benchmark dataset is released under the Creative
Commons Attribution 4.0 International License (CC BY 4.0).
